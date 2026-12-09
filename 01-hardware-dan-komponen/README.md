# 01 — Hardware, Komponen, & Arsitektur Keputusan

Dokumen ini menjelaskan seluruh komponen perangkat keras pada sistem **Silo Monitoring & Smart Conveyor**, alasan teknis pemilihan arsitektur **Dual-Controller (ESP32 + Raspberry Pi 3)**, peran **2 buah Step-Down Buck Converter**, serta detail tipe dan fungsi setiap pin mikrokontroler.

---

## 1. Kenapa Memakai ESP32 + Raspberry Pi? (Bukan Over-Engineering!)

Pertanyaan yang paling sering muncul: *"Kenapa tidak semua sensor, motor, dan kamera langsung dipasang ke Raspberry Pi saja? Bukannya pakai dua otak itu over-engineering?"*

Jawabannya **tidak** — pemisahan ini adalah arsitektur standar industri (*Edge Computer + Real-Time PLC/MCU*) karena 5 keterbatasan fisik yang nyata:

```mermaid
flowchart TB
    subgraph WHY["Pembagian Tugas Berdasarkan Kemampuan Fisik"]
        direction LR
        subgraph MCU["ESP32 — Real-Time Control Plane"]
            M1["Timing mikrodetik stabil<br/>HC-SR04 10 us · DHT22 1-Wire"]
            M2["ADC 12-bit hardware bawaan<br/>Baca tegangan analog MQ-2"]
            M3["Hardware PWM akurat<br/>L298N PID + 2x Servo 50 Hz"]
            M4["Fail-safe otonom<br/>Tetap jalan meski Raspi reboot / WiFi mati"]
        end
        subgraph SBC["Raspberry Pi 3 — Vision & Network Plane"]
            S1["CPU Quad-Core + RAM 1 GB<br/>OpenCV Lab/HSV + Sobel + pyzbar QR"]
            S2["USB Host + V4L2<br/>Kamera USB 640x360 MJPG 30 FPS"]
            S3["Jaringan & Buffering<br/>MQTT HiveMQ :1883 + Stream Kamera :5000"]
            S4["Linux Non-RTOS<br/>Tidak cocok untuk pulsa mikrodetik"]
        end
    end
    MCU <-->|"UART2 115200 bps"| SBC
```

| Aspek Teknis | Jika Full Raspberry Pi | Jika Full ESP32 | Arsitektur Hybrid (ESP32 + Raspi) |
|---|---|---|---|
| **Sensor Analog (`MQ-2`)** | **Tidak bisa langsung** — Raspberry Pi 3 **tidak punya pin ADC** (butuh IC eksternal ADS1115/MCP3008) | Ada ADC 12-bit bawaan (`GPIO 34`) | **ESP32** baca `MQ-2` langsung via ADC1 12-bit |
| **Sensor Real-Time (`HC-SR04`, `DHT22`)** | Rawan error/jitter karena Linux membagi CPU ke OS, WiFi, & OpenCV | Timing mikrodetik deterministik (`pulseIn`, 1-Wire) | **ESP32** tangani loop PID 60 ms tanpa jitter |
| **PWM Servo & Motor PID** | Software PWM di Linux sering membuat servo bergetar (*jitter*) saat CPU sibuk | Hardware LEDC/Timer PWM stabil (`ESP32PWM`) | **ESP32** jalankan 2 servo + PID motor mulus |
| **Computer Vision & QR Decode** | Kuat — OpenCV, NumPy, `pyzbar` (`libzbar0`), multi-pass filter + live MJPEG 30 FPS | **Tidak sanggup** (RAM kecil, ESP32-CAM resolusi/FPS rendah & tidak kuat background subtraction Lab/HSV) | **Raspberry Pi 3** khusus Vision, QR, & MQTT |
| **Keandalan (*Fail-Safe*)** | Jika OS hang/reboot, kipas silo & rem conveyor ikut mati | Tidak bisa kirim live stream kamera + JSON penuh | Jika Raspi crash/reboot, **ESP32 tetap menjaga suhu/gas silo & LCD tetap aktif** |

