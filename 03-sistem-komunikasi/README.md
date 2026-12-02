# 03 — Sistem Komunikasi End-to-End (Sensor → ESP32 → Raspi → MQTT → Web)

Dokumen ini memetakan seluruh alur pertukaran data dua arah di sistem Silo: mulai dari **akuisisi fisik sensor di ESP32**, pengiriman lokal lewat **UART2 ke Raspberry Pi 3**, penerusan ke cloud/VPS lewat **MQTT**, penyimpanan ke **SQLite oleh Go API**, hingga tampilan dan perintah kendali balik dari **Dashboard Web**.

---

## 1. Gambaran Besar Jalur Komunikasi (3 Hop Utama)

Sistem memakai **3 lapisan protokol** yang berbeda karena masing-masing dioptimalkan untuk jarak dan karakteristik bebannya:

```mermaid
flowchart LR
    subgraph HOP1["Hop 1: Fisik / Kabel (< 50 cm)"]
        S["DHT22 · MQ-2 · HC-SR04"] -->|"1-Wire / ADC / Pulse"| ESP["ESP32"]
        ESP <-->|"UART2 PL011 (115200 bps)<br/>NDJSON (1 JSON per baris)"| RPI["Raspberry Pi 3<br/>raspi_qr_bridge.py"]
    end

    subgraph HOP2["Hop 2: Jaringan Internet / WAN"]
        RPI <-->|"MQTT TCP :1883 (QoS 1 + Auth)<br/>JSON Telemetri, Scan+Foto, Kontrol"| BROKER["Mosquitto Broker<br/>VPS 43.173.26.42"]
        RPI -.->|"Reverse SSH Tunnel<br/>127.0.0.1:5000 (Opsional Live Cam)"| NGINX["Nginx VPS<br/>:8085 / :80"]
    end

    subgraph HOP3["Hop 3: Lokal Server VPS & Browser"]
        BROKER <-->|"MQTT Loopback 127.0.0.1:1883"| GO["Go Fiber API :3000<br/>+ SQLite WAL"]
        GO <-->|"HTTP REST + JWT Bearer"| NGINX
        PHP["Native PHP 8.4-FPM"] <-->|"Server-to-Server Token"| GO
        NGINX <-->|"HTTP /api/, /cam/, HTML"| WEB["Browser Operator"]
    end
```

| Hop | Jalur | Protokol | Format Data | Interval / Pemicu |
|:---:|---|---|---|---|
| **1a** | Sensor → ESP32 | ADC 12-bit, 1-Wire, Pulse Width | Nilai fisik mentah → difilter (EMA / Median-5) | MQ-2 `100 ms`, HC-SR04 `60 ms`, DHT22 `2000 ms` |
| **1b** | ESP32 ↔ Raspi 3 | **UART2 PL011 (`115200 bps`, 8N1)** | **NDJSON** (1 objek JSON diakhiri `\n`) | `TELEM` tiap `500 ms`; `SCAN_REQ` / `CMD` berbasis event |
| **2a** | Raspi 3 ↔ VPS | **MQTT TCP `:1883` (`QoS 1`, user/pass)** | JSON UTF-8 (+ `snapshot_b64` JPEG untuk scan valid) | Telemetri di-throttle `2 detik`; Scan & Kontrol real-time |
| **2b** | Raspi 3 → VPS *(Live Cam)* | **Reverse SSH Tunnel (`-R 5000:127.0.0.1:5000`)** | HTTP MJPEG (`multipart/x-mixed-replace`) & `/api/status` | On-demand saat tab `/kamera` dibuka |
| **3** | VPS ↔ Browser | **HTTP REST + JWT Bearer** via Nginx | JSON API (`/api/*`) + HTML PHP Native | Polling dashboard berkala & POST `/api/kontrol` saat tombol diklik |

---

## 2. Alur 1 — Akuisisi Data Sensor & Telemetri (Hardware → Web)

