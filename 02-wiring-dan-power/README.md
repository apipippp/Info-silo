# 02 — Wiring Mikrokontroler & Distribusi Daya (2 Step-Down)

Dokumen ini menjadi panduan fisik sambungan kabel (**Power Bus** dan **Signal Wiring**) untuk seluruh komponen rig Silo + Conveyor PID + Raspberry Pi 3 berdasarkan firmware aktual [`esp32_silo_raspi.ino`](https://github.com/apipippp/Silo-esp-clean/blob/main/esp32_silo_raspi/esp32_silo_raspi.ino).

---

## 1. Arsitektur Distribusi Daya (1 Adaptor 12V → 3 Rel + 2 Step-Down)

Seluruh sistem disuplai dari **1 Adaptor 12V DC (3A–5A)** yang dipecah menjadi 3 rel daya terisolasi agar lonjakan arus motor/servo tidak mengganggu stabilitas Raspberry Pi 3:

```mermaid
flowchart TD
    PSU["Adaptor 12V DC (3A / 5A)<br/>(+) 12V & (-) GND"]

    subgraph R12["Rel 12V Murni (Beban Daya Besar)"]
        L298N["L298N Driver (Pin 12V / VMS)<br/>-> Motor DC Gearbox Conveyor"]
        FANS["2x Kipas DC 12V Paralel<br/>-> Lewat Kontak NC Modul Relay"]
    end

    subgraph SD1["Step-Down 1 — LM2596 (Set 5.15V - 5.20V)"]
        RPI["KHUSUS Raspberry Pi 3 Model B<br/>(Pin 2/4 5V atau port Micro-USB)<br/>+ Kamera USB /dev/video0"]
    end

    subgraph SD2["Step-Down 2 — LM2596 (Set 5.00V Stabil)"]
        ESP["ESP32 DevKit (Pin VIN / 5V)"]
        SERVOS["2x Servo SG90<br/>Ventilasi (GPIO 18) & Rejector (GPIO 23)"]
        MQ2["Sensor Gas MQ-2 (VCC 5V Heater)"]
        RELAY["Modul Relay 1-Ch (VCC 5V Koil)"]
        LCD["LCD 16x2 I2C (VCC 5V)"]
        HCSR["HC-SR04 Ultrasonik (VCC 5V)"]
        DHT["DHT22 (VCC 3.3V dari ESP32 atau 5V)"]
    end

    GND["COMMON GROUND BUS (GND)<br/>Semua (-) wajib terhubung bersama!"]

    PSU -->|"12V (+)"| R12
    PSU -->|"12V (+)"| SD1
    PSU -->|"12V (+)"| SD2

    R12 --> GND
    SD1 --> GND
    SD2 --> GND
    PSU -.->|"12V (-)"| GND
```

### Ringkasan Pembagian 2 Step-Down

| Jalur Daya | Tegangan Output | Terhubung Ke Mana Saja? | Alasan Pemisahan |
|---|:---:|---|---|
| **Rel 12V Murni** | `12.0 V` | `L298N (VMS/12V)` → Motor DC Conveyor, dan `2x Kipas 12V` (melalui Relay COM/NC) | Beban induktif arus besar; tidak boleh melewati buck converter 5V |
| **Step-Down 1 (`LM2596 #1`)** | `5.15V – 5.20V` | **Hanya Raspberry Pi 3** (dan Kamera USB yang menancap di port USB Raspi) | Mengisolasi Raspi dari *voltage dip* servo/relay/MQ-2 sehingga bebas `undervoltage` (`throttled=0x0`) |
| **Step-Down 2 (`LM2596 #2`)** | `5.00V` | **ESP32 (`VIN`)**, **Servo Ventilasi SG90**, **Servo Rejector SG90**, **MQ-2 (`VCC`)**, **Modul Relay (`VCC`)**, **LCD I2C (`VCC`)**, **HC-SR04 (`VCC`)** | Menyuplai semua beban 5V kontrol & aktuator ringan tanpa membebani regulator 3.3V internal ESP32 |
| **Common Ground Bus (`GND`)** | `0V` (Referensi) | Seluruh terminal `-` / `GND`: Adaptor 12V, `IN-/OUT-` kedua LM2596, `L298N GND`, `ESP32 GND`, **`Raspi Pin 6 (GND)`**, semua sensor, servo, relay, LCD, dan katoda LED | **Wajib tersambung bersama.** Tanpa common ground, sinyal UART2, PWM, I2C, dan ADC tidak memiliki titik referensi 0V yang sama |

> **Opsi Daya Alternatif Saat Uji Raspi:** Jika Raspberry Pi 3 diberi daya dari **adaptor Micro-USB khusus 5V 2.5A–3A** (tidak memakai Step-Down 1 lewat Pin 4), **cabut kabel 5V dari Pin 4 Raspi**, tetapi **WAJIB tetap menyambungkan kabel `GND` di Pin 6 Raspi ke Common Ground ESP32** agar komunikasi UART2 tetap terbaca.

---

## 2. Diagram Wiring Sinyal (ESP32 ↔ Periferal ↔ Raspberry Pi 3)

```mermaid
flowchart LR
    subgraph SENS["Sensor (Input)"]
        DHT["DHT22<br/>DATA"]
        MQ["MQ-2<br/>A0"]
        US["HC-SR04<br/>TRIG / ECHO"]
    end

    subgraph ESP["ESP32 DevKit"]
        direction TB
        P_SENS["GPIO 4 (DHT22)<br/>GPIO 34 (MQ-2 ADC1)<br/>GPIO 16 (TRIG)<br/>GPIO 17 (ECHO)"]
        P_ACT["GPIO 25 (L298N ENA PWM)<br/>GPIO 26 (L298N IN1)<br/>GPIO 27 (L298N IN2)<br/>GPIO 19 (Relay Kipas NC)<br/>GPIO 18 (Servo Vent)<br/>GPIO 23 (Servo Reject)"]
        P_UI["GPIO 21 (LCD SDA)<br/>GPIO 22 (LCD SCL)<br/>GPIO 13 (LED Hijau)<br/>GPIO 14 (LED Merah)"]
        P_UART["GPIO 32 (RX2)<br/>GPIO 33 (TX2)<br/>GND"]
    end

    subgraph ACT["Aktuator & Display"]
        L298["L298N + Motor DC"]
        REL["Relay + 2x Kipas 12V"]
        SV1["Servo Ventilasi SG90"]
        SV2["Servo Rejector SG90"]
        LCD["LCD 16x2 I2C"]
        LEDS["LED Hijau & Merah<br/>+ R 220-330 Ohm"]
    end

    subgraph RPI["Raspberry Pi 3 (Header 40-Pin)"]
        R_UART["Pin 8 (GPIO 14 TXD0)<br/>Pin 10 (GPIO 15 RXD0)<br/>Pin 6 (GND)"]
        CAM["Port USB -> Kamera 640x360"]
    end

    DHT --> P_SENS
    MQ --> P_SENS
    US --> P_SENS

    P_ACT --> L298
    P_ACT --> REL
    P_ACT --> SV1
    P_ACT --> SV2
    P_UI --> LCD
    P_UI --> LEDS

    P_UART <-->|"Silang: D33->Pin10, D32<-Pin8, GND<->Pin6"| R_UART
```

---

## 3. Tabel Wiring Lengkap ESP32 (Sesuai Firmware Aktif)

### A. Sensor, Aktuator, Display & LED → ESP32

| Kelompok | Komponen | Pin Komponen | Pin ESP32 | Sumber VCC | Catatan Teknis |
|---|---|---|:---:|:---:|---|
| **Sensor** | **DHT22** | `DATA` | **GPIO 4** | 3.3V ESP32 / 5V SD2 | Langsung ke `GPIO 4` tanpa resistor eksternal (modul sudah memiliki pull-up internal) |
| **Sensor** | **MQ-2 Gas** | `A0` (Analog Out) | **GPIO 34** | **5V Step-Down 2** | Langsung ke `GPIO 34` (`ADC1_CH6`, input-only, 12-bit, `ADC_11db`); VCC wajib dari 5V Step-Down 2 karena heater menarik ~150 mA |
| **Sensor** | **HC-SR04** | `TRIG` | **GPIO 16** | **5V Step-Down 2** | Langsung ke `GPIO 16`, output pulsa pemicu `10 µs` |
| **Sensor** | **HC-SR04** | `ECHO` | **GPIO 17** | **5V Step-Down 2** | Langsung ke `GPIO 17` tanpa resistor eksternal, membaca durasi pulsa pantulan |
| **Motor** | **Driver L298N** | `ENA` | **GPIO 25** | **12V Murni (`VMS`)** | Lepas jumper ENA bawaan L298N agar bisa menerima PWM kecepatan PID |
| **Motor** | **Driver L298N** | `IN1` | **GPIO 26** | **12V Murni (`VMS`)** | Maju = `HIGH`, Rem Dinamis = `HIGH`, Berhenti bebas = `LOW` |
| **Motor** | **Driver L298N** | `IN2` | **GPIO 27** | **12V Murni (`VMS`)** | Maju = `LOW`, Rem Dinamis = `HIGH`, Berhenti bebas = `LOW` |
| **Kipas** | **Modul Relay** | `IN` | **GPIO 19** | **5V Step-Down 2** | Active-Low. Kabel positif 12V ke 2 kipas lewat terminal **COM & NC** (relay mati = kipas nyala) |
| **Servo** | **Servo Ventilasi SG90** | `SIG` (Oranye/Kuning) | **GPIO 18** | **5V Step-Down 2** | Merah → `5V SD2`, Cokelat → `GND` (jangan ambil daya dari pin 3.3V/5V ESP32) |
| **Servo** | **Servo Rejector SG90** | `SIG` (Oranye/Kuning) | **GPIO 23** | **5V Step-Down 2** | Standby `0°`, hentak `90°` (`450 ms`) saat barang INVALID |
| **Display** | **LCD 16x2 I2C** | `SDA` | **GPIO 21** | **5V Step-Down 2** | Jalur data I2C (`0x27` atau `0x3F`) |
| **Display** | **LCD 16x2 I2C** | `SCL` | **GPIO 22** | **5V Step-Down 2** | Jalur clock I2C |
| **LED** | **LED Hijau (VALID)** | Anoda (`+`) | **GPIO 13** | Dari GPIO 13 (3.3V) | Seri resistor `220–330 Ω` → Katoda (`-`) ke `GND` |
| **LED** | **LED Merah (INVALID)** | Anoda (`+`) | **GPIO 14** | Dari GPIO 14 (3.3V) | Seri resistor `220–330 Ω` → Katoda (`-`) ke `GND` |

### B. Koneksi UART2 Silang: ESP32 ↔ Raspberry Pi 3

> **ATURAN WAJIB:** Pin `TX` pengirim harus bertemu pin `RX` penerima (*cross-over*), dan `GND` wajib tersambung.

| Arah Sinyal | Pin ESP32 | Pin Header 40-Pin Raspi 3 | Fungsi |
|---|:---:|:---:|---|
| **ESP32 → Raspi** | **GPIO 33 (`TX2`)** | **Pin 10 (`GPIO 15 / RXD0`)** | Kirim JSON `TELEM` (tiap 500 ms), `SCAN_REQ`, dan `SCAN_CANCEL` |
| **Raspi → ESP32** | **GPIO 32 (`RX2`)** | **Pin 8 (`GPIO 14 / TXD0`)** | Kirim JSON `SCAN_VALID`, `SCAN_INVALID`, `ITEM_CLEARED`, dan perintah kontrol web |
| **Ground Bersama** | **GND** | **Pin 6 (`GND`)** | Referensi tegangan `0V` UART 3.3V |

**Patokan Fisik Header 40-Pin Raspberry Pi 3** *(hadapkan port USB & LAN ke KANAN, deretan 40-pin di ATAS)*:
Baris paling atas (pinggir luar PCB), dihitung dari KIRI ke KANAN:
- `Pin 2` (5V) · `Pin 4` (5V) · **`Pin 6 (GND)`** · **`Pin 8 (TXD → ke D32 ESP32)`** · **`Pin 10 (RXD → ke D33 ESP32)`**.

---

## 4. Rangkaian Resistor LED & Relay Kontak NC Kipas

### A. Rangkaian Resistor Pembatas Arus LED (Khusus LED Saja)
Seluruh sensor (`HC-SR04`, `DHT22`, `MQ-2`) disambung **langsung** ke pin ESP32 tanpa resistor eksternal. Resistor hanya dipasang seri pada **LED Hijau** dan **LED Merah** untuk membatasi arus output pin GPIO 3.3V:

```mermaid
flowchart LR
    G13["ESP32 GPIO 13"] --> RG["Resistor 220-330 Ohm"] --> LEDG["LED Hijau (VALID)"] --> GND["Common GND (0V)"]
    G14["ESP32 GPIO 14"] --> RR["Resistor 220-330 Ohm"] --> LEDR["LED Merah (INVALID)"] --> GND
```

### B. Rangkaian Relay Kontak NC untuk 2 Kipas 12V
```mermaid
flowchart LR
    V12["Rel 12V (+)"] --> COM["Relay Terminal COM"]
    COM -->|"Normal Tertutup (NC)"| NC["Relay Terminal NC"]
    NC --> FAN1["Kipas 12V #1 (+)"]
    NC --> FAN2["Kipas 12V #2 (+)"]
    FAN1 --> GND["Common GND (-)"]
    FAN2 --> GND
```
- Saat ESP32 memberi `setFan(true)` → firmware memanggil `setRelay(false)` (`GPIO 19 = HIGH` pada relay active-low) → koil lepas → kontak **NC tertutup** → kedua kipas 12V menyala.
- **Keuntungan Fail-Safe:** Jika kabel kontrol relay putus atau ESP32 kehilangan daya saat suhu silo tinggi, kontak NC tetap tertutup sehingga kipas otomatis menyala untuk mendinginkan silo.

---

## 5. Checklist Keselamatan Sebelum Power ON

1. **Ukur tegangan keluaran kedua Step-Down dengan multimeter SEBELUM disambung ke Raspi/ESP32:**
   - Step-Down 1 = `5.15V–5.20V`
   - Step-Down 2 = `5.00V`
2. **Pastikan jumper `ENA` pada modul L298N sudah dicabut** (diganti kabel ke `GPIO 25`).
3. **Pastikan `GND` dari Adaptor 12V, kedua Step-Down, L298N, ESP32, dan Pin 6 Raspi terhubung satu bus** (cek kontinuitas dengan buzzer multimeter).
4. **Pastikan LED Hijau (`GPIO 13`) & LED Merah (`GPIO 14`) memakai resistor seri `220–330 Ω` ke GND** (sensor `HC-SR04`, `DHT22`, `MQ-2` langsung tanpa resistor tambahan).
5. **Cek arah silang UART2:** `D33 → Pin 10` dan `D32 ← Pin 8` (bukan lurus).