> **Kesimpulan:** ESP32 bertugas sebagai **otot & refleks real-time**, sedangkan Raspberry Pi 3 bertugas sebagai **mata (vision) & jembatan jaringan (MQTT/HTTP)**. Keduanya saling melengkapi, bukan saling tumpang tindih.

---

## 2. Daftar Lengkap Komponen & Fungsinya

### A. Pengendali Utama (Controllers)
| Komponen | Spesifikasi Utama | Fungsi dalam Sistem |
|---|---|---|
| **ESP32 DevKit (30/38 Pin)** | Dual-core 240 MHz, 3.3V logic, ADC 12-bit, Hardware PWM, I2C, 3x UART | Membaca semua sensor (`DHT22`, `MQ-2`, `HC-SR04`), menjalankan algoritma **PID + Anti-Stall Conveyor**, histeresis suhu/kelembapan/gas, menggerakkan semua aktuator, menampilkan status di LCD I2C, dan bertukar JSON via UART2 ke Raspi |
| **Raspberry Pi 3 Model B** | Quad-core ARM64 1.2 GHz, 1 GB RAM, OS Raspberry Pi OS Lite 64-bit | Menjalankan `raspi_qr_bridge.py`: menangkap video kamera USB, mendeteksi keberadaan benda di ROI konveyor, memindai & memvalidasi QR kopi, menyiarkan live stream MJPEG (`:5000`), serta menjadi bridge dua arah **UART2 ↔ MQTT VPS** |

### B. Sensor (Input Akuisisi)
| Komponen | Tipe Sinyal | Prinsip Kerja & Fungsi |
|---|---|---|
| **DHT22 (AM2302)** | Digital (1-Wire custom timing) | Mengukur **suhu (°C)** dan **kelembapan relatif (%RH)** ruang silo tiap 2 detik. Menjadi dasar kendali kipas exhaust (`T > 28°C` ON, `< 27°C` OFF) dan ventilasi atap (`H < 50%` buka, `>= 70%` / `> 80%` tutup) |
| **MQ-2 Gas Sensor** | Analog (Tegangan 0–3.3V → ADC 0–4095) | Mendeteksi konsentrasi gas berbahaya / pembusukan / asap di ruang silo. Disampling rata-rata 8 kali tiap 100 ms + filter **EMA (`alpha = 0.15`)**. Alarm aktif jika `gasF > 2000`, pulih jika `< 1800` |
| **HC-SR04 Ultrasonik** | Digital (Trigger 10 µs + Echo Pulse Width) | Mengukur jarak benda di atas sabuk konveyor (median 5 ping tiap 60 ms) sebagai *feedback* untuk loop **PID Conveyor** agar barang berhenti presisi di depan kamera (`SETPOINT = 20.5 cm`) |
| **Kamera USB (UVC / XC-TECH)** | USB Video Class (640×360 MJPG, 30 FPS) | Dipasang tegak menghadap zona ROI konveyor. Fokus dikunci manual via V4L2 (`focus_absolute=301`) agar stiker QR selalu tajam tanpa *focus hunting* |