```mermaid
sequenceDiagram
    participant SENS as Sensor (DHT22/MQ-2/HC-SR04)
    participant ESP as ESP32 Firmware
    participant RPI as Raspi 3 (uart_worker + MqttBridge)
    participant MQTT as Mosquitto VPS (:1883)
    participant GO as Go API (ingest + SQLite)
    participant WEB as Browser Dashboard

    loop Setiap 60ms / 100ms / 2000ms
        SENS->>ESP: Baca jarak (median 5x), gas (EMA 8x), suhu & hum
        ESP->>ESP: evaluateEnv() -> atur Kipas & Servo Vent + update LCD
    end

    loop Setiap 500 ms (atau saat state berubah)
        ESP->>RPI: UART2 TX2 -> {"evt":"TELEM","state":"IDLE","mode":"AUTO","temp":29.4,"hum":62.0,"gas":840,...}\n
    end

    loop Throttle tiap 2.0 detik
        RPI->>MQTT: PUBLISH silo/scm/telemetry/data (QoS 1)
        MQTT->>GO: Deliver payload JSON telemetri
        GO->>GO: Evaluasi risiko (NORMAL/WARNING/CRITICAL) + histeresis
        GO->>GO: INSERT INTO readings + catat events jika status berubah
    end

    loop Polling UI Ringkasan / Kendali
        WEB->>GO: GET /api/telemetri/terbaru (Header: Authorization Bearer JWT)
        GO-->>WEB: JSON sensor terbaru + batas threshold + ringkasan batch
    end
```

### Transformasi Payload Telemetri di Setiap Lapisan

1. **Dari ESP32 ke Raspberry Pi (via UART2, tiap `500 ms`):**
   ```json
   {"evt":"TELEM","state":"IDLE","mode":"AUTO","scan_id":4,"present":0,"dist":-1.0,"pwm":0,"temp":29.4,"hum":62.0,"gas":840,"fan":1,"vent":0,"reject":0,"led_g":0,"led_r":0}
   ```
2. **Diterjemahkan & di-publish oleh `raspi_qr_bridge.py` ke MQTT `silo/scm/telemetry/data` (tiap `2 detik`):**
   - `state` + `pwm` dipetakan ke `conveyor_status` (`STOPPED`, `RUNNING`, `SCANNING`, `ERROR`).
   - `vent > 10` dipetakan menjadi boolean `vent_open`.
   ```json
   {
     "device_id": "silo-01",
     "temperature": 29.4,
     "humidity": 62.0,
     "gas_level": 840.0,
     "exhaust_fan": true,
     "vent_open": false,
     "buzzer_alarm": false,
     "control_mode": "AUTO",
     "conveyor_status": "STOPPED",
     "distance_cm": 0.0
   }
   ```
3. **Diolah oleh Go API (`core/ingest/service.go`):**
   - Menilai level risiko silo (`NORMAL`, `WARNING`, `CRITICAL`) memakai histeresis di `core/risk`.
   - Menyimpan baris baru ke tabel `readings` SQLite.
   - Jika level risiko berubah, otomatis menyisipkan baris log ke tabel `events`.

---

## 3. Alur 2 — Handshake Scan Barang & QR (ESP32 ↔ Raspi → Web)

```mermaid
sequenceDiagram
    participant ESP as ESP32 (PID Conveyor)
    participant RPI as Raspi 3 (Kamera + QR)
    participant MQTT as Mosquitto VPS
    participant GO as Go API + SQLite + Snapshots

    Note over ESP: Barang masuk <= 17.5 cm -> jeda 2 dtk -> PID maju ke 20.5 cm -> Rem 180 ms
    ESP->>RPI: UART2: {"evt":"SCAN_REQ","scan_id":5,"dist":20.5}
    Note over ESP: Retry SCAN_REQ tiap 1.5 dtk bila belum dijawab

    RPI->>RPI: Cek ROI (OBJECT) + Decode QR multi-pass + Validasi MC/Grade/Silo

    alt QR VALID (terkonfirmasi stabil)
        RPI->>ESP: UART2: {"cmd":"SCAN_VALID","scan_id":5,"id":"BOX-2612-001","silo":"SILO-A"}
        Note over ESP: VALID_HOLD -> LED Hijau 2 dtk -> RELEASE 2 dtk masuk silo -> IDLE
        RPI->>RPI: Gambar bbox QR + timestamp -> encode JPEG base64 (640x360, Q78)
        RPI->>MQTT: PUBLISH silo/scm/scan (JSON metadata + snapshot_b64)
        MQTT->>GO: Deliver JSON scan valid
        GO->>GO: Simpan JPEG ke data/snapshots/ + UPSERT tabel scans + INSERT events
    else QR INVALID / Tidak Ada QR (timeout 4 dtk)
        RPI->>ESP: UART2: {"cmd":"SCAN_INVALID","scan_id":5,"id":"","reason":"MC=14.2%>12.5%"}
        Note over ESP: INVALID_HOLD -> LED Merah + Servo Rejector hentak 0->90->0 (450 ms)
        Note over RPI: Tunggu ROI kosong (EMPTY) 1-2 dtk
        RPI->>ESP: UART2: {"cmd":"ITEM_CLEARED","scan_id":5}
        Note over ESP: Kembali ke IDLE
    else False Trigger HC-SR04 (Kamera lihat belt KOSONG saat timeout)
        RPI->>ESP: UART2: {"cmd":"CONV_AUTO"}
        Note over ESP: Reset langsung ke IDLE tanpa rejector
    end
```

