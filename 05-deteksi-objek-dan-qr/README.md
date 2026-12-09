# 05 — Deteksi Objek Konveyor, Scan QR, & Komunikasi State (`raspi_qr_bridge.py`)

Dokumen ini menjelaskan cara kerja lengkap modul Computer Vision pada [`apipippp/Silo-raspi-clean`](https://github.com/apipippp/Silo-raspi-clean): **library/plugin yang dipakai**, **penguncian fokus kamera**, **algoritma deteksi barang di konveyor** (tahan senter, perubahan lampu, dan tangan), **decoding QR multi-tahap**, serta **komunikasi state** ke ESP32 dan Web.

---

## 1. Library, Package, & Tool yang Digunakan

| Library / Tool | Paket OS / Pip | Peran Spesifik dalam Vision & Bridge |
|---|---|---|
| **OpenCV (`cv2`)** | `python3-opencv` | Akuisisi kamera V4L2 MJPG (`640×360 @ 30 FPS`), konversi ruang warna (`BGR → CIE-Lab`, `HSV`, `YCrCb`, `Grayscale`), filter Gaussian/Sobel/Morfologi/CLAHE, deteksi kontur, fallback decoder QR (`QRCodeDetector` & `QRCodeDetectorAruco`), dan encoding frame JPEG |
| **NumPy (`numpy`)** | `python3-numpy` | Operasi matriks piksel cepat (kompensasi eksposur persentil-35, delta kroma Lab, penyimpanan/pemuatan model background `conveyor_bg.npz`) |
| **pyzbar + `libzbar0`** | `python3-pyzbar`, `libzbar0` | **Engine decoder QR utama** (berbasis pustaka C `ZBar`, sangat cepat ~3 ms per frame di Raspberry Pi 3) |
| **`v4l2-ctl`** | `v4l-utils` | Mengunci parameter hardware kamera UVC di Linux secara langsung: mematikan `focus_automatic_continuous=0`, mengatur `focus_absolute=301`, `brightness=4`, `contrast=13`, `sharpness=11` |
| **PySerial (`serial`)** | `python3-serial` | Komunikasi serial dua arah **UART2 (`/dev/serial0`, 115200 bps)** dengan ESP32 |
| **Paho MQTT (`paho.mqtt.client`)** | `python3-paho-mqtt` | Publish telemetri & hasil scan QR (+ snapshot base64 JPEG) ke broker HiveMQ (`broker.hivemq.com:1883`), serta subscribe perintah kontrol web |
| **`ThreadingHTTPServer`** | Built-in Python | Endpoint internal port `5000` khusus feed live MJPEG (`/video_feed`) & status kamera JSON (`/api/status` dengan CORS) untuk di-proxy ke halaman `/kamera` di Web VPS via Reverse SSH Tunnel |

---

## 2. Arsitektur Multi-Thread di `raspi_qr_bridge.py`

Agar Raspberry Pi 3 (CPU quad-core 1.2 GHz) tetap mulus `20–30 FPS` tanpa macet saat decoding QR berat atau menunggu jaringan MQTT, program dibagi menjadi **4 thread paralel** yang saling bertukar state lewat `BridgeState` (dilindungi `threading.Lock`):

```mermaid
flowchart TB
    subgraph T1["Thread 1: vision_worker"]
        CAP["VideoCapture V4L2<br/>640x360 MJPG"] --> ROI["ConveyorROIDetector<br/>(tiap 2-3 frame)"]
        ROI --> FSM["Logika Keputusan Scan<br/>& Overlay MJPEG"]
    end

    subgraph T2["Thread 2: qr_worker"]
        QR["QRScanner Multi-Engine<br/>pyzbar + OpenCV-Aruco + OpenCV-QR"]
    end

    subgraph T3["Thread 3: uart_worker"]
        UART["PySerial /dev/serial0<br/>Baca TELEM/SCAN_REQ · Kirim CMD"]
    end

    subgraph T4["Thread 4: HTTP :5000 & MQTT Loop"]
        HTTP["ThreadingHTTPServer<br/>/video_feed · /api/status"]
        MQTT["MqttBridge (Paho Loop)<br/>Pub Telemetri/Scan · Sub Kontrol"]
    end

    T1 <-->|"qr_req_frame / qr_latest_dets"| T2
    T1 <-->|"BridgeState (scan_phase, cached_reply)"| T3
    T1 -->|"jpeg_bytes & status"| HTTP
    T3 <-->|"send_uart_json / telemetry"| MQTT
    T1 -->|"publish_valid_scan (+JPEG b64)"| MQTT
```

### Penguncian Fokus Kamera (`apply_camera_focus` & Auto-Nudge Frame ke-5)
- Banyak kamera USB UVC mengabaikan perintah fokus sebelum stream video benar-benar aktif, atau menyangkut di posisi lensa lama.
- Saat **frame ke-5** masuk, `vision_worker` melakukan **auto-nudge motor lensa VCM**: menggeser fokus sementara (`focus - 5`), menunggu `80 ms`, lalu mengunci tepat di target (`--focus 75` = V4L2 `focus_absolute=301` pada skala `0..1023`).
- Ketajaman fokus dipantau otomatis tiap 8 frame memakai **Laplacian Variance** pada ROI.

---

## 3. Cara Kerja Kamera Mengetahui Ada Barang di Konveyor (`ConveyorROIDetector`)

Kamera **tidak** memakai model Deep Learning berat (YOLO/CNN) yang akan membuat Raspberry Pi 3 drop ke 1–2 FPS. Sebagai gantinya, digunakan **pipeline Computer Vision klasik berlapis** khusus untuk **Region of Interest (ROI)** sabuk konveyor (`DEFAULT_ROI = (0.33, 0.20, 0.67, 0.90)` yang di-resize ke `160×220 px`):

```mermaid
flowchart TD
    IN["Frame Kamera 640x360<br/>Crop ROI -> Resize 160x220"] --> BG{"Model Background<br/>conveyor_bg.npz ada?"}
    BG -->|"Ya"| FEAT["Ekstraksi Fitur:<br/>CIE-Lab (L,a,b) · HSV (S,V) · Sobel Mag · Peta Anyaman (weave_alt)"]
    BG -->|"Belum"| CAL["Auto-Kalibrasi 10 Frame Sabuk Kosong<br/>(tunggu auto-exposure stabil) -> simpan conveyor_bg.npz"]
    CAL --> FEAT

    FEAT --> COMP["Kompensasi Cahaya & White-Balance<br/>- Eksposur multiplikatif k_L (persentil-35 sabuk)<br/>- Pergeseran WB (a, b) dari area luar ROI"]
    COMP --> GLARE["Gate Anti-Silau Senter<br/>Deteksi tekstur anyaman 2D (weave_alt >= 0.21)<br/>untuk menolak pantulan senter pada sabuk hitam"]
    GLARE --> MASK["Foreground Mask Gabungan<br/>- dL_pos > 22 atau dE Sobel > 15.5 (bukan silau)<br/>- dC Kroma Lab > 8.5 atau warna gelap (dS > 24)<br/>- Masking pinggir rel (30 px kiri/kanan, 14 px atas, 8 px bawah)"]
    MASK --> MORPH["Morfologi Open (3x3) + Close (9x9)<br/>Cari Kontur & Merge Fragmen <= 28 px"]
    MORPH --> CHECK{"Blob valid?<br/>Luas >= 1.2%, ukuran min,<br/>bukan silau / bayangan datar"}

    CHECK -->|"Tidak"| EMPTY["Status: EMPTY<br/>(Adaptasi background pelan 4% jika stabil & tanpa silau)"]
    CHECK -->|"Ya"| HYST["Hysteresis Expansion<br/>Perluas ke sisi gelap benda yang menyambung seed"]
    HYST --> HAND{"Filter Tangan<br/>Dual-space YCrCb + HSV kulit >= 28%<br/>& menyentuh tepi ROI?"}
    HAND -->|"Ya"| ST_HAND["Status: HAND<br/>(Diabaikan agar tangan operator tidak discan)"]
    HAND -->|"Tidak"| MOT{"Gerak antar-frame<br/>motion >= 5.5?"}
    MOT -->|"Ya"| ST_MOV["Status: MOVING<br/>(Tunggu barang benar-benar diam)"]
    MOT -->|"Tidak"| ST_OBJ["Status: OBJECT<br/>(Barang terkonfirmasi di ROI!)"]
```

### Mengapa Deteksi Ini Tahan Gangguan di Lapangan?
1. **Tahan perubahan lampu ruangan:** Eksposur dikompensasi secara multiplikatif (`k_L`) dari persentil-35 sabuk inti, dan *white balance* (`a, b`) dikompensasi dari area kiri/kanan di luar ROI.
2. **Tahan sorotan senter pada sabuk hitam mengilap:** Sabuk hitam yang disorot senter memunculkan pola anyaman puncak-lembah 2D frekuensi tinggi (`weave_alt`). Filter ini hanya aktif jika >=20% sabuk berkilau (`roi_glare_p80 >= 0.21`), sehingga benda bertekstur halus di cahaya normal tidak ikut terhapus.
3. **Mengabaikan tangan operator (`HAND`):** Kombinasi ruang warna kulit **YCrCb** (`Cr 131..173, Cb 92..130`) + **HSV** (`H <= 17 atau >= 168, S 16..150`) **ditambah syarat wajib menyentuh tepi ROI** (`touches_border`). Barang berwarna kuning/merah di tengah sabuk tidak pernah salah dianggap tangan.
4. **Mengabaikan rel & roller:** 30 px tepi kiri-kanan, 14 px atas, dan 8 px bawah di-masking untuk deteksi blob, sambil tetap menjaga kotak scan QR tetap lebar.

---

## 4. Cara Kerja Decoding & Validasi QR (`QRScanner` & `evaluate_qr_payload`)

Untuk menjaga FPS tinggi saat standby namun tetap akurat saat memindai:
- **Mode FAST (saat `IDLE`):** hanya menjalankan Pass 1 (`pyzbar` langsung pada grayscale, ~3 ms) tiap 6–20 frame.
- **Mode DEEP (saat `SCANNING` dipicu ESP32):** menjalankan **5 pass berurutan** pada area ROI + margin ekstra 5% (agar *quiet zone* putih di tepi QR tidak terpotong) dan mencoba hingga **3 engine** (`pyzbar` → `OpenCV-Aruco` → `OpenCV-QR`):

```mermaid
flowchart LR
    CROP["Crop ROI + Margin 5%<br/>Convert Grayscale"] --> P1["Pass 1: Grayscale Asli<br/>(Paling cepat & tajam)"]
    P1 -->|"Gagal"| P2["Pass 2: Unsharp Mask<br/>(Atasi sedikit blur fokus)"]
    P2 -->|"Gagal"| P3["Pass 3: Adaptive Gaussian Threshold<br/>(Atasi bayangan tidak merata)"]
    P3 -->|"Gagal"| P4["Pass 4: Otsu Binary Threshold<br/>(Kontras ekstrem)"]
    P4 -->|"Gagal"| P5["Pass 5: CLAHE (clipLimit=3.0)<br/>(Kontras lokal redup)"]

    P1 & P2 & P3 & P4 & P5 -->|"Ketemu"| GEO["Validasi Geometris<br/>Titik tengah QR WAJIB di dalam kotak ROI!"]
    GEO --> EVAL["evaluate_qr_payload()<br/>Parse JSON & Cek Syarat Mutu"]
```

### Aturan Validasi Isi QR Box Kopi (`evaluate_qr_payload`)
Format JSON yang ditempel pada stiker QR barang:
```json
{
  "id": "BOX-2612-001",
  "lot": "LOT-A1",
  "var": "Arabika-Gayo",
  "prc": "Washed",
  "mc": 11.4,
  "grd": "G1",
  "wt": "25kg",
  "silo": "SILO-01"
}
```

Barang dinyatakan **`VALID`** hanya jika **semua** syarat berikut terpenuhi:
1. Teks QR adalah JSON objek valid dan memiliki key `"id"`.
2. **`grd` (Grade)** tidak mengandung kata `"HOLD"`.
3. **`silo` (Target Silo)** tidak mengandung kata `"QUARANTINE"`.
4. **`mc` (Moisture Content / Kadar Air)** `<= 12.5%` (`--max-mc`, default `12.5`).
5. Terbaca konsisten sebanyak `--confirm-frames` frame berturut-turut agar tidak salah keputusan karena noise sesaat.

Jika salah satu syarat gagal — atau barang terdeteksi (`OBJECT`) namun **tidak ada QR valid selama `--qr-timeout` (4.0 detik)** — sistem langsung memutuskan **`INVALID`**.

---

## 5. Komunikasi State Antar Kamera, Raspi, ESP32, & Web

Sinkronisasi state dijaga ketat antara **State Machine ESP32** (`state`) dan **Scan Phase Raspi** (`scan_phase`) melalui protokol JSON di atas **UART2** serta **MQTT**:

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> APPROACH: HC-SR04 deteksi barang <= 17.5 cm (jeda 2 dtk)
    APPROACH --> WAIT_SCAN: Jarak >= 20.5 cm (Rem aktif 180 ms)
    APPROACH --> IDLE: Barang hilang (!present)

    WAIT_SCAN --> IDLE: Barang diangkat (SCAN_CANCEL) atau Raspi kirim CONV_AUTO (belt kosong)
    WAIT_SCAN --> VALID_HOLD: Raspi kirim SCAN_VALID via UART2\n(+ Raspi publish silo/scm/scan & foto ke MQTT)
    WAIT_SCAN --> INVALID_HOLD: Raspi kirim SCAN_INVALID via UART2\n(LED Merah ON + Servo Rejector hentak 0->90->0)

    VALID_HOLD --> RELEASE: LED Hijau 2 detik selesai
    RELEASE --> IDLE: Conveyor dorong masuk silo 2 detik

    INVALID_HOLD --> IDLE: Raspi lihat ROI EMPTY 1-2 dtk -> kirim ITEM_CLEARED\n(atau fallback HC-SR04 !present 2.5 dtk)
```

### Ringkasan Media Pengiriman State per Segmen

| Data State yang Dikirim | Sumber → Tujuan | Media & Format | Fungsi Sinkronisasi |
|---|---|---|---|
| `SCAN_REQ` (`scan_id`, `dist`) | ESP32 → Raspi | **UART2 JSON** (retry tiap `1.5 dtk`) | Mengubah `scan_phase` Raspi dari `IDLE` → `SCANNING` (mengaktifkan mode QR DEEP) |
| `SCAN_CANCEL` (`scan_id`) | ESP32 → Raspi | **UART2 JSON** | Membatalkan proses scan jika barang diangkat sebelum selesai |
| `SCAN_VALID` / `SCAN_INVALID` | Raspi → ESP32 | **UART2 JSON** (+ `cached_reply` anti-paket-hilang) | Memindahkan ESP32 ke `VALID_HOLD` (LED hijau + masuk silo) atau `INVALID_HOLD` (LED merah + hentak servo rejector) |
| `ITEM_CLEARED` / `CONV_AUTO` | Raspi → ESP32 | **UART2 JSON** | Memberi tahu ESP32 bahwa barang invalid sudah hilang dari kamera → kembali `IDLE` |
| `TELEM` (`state`, `mode`, sensor, aktuator) | ESP32 → Raspi → VPS | **UART2 (`500 ms`) → MQTT `silo/scm/telemetry/data` (`2 dtk`)** | Menjaga status dashboard web (`/`, `/kendali`) selalu sinkron dengan state fisik conveyor & silo |
| Hasil Scan Valid + Foto JPEG | Raspi → VPS | **MQTT `silo/scm/scan` (QoS 1, `snapshot_b64`)** | Menyimpan riwayat traceability ke tabel `scans` SQLite + galeri `/kamera` & `/riwayat` |
| Live Frame & Status Vision | Raspi → Browser | **HTTP `:5000` (`/video_feed`, `/api/status`) → Nginx `/cam/`** | Menampilkan kotak ROI, status `KOSONG / BARANG / TANGAN / GERAK`, bbox QR, FPS, dan ketajaman fokus secara live |
