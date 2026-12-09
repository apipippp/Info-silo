# Info Silo — Dokumentasi Lengkap Sistem Monitoring, Kendali PID & Vision

Pusat dokumentasi teknis end-to-end untuk proyek **Silo Raw Material Monitoring, Smart Conveyor PID, & QR Computer Vision** (ESP32 + Raspberry Pi 3 + Go Fiber API + Native PHP + MQTT).

---

## Peta Arsitektur Sistem

```mermaid
flowchart LR
    subgraph FIELD["Layer Lapangan — ESP32"]
        SENS["Sensor<br/>DHT22 · MQ-2 · HC-SR04"]
        ESP["ESP32 DevKit<br/>PID Conveyor · Hysteresis · LCD I2C"]
        ACT["Aktuator<br/>L298N · Relay 2x Fan · 2x Servo · LED"]
        SENS --> ESP --> ACT
    end

    subgraph EDGE["Layer Edge Vision — Raspberry Pi 3"]
        CAM["Kamera USB 640x360<br/>V4L2 Manual Focus"]
        BRIDGE["raspi_qr_bridge.py<br/>ROI OpenCV · pyzbar QR · HTTP :5000"]
        CAM --> BRIDGE
    end

    MQTT["HiveMQ Public Broker<br/>broker.hivemq.com:1883"]

    subgraph CLOUD["Layer Server — VPS 43.173.26.42"]
        API["Go Fiber v3 API<br/>:3000 + SQLite WAL"]
        PHP["Native PHP 8.4 + Nginx<br/>:8085"]
        API <--> PHP
    end

    USER["Browser Operator<br/>Dashboard · Kendali · Riwayat · Kamera"]

    ESP <-->|"UART2 PL011 115200 bps<br/>TELEM · SCAN_REQ · CMD"| BRIDGE
    BRIDGE <-->|"MQTT Pub/Sub QoS 1<br/>Telemetri · QR+Foto · Kontrol"| MQTT
    MQTT <-->|"MQTT Pub/Sub QoS 1"| API
    BRIDGE -.->|"Reverse SSH Tunnel :5000<br/>MJPEG /cam/"| PHP
    PHP <-->|"HTTP / REST JSON"| USER
```

---

## Daftar Modul Dokumentasi

| No | Dokumen | Fokus Bahasan |
|:---:|---|---|
| **1** | [01 — Hardware & Komponen](01-hardware-dan-komponen/README.md) | Daftar komponen & fungsi, alasan pakai **ESP32 + Raspberry Pi** (kenapa tidak full Raspi / bukan over-engineering), peran **2 Step-Down**, jenis pin (**Digital, Analog ADC, PWM, I2C SDA/SCL, UART2**), dan karakteristik pin ESP32 |
| **2** | [02 — Wiring & Distribusi Daya](02-wiring-dan-power/README.md) | Skema & tabel wiring lengkap seluruh sensor, aktuator, LCD, LED, dan UART2 silang ke Raspi 3; peta lengkap **Rel 12V + Step-Down 1 + Step-Down 2 + Common Ground**; rangkaian resistor LED & relay NC |
| **3** | [03 — Sistem Komunikasi](03-sistem-komunikasi/README.md) | Alur data dari akuisisi sensor → ESP32 → UART2 → Raspi → MQTT → Go API → SQLite → Web, plus jalur balik perintah kontrol dari Web sampai aktuator bergerak, lengkap dengan format JSON aktual |
| **4** | [04 — Web, API, MQTT & Database](04-web-api-mqtt-database/README.md) | Peta semua **Port** (VPS & Raspi), matriks **MQTT Topics** (Publisher vs Subscriber), daftar lengkap **Library/Package** (Go, PHP, JS), seluruh endpoint REST API, dan **Skema Database SQLite + ER Diagram** |
| **5** | [05 — Deteksi Objek & QR Vision](05-deteksi-objek-dan-qr/README.md) | Library & plugin vision (`OpenCV`, `NumPy`, `pyzbar`, `v4l2-ctl`), cara kerja kamera mengenali barang vs sabuk kosong/tangan/silau senter, pipeline decoding QR multi-tahap, aturan validasi batch kopi, & komunikasi state ke ESP32/MQTT |

---

## Repositori Kode Terkait

| Komponen | Repositori GitHub | Isi |
|---|---|---|
| **Web & API** | [`apipippp/SiloWeb-Go`](https://github.com/apipippp/SiloWeb-Go) | Backend Go (`Fiber v3` + `SQLite` + `Paho MQTT`) & Frontend Native PHP (Vertical Slice) |
| **Edge Raspberry Pi** | [`apipippp/Silo-raspi-clean`](https://github.com/apipippp/Silo-raspi-clean) | `raspi_qr_bridge.py`, model background `conveyor_bg.npz`, `silo-bridge.service`, `silo-cam-vps.service` |
| **Firmware ESP32** | [`apipippp/Silo-esp-clean`](https://github.com/apipippp/Silo-esp-clean) | `esp32_silo_raspi.ino` (PID Conveyor + Anti-Stall + Lingkungan Silo + LCD I2C + UART2) |