### C. Aktuator & Indikator (Output)
| Komponen | Tipe Kendali | Fungsi dalam Sistem |
|---|---|---|
| **Driver Motor L298N + Motor DC Gearbox** | 1 Pin PWM (`ENA`) + 2 Pin Digital (`IN1`, `IN2`) | Menggerakkan sabuk konveyor dengan kecepatan variabel (`PWM 62–125`) sesuai output PID, plus **Active Dynamic Braking** (`IN1=HIGH, IN2=HIGH, ENA=255` selama 180 ms) agar barang langsung berhenti tanpa bablas |
| **Modul Relay 1-Channel + 2x Kipas DC 12V** | Digital Output (**Active-Low**, kontak **NC**) | Memutus/menyambung daya 12V ke 2 kipas sirkulasi/exhaust paralel. Memakai logika terbalik (`relayEnergized = !fanOn`) pada terminal **Normally Closed (NC)** sebagai proteksi fail-safe |
| **Servo SG90 #1 — Ventilasi Atap** | PWM 50 Hz (500–2400 µs) | Membuka (`90°`) atau menutup (`0°`) katup ventilasi silo berdasarkan kondisi gas/kelembapan atau perintah manual dari dashboard |
| **Servo SG90 #2 — Rejector Barang** | PWM 50 Hz (500–2400 µs) | Standby di `0°`. Saat QR terbaca **INVALID** (atau tidak ada QR valid), langsung menghentak `0° → 90°` selama `450 ms` lalu kembali ke `0°` untuk mendorong barang keluar dari konveyor |
| **LCD 16x2 + Modul I2C PCF8574** | Digital Serial **I2C** (`SDA`, `SCL`) | Menampilkan status lokal langsung di bodi alat: rotasi 4 layar (Suhu/Kelembapan, Gas, Fan/Vent, State Conveyor) + layar prioritas saat `WAIT_SCAN`, `VALID_HOLD`, dan `INVALID_HOLD` |
| **LED Hijau & LED Merah (+ R 220–330 Ω)** | Digital Output (Active-HIGH) | Indikator visual instan di samping kamera: **LED Hijau** menyala 2 detik saat barang **VALID** sebelum masuk silo; **LED Merah** menyala terus saat **INVALID** sampai barang terkonfirmasi hilang |

### D. Manajemen Daya (Power)
| Komponen | Spesifikasi | Fungsi |
|---|---|---|
| **Adaptor 12V DC** | 12V DC, 3A – 5A | Sumber daya utama tunggal (*Single Power Supply*) untuk seluruh rig |
| **Step-Down 1 (`LM2596`)** | Input 12V → Output **5.15V–5.20V** | Jalur daya **khusus Raspberry Pi 3** (terisolasi dari noise motor & servo) |
| **Step-Down 2 (`LM2596`)** | Input 12V → Output **5.00V** | Jalur daya **ESP32 (VIN) + seluruh periferal 5V** (2x Servo, MQ-2 Heater, Relay, LCD, HC-SR04) |

---

## 3. Kenapa Wajib Memakai 2 Step-Down Buck Converter?

Step-down (*DC-DC Buck Converter*, misal `LM2596`) menurunkan tegangan `12V` menjadi `5V` dengan efisiensi tinggi (~85–90%, jauh lebih dingin dibanding regulator linear 7805 yang membuang panas).

**Mengapa tidak cukup 1 step-down saja untuk semua beban 5V?**
1. **Lonjakan arus (*inrush current*) servo & relay:** Saat 2 servo SG90 menghentak (`0° → 90°`) atau koil relay berpindah, arus bisa melonjak sesaat `500–900 mA` dan menimbulkan *voltage dip* (drop sesaat ke `4.4V–4.6V`).
2. **Sensitivitas Raspberry Pi 3:** Jika tegangan Raspi turun di bawah `4.63V`, PMIC langsung memicu flag **`undervoltage` (`throttled=0x50005`)** → clock CPU diturunkan paksa dari `1.2 GHz` ke `600 MHz`, kamera USB bisa putus, atau SD Card korup!
3. **Solusi isolasi 2 step-down:**
   - **Step-Down 1** disetel `5.15V–5.20V` (sedikit di atas 5V untuk kompensasi rugi kabel) dan **hanya menyuplai Raspberry Pi 3**.
   - **Step-Down 2** disetel `5.00V` dan menyuplai **ESP32 + 2x Servo + MQ-2 (heater ~150 mA) + Relay + LCD + HC-SR04**.
   - Beban daya besar `12V` (**Motor DC via L298N** & **2x Kipas 12V via Relay**) diambil langsung dari **Rel 12V Murni** sebelum step-down agar tidak membebani IC LM2596.

---

## 4. Penjelasan Pin Spesifik, Protokol, & Digital vs Analog pada ESP32