---

## 4. Alur 3 — Jalur Balik Kendali Perangkat (Web → Hardware)

Saat operator menekan switch di halaman `/kendali` (Mode `AUTO`/`MANUAL`, Kipas, Ventilasi, Konveyor, atau tombol Rejector):

```mermaid
sequenceDiagram
    participant WEB as Browser (/kendali)
    participant PHP as Nginx + PHP Native
    participant GO as Go API (kendali/go/handler.go)
    participant MQTT as Mosquitto VPS (:1883)
    participant RPI as Raspi 3 (MqttBridge._on_message)
    participant ESP as ESP32 (processRaspiMessage)

    WEB->>GO: POST /api/kontrol (Bearer JWT)<br/>{"fan":"ON"} atau {"mode":"AUTO"} atau {"reject":"PUSH"}
    GO->>GO: Validasi field (mode/fan/vent/conveyor/reject)
    GO->>MQTT: PUBLISH silo/scm/telemetry/control (QoS 1)
    GO-->>WEB: HTTP 200 {"pesan":"Perintah terkirim"}
    MQTT->>RPI: Deliver pesan kontrol
    RPI->>ESP: UART2 TXD -> {"cmd":"FAN_ON"} / {"cmd":"ALL_AUTO"} / {"cmd":"REJECT_PUSH"}
    ESP->>ESP: Eksekusi aktuator + kirim balik TELEM terbaru
    ESP->>RPI: UART2 TELEM status baru
    RPI->>MQTT: PUBLISH silo/scm/telemetry/data (status terbaru)
```

### Tabel Pemetaan Perintah Web → UART2 ESP32

| Payload dari Web (`POST /api/kontrol`) | Perintah UART2 yang Dikirim Raspi ke ESP32 | Efek di Hardware ESP32 |
|---|---|---|
| `{"mode":"AUTO"}` | `{"cmd":"ALL_AUTO"}` | Semua aktuator (kipas, ventilasi, conveyor) kembali ke kendali otomatis |
| `{"mode":"MANUAL"}` | `ALL_MANUAL` + kunci state terakhir (`FAN_*`, `VENT_*`, `RUN/STOP_CONVEYOR`) | Mengunci posisi saat ini agar operator bisa atur manual satu per satu |
| `{"fan":"ON"}` / `{"fan":"OFF"}` | `{"cmd":"FAN_ON"}` / `{"cmd":"FAN_OFF"}` | `fanAuto=false`, hidupkan/matikan 2 kipas 12V lewat relay NC |
| `{"vent":"OPEN"}` / `{"vent":"CLOSE"}` | `{"cmd":"VENT_OPEN"}` / `{"cmd":"VENT_CLOSE"}` | `ventAuto=false`, gerakkan Servo Ventilasi ke `90°` atau `0°` |
| `{"conveyor":"START"}` / `{"conveyor":"STOP"}` | `{"cmd":"RUN_CONVEYOR"}` / `{"cmd":"STOP_CONVEYOR"}` | `convAuto=false`, jalankan motor (`PWM 100`) atau hentikan |
| `{"reject":"PUSH"}` / `"OPEN"` / `"CLOSE"` | `{"cmd":"REJECT_PUSH"}` / `REJECT_OPEN` / `REJECT_CLOSE` | Hentak Servo Rejector `0°→90°→0°` (`450 ms`) atau tahan di sudut tertentu |

---

## 5. Catatan Penting Konfigurasi UART2 di Raspberry Pi 3

Di Raspberry Pi 3, secara bawaan port `/dev/serial0` tersambung ke **mini-UART (`ttyS0`)** yang baudrate-nya meleset mengikuti perubahan clock GPU, sehingga teks JSON dari ESP32 berubah menjadi karakter rusak.

**Solusi wajib (sudah diterapkan di Raspi):**
1. Tambahkan di `/boot/firmware/config.txt`:
   ```ini
   enable_uart=1
   dtoverlay=disable-bt
   ```
   Ini memindahkan Bluetooth agar **Hardware PL011 UART (`ttyAMA0`)** bebas dipakai oleh GPIO 14/15 (`/dev/serial0 -> ttyAMA0`).
2. Hapus `console=serial0,115200` dari `/boot/firmware/cmdline.txt` agar Linux tidak mengirim teks login ke ESP32.
3. Matikan `serial-getty` dan masukkan user ke grup `dialout`.