Tidak semua pin ESP32 boleh dipakai sembarangan. Berikut aturan dan fungsi tiap kelompok pin yang digunakan di firmware [`esp32_silo_raspi.ino`](https://github.com/apipippp/Silo-esp-clean/blob/main/esp32_silo_raspi/esp32_silo_raspi.ino):

### A. Peta Lengkap Tipe Pin yang Dipakai

| Pin ESP32 | Komponen | Tipe Sinyal | Arah | Penjelasan Spesifik |
|:---:|---|:---:|:---:|---|
| **GPIO 21** | LCD 16x2 I2C (`SDA`) | **I2C (Digital Serial)** | Bidir | *Serial Data* — jalur data dua arah standar I2C default ESP32 (`Wire.begin(21, 22)`) |
| **GPIO 22** | LCD 16x2 I2C (`SCL`) | **I2C (Digital Serial)** | Output | *Serial Clock* — sinyal detak sinkronisasi I2C default ESP32 |
| **GPIO 32** | Raspi Pin 8 (`TXD`) | **UART2 (Digital Serial)** | Input (`RX2`) | Menerima JSON perintah & hasil scan dari Raspberry Pi (`115200 bps`) |
| **GPIO 33** | Raspi Pin 10 (`RXD`) | **UART2 (Digital Serial)** | Output (`TX2`) | Mengirim JSON telemetri & `SCAN_REQ` ke Raspberry Pi (`115200 bps`) |
| **GPIO 34** | Sensor Gas `MQ-2` (`A0`) | **Analog (ADC1_CH6)** | **Input-Only** | Membaca tegangan kontinu `0–3.3V` menjadi angka digital `0–4095` (12-bit, `ADC_11db`) |
| **GPIO 4** | Sensor `DHT22` (`DATA`) | **Digital (1-Wire)** | Bidir | Protokol digital berbasis lebar pulsa mikrodetik untuk suhu & kelembapan |
| **GPIO 16** | `HC-SR04` (`TRIG`) | **Digital** | Output | Mengirim pulsa `HIGH` tepat `10 µs` untuk memancarkan gelombang ultrasonik 40 kHz |
| **GPIO 17** | `HC-SR04` (`ECHO`) | **Digital** | Input | Mengukur durasi pulsa pantulan (`pulseIn`, timeout `12000 µs`), terhubung langsung tanpa resistor eksternal |
| **GPIO 25** | `L298N` (`ENA`) | **PWM (Digital Termodulasi)** | Output | Mengatur kecepatan motor konveyor (`analogWrite` 0–255; aktif di 62–125, rem 255) |
| **GPIO 26** | `L298N` (`IN1`) | **Digital** | Output | Kontrol arah H-Bridge: Maju (`IN1=1, IN2=0`), Rem (`1, 1`), Lepas (`0, 0`) |
| **GPIO 27** | `L298N` (`IN2`) | **Digital** | Output | Pasangan `IN1` untuk arah & pengereman dinamis motor DC |
| **GPIO 18** | Servo Ventilasi (`SIG`) | **PWM 50 Hz (Timer LEDC)** | Output | Sinyal lebar pulsa `500–2400 µs` untuk sudut `0°` (tutup) atau `90°` (buka) |
| **GPIO 23** | Servo Rejector (`SIG`) | **PWM 50 Hz (Timer LEDC)** | Output | Sinyal lebar pulsa `500–2400 µs` untuk sudut `0°` (standby) atau `90°` (hentak dorong) |
| **GPIO 19** | Modul Relay (`IN`) | **Digital (Active-Low)** | Output | `LOW` = koil relay aktif (kipas MATI di NC), `HIGH` = koil lepas (kipas NYALA di NC) |
| **GPIO 13** | LED Hijau (`VALID`) | **Digital** | Output | `HIGH` (3.3V) → LED hijau menyala 2 detik saat barang VALID (melalui R 220–330 Ω) |
| **GPIO 14** | LED Merah (`INVALID`) | **Digital** | Output | `HIGH` (3.3V) → LED merah menyala terus saat barang INVALID (melalui R 220–330 Ω) |

### B. Penjelasan Konsep Penting yang Wajib Dipahami

1. **Apa itu I2C (`SDA` & `SCL`) dan kenapa khusus di GPIO 21 & 22?**
   - **I2C (*Inter-Integrated Circuit*)** adalah protokol komunikasi serial sinkron 2 kabel:
     - **`SDA` (*Serial Data*)** membawa bit data.
     - **`SCL` (*Serial Clock*)** membawa pulsa detak agar pengirim dan penerima membaca bit di waktu yang sama.
   - LCD 16x2 aslinya butuh 6–12 kabel paralel. Dengan modul backpack **PCF8574 I2C**, seluruh kontrol LCD diringkas menjadi **2 kabel saja** (`SDA` & `SCL`) plus `VCC/GND`.
   - Di ESP32, `GPIO 21 (SDA)` dan `GPIO 22 (SCL)` adalah pin default pustaka `Wire.h`. Firmware melakukan *auto-ping* ke alamat `0x27` dan `0x3F` saat boot (`lcdInit()`).

2. **Kenapa UART2 ditaruh di GPIO 32 & 33 (bukan 16 & 17)?**
   - Secara default di datasheet ESP32, `UART2` memang sering dicontohkan di `GPIO 16/17`, namun di rig ini **GPIO 16 & 17 sudah dipakai permanen oleh HC-SR04**.
   - Keunggulan ESP32 adalah **GPIO Matrix** — pin hardware `UART2` bisa dipetakan ulang ke hampir semua GPIO normal lewat `RaspiSerial.begin(115200, SERIAL_8N1, 32, 33)`.
   - `UART0` (`GPIO 1/3`) dibiarkan bebas untuk upload program & debug USB Serial Monitor.

3. **Perbedaan Pin Digital vs Analog vs PWM:**
   - **Digital:** Hanya mengenal 2 kondisi tegangan — `LOW` (`0V`) atau `HIGH` (`3.3V`). Dipakai untuk sakelar logika (`IN1`, `IN2`, `Relay`, `LED`) atau protokol berbasis waktu (`DHT22`, `HC-SR04`, `I2C`, `UART`).
   - **Analog (ADC):** Membaca variasi tegangan kontinu (misal `0.85V`, `1.72V`, `2.40V`) lalu mengubahnya menjadi angka diskrit (`0–4095` pada 12-bit). Di ESP32, **ADC1 (`GPIO 32–39`) wajib diprioritaskan** dibanding ADC2 karena ADC2 bentrok jika WiFi diaktifkan. **`GPIO 34–39` bersifat Input-Only** (tidak bisa dipakai sebagai output motor/LED/relay, sehingga `GPIO 34` sangat ideal khusus untuk input sensor gas `MQ-2`).
   - **PWM (*Pulse Width Modulation*):** Sinyal digital yang dinyalakan-matikan sangat cepat (*duty cycle*). Untuk motor DC (`L298N ENA`), duty cycle 0–255 mengatur tegangan rata-rata sehingga kecepatan motor bisa melambat halus. Untuk servo (`SG90`), lebar pulsa `500–2400 µs` dalam periode `20 ms` (`50 Hz`) menentukan sudut putaran `0°–180°`.
   - **Urutan Alokasi Timer PWM di Firmware:** Di `setup()`, `ESP32PWM::allocateTimer(0..3)` dan `servo.attach()` **sengaja dipanggil sebelum `analogWrite(ENA)`** agar timer 50 Hz servo tidak berebut kanal LEDC dengan PWM motor L298N.

4. **Penggunaan Resistor & Level Tegangan pada Rig:**
   - Pada rig ini, **tidak ada sensor yang memakai resistor eksternal** — `HC-SR04` (`TRIG`/`ECHO`), `DHT22` (`DATA`, modul dengan pull-up bawaan), dan `MQ-2` (`A0`) semuanya dihubungkan **langsung** ke pin GPIO ESP32.
   - **Satu-satunya komponen yang memakai resistor eksternal adalah LED Hijau (`GPIO 13`) dan LED Merah (`GPIO 14`)**, masing-masing dipasang seri resistor **`220–330 Ω`** ke `GND` untuk membatasi arus LED agar pin GPIO ESP32 (maks ~12–20 mA aman) tidak kelebihan beban.
   - Pin **UART Raspberry Pi 3** dan **ESP32** sama-sama bekerja di **3.3V logic**, sehingga bisa langsung disambung silang (`D33 → Pin 10`, `D32 ← Pin 8`) tanpa level shifter.
