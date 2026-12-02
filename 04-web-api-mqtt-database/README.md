# 04 — Web, API, Port, MQTT Topics, Library, & Database (`SiloWeb-Go`)

Dokumen ini membedah seluruh lapisan perangkat lunak sisi server & web pada repositori [`apipippp/SiloWeb-Go`](https://github.com/apipippp/SiloWeb-Go): daftar **Port**, peta **MQTT Pub/Sub**, seluruh **Library/Package**, arsitektur **Vertical Slice**, daftar **REST API**, dan **Skema Database SQLite**.

---

## 1. Arsitektur Web & Reverse Proxy di VPS (`43.173.26.42`)

Frontend memakai **PHP Native 8.4** (tanpa Laravel, tanpa Composer, tanpa `vendor/`) yang melayani kerangka HTML dan aset terisolasi per modul, sedangkan seluruh data real-time, autentikasi JWT, MQTT, dan database ditangani oleh **Go Fiber v3 API**.

> **Arsitektur Terpusat di VPS:** Seluruh layanan web dashboard (`http://43.173.26.42:8085/`), Go API, database SQLite, dan broker MQTT Mosquitto berjalan **100% di VPS**. Tidak ada web dashboard lokal di Raspberry Pi 3 — Raspi hanya menjalankan `raspi_qr_bridge.py` sebagai bridge kamera/QR + UART2 + klien MQTT ke VPS.

```mermaid
flowchart TB
    CLIENT["Browser Operator<br/>http://43.173.26.42:8085/"]

    subgraph VPS["VPS Ubuntu — 43.173.26.42"]
        NGINX["Nginx Reverse Proxy<br/>Listen :8085 & :80"]
        FPM["PHP 8.4-FPM<br/>Unix Socket -> web/index.php"]
        GO["silo-api (Go Fiber v3)<br/>127.0.0.1:3000"]
        SQLITE[("SQLite WAL<br/>data/silo.db + data/snapshots/")]
        MOSQ["Mosquitto MQTT Broker<br/>0.0.0.0:1883 (Auth)"]

        NGINX -->|"/ , /riwayat , /kendali , /kamera , /assets/*"| FPM
        NGINX -->|"/api/*"| GO
        NGINX -->|"/cam/* (proxy_buffering off)"| TUNNEL["127.0.0.1:5000<br/>(Reverse SSH Tunnel dari Raspi)"]
        FPM -->|"POST /api/auth/login (Server-to-Server JWT)"| GO
        GO <--> SQLITE
        GO <-->|"Subscribe & Publish (127.0.0.1:1883)"| MOSQ
    end

    RPI["Raspberry Pi 3<br/>raspi_qr_bridge.py"] <-->|"TCP :1883 (MQTT Auth)"| MOSQ
    RPI -.->|"SSH -R 5000:127.0.0.1:5000"| TUNNEL
    CLIENT <--> NGINX
```

---

## 2. Daftar Lengkap Port yang Dipakai

| Port | Lokasi | Layanan | Binding / Akses | Fungsi |
|:---:|---|---|---|---|
| **`8085`** | VPS `43.173.26.42` | **Nginx (`silo`)** | Publik (`0.0.0.0:8085`, UFW ALLOW) | Pintu masuk utama web dashboard via IP publik (`http://43.173.26.42:8085/`) — dipisah dari `:8090` milik proyek lain |
| **`80`** | VPS `43.173.26.42` | **Nginx (`silo`)** | Publik (`server_name silo.tekkoma24.web.id`) | Vhost siap pakai jika DNS subdomain `silo.tekkoma24.web.id` diarahkan ke VPS |
| **`3000`** | VPS `43.173.26.42` | **`silo-api.service` (Go Fiber v3)** | Internal (`127.0.0.1:3000`, diakses lewat Nginx `/api/`) | Seluruh endpoint REST API, JWT auth, SQLite reader/writer, & MQTT client |
| **`1883`** | VPS `43.173.26.42` | **`mosquitto.service` (MQTT)** | Publik (`0.0.0.0:1883`, UFW ALLOW, **`allow_anonymous false`**) | Broker pesan dua arah antara Raspberry Pi 3 dan `silo-api` (wajib username `silo` + password) |
| **`5000`** | Raspi 3 → Tunnel VPS | **`silo-bridge.service` (Python Stream)** | Internal Raspi `:5000` → di-forward ke `127.0.0.1:5000` VPS via SSH Tunnel | Hanya menyuplai raw stream MJPEG `/video_feed` & `/api/status` untuk halaman `/kamera` di Web VPS (melalui Nginx `/cam/`) |
| **`8443`** | VPS `43.173.26.42` | **Jenderal Panel** | Publik HTTPS | Panel administrasi server VPS (terpisah dari aplikasi Silo) |

---

## 3. Peta Lengkap MQTT Topics (Publisher, Subscriber, & Lokasi)

Broker berjalan di **VPS `43.173.26.42:1883`** (`Mosquitto 2.0.22`) dengan autentikasi password (`/etc/mosquitto/passwd`, `allow_anonymous false`).

```mermaid
flowchart LR
    RPI["Raspberry Pi 3<br/>raspi_qr_bridge.py<br/>(Paho Python)"]
    BROKER(("Mosquitto Broker<br/>VPS :1883"))
    API["VPS Go API<br/>silo-web-go/core/mqtt<br/>(Paho Go)"]

    RPI -->|"PUBLISH (QoS 1, tiap 2 dtk)<br/>silo/scm/telemetry/data"| BROKER
    BROKER -->|"SUBSCRIBE<br/>silo/scm/telemetry/data"| API

    RPI -->|"PUBLISH (QoS 1, saat VALID)<br/>silo/scm/scan"| BROKER
    BROKER -->|"SUBSCRIBE<br/>silo/scm/scan"| API

    API -->|"PUBLISH (QoS 1, saat klik Kendali)<br/>silo/scm/telemetry/control"| BROKER
    BROKER -->|"SUBSCRIBE<br/>silo/scm/telemetry/control"| RPI
```

| Topic MQTT | Publisher (Pengirim) | Subscriber (Penerima) | QoS | Isi Payload & Efek |
|---|---|---|:---:|---|
| **`silo/scm/telemetry/data`** | **Raspi 3** (`MqttBridge.publish_telemetry` di `raspi_qr_bridge.py`) | **VPS Go API** (`core/mqtt` → `core/ingest.IngestTelemetryJSON`) | `1` | Suhu, kelembapan, gas, jarak, status kipas/ventilasi/konveyor, mode `AUTO`/`MANUAL` → dievaluasi risikonya & disimpan ke tabel `readings` (+ `events` jika risiko berubah) |
| **`silo/scm/scan`** | **Raspi 3** (`MqttBridge.publish_valid_scan` di `raspi_qr_bridge.py`) | **VPS Go API** (`core/mqtt` → `core/ingest.IngestScanJSON`) | `1` | Metadata box kopi VALID (`batch_id`, `material`, JSON lengkap QR) + foto kamera `snapshot_b64` (JPEG 640×360) → foto ditulis ke `data/snapshots/`, baris di-UPSERT ke tabel `scans` + log ke `events` |
| **`silo/scm/telemetry/control`** | **VPS Go API** (`kendali/go/handler.go` → `core/mqtt.PublishControl`) | **Raspi 3** (`MqttBridge._on_message` di `raspi_qr_bridge.py`) | `1` | Perintah kontrol dari tombol dashboard (`mode`, `fan`, `vent`, `conveyor`, `reject`) → diterjemahkan Raspi menjadi JSON perintah UART2 untuk ESP32 |

---

## 4. Daftar Lengkap Library & Dependency Web

### A. Backend Go (`silo-web-go/go.mod`, Go 1.26)
| Library / Package | Versi | Fungsi |
|---|---|---|
| **`github.com/gofiber/fiber/v3`** | `v3.7.0` | Framework HTTP REST API cepat + middleware CORS |
| **`modernc.org/sqlite`** | `v1.62.0` | Driver SQLite murni Go (*pure Go*, **tanpa CGO** — mudah cross-compile Windows/Linux/ARM64) |
| **`github.com/eclipse/paho.mqtt.golang`** | `v1.5.1` | Klien MQTT dengan auto-reconnect & re-subscribe otomatis ke Mosquitto |
| **`github.com/golang-jwt/jwt/v5`** | `v5.3.1` | Pembuatan & verifikasi token autentikasi **JWT HS256** (masa berlaku 8 jam) |
| **`golang.org/x/crypto`** | `v0.59.0` | Hashing & verifikasi password admin dengan **bcrypt** |
| Standard library Go (`database/sql`, `encoding/base64`, `encoding/json`, `time/tzdata`) | Built-in | Koneksi DB, decode snapshot JPEG base64, zona waktu `Asia/Jakarta` embedded |

### B. Frontend PHP Native & Browser
| Teknologi / Library | Lokasi | Fungsi |
|---|---|---|
| **PHP 8.4 Native** *(0 framework, 0 Composer)* | `web/index.php`, `shared/php/*`, `*/php/*.php` | Front-controller routing, auto cache-busting aset (`silo_asset()` berbasis `filemtime`), dan fetch token JWT server-to-server (`/silo/token` via `cURL`) |
| **Axios v1** (CDN) | `shared/php/layout.php` → `shared/assets/silo.js` | Klien HTTP browser dengan auto-attach header `Authorization: Bearer <JWT>` & auto-refresh token saat `401` |
| **Chart.js v4** (CDN) | `ringkasan/php/index.php` → `ringkasan/assets/ringkasan.js` | Grafik tren suhu/kelembapan & grafik indikator gas terhadap batas kritis |
| **Google Fonts** (`Bricolage Grotesque`, `Plus Jakarta Sans`, `IBM Plex Mono`) | `shared/php/layout.php` | Tipografi UI & angka telemetri monospace |

---

## 5. Arsitektur Vertical Slice & Daftar Endpoint REST API

Setiap fitur (*job*) di `SiloWeb-Go` dipisah mandiri dalam 1 folder yang berisi kode Go, view PHP, CSS, dan JS-nya sendiri:
- `ringkasan/` — dashboard sensor, grafik bucketed (`bucket.go`), & log kejadian
- `riwayat/` — daftar & detail batch QR tracking
- `kendali/` — kontrol mode `AUTO`/`MANUAL` & aktuator (kipas, ventilasi, konveyor, rejector)
- `kamera/` — live stream MJPEG (`/cam/video_feed`) + status ESP32 + galeri snapshot JPEG
- `core/` — infrastruktur lintas-job (`auth`, `config`, `db`, `ingest`, `mqtt`, `risk`)

### Daftar Endpoint Go API (`/api/*`)

| Method | Endpoint | Auth JWT | Modul | Fungsi |
|:---:|---|:---:|---|---|
| `GET` | `/api/health` | Publik | `core/auth` | Cek hidup server (`{"status":"ok","waktu":...}`) |
| `POST` | `/api/auth/login` | Publik | `core/auth` | Login admin → kembalikan JWT token (dipanggil otomatis oleh PHP `/silo/token`) |
| `GET` | `/api/telemetri/terbaru` | Wajib | `ringkasan` | Data sensor terakhir, status online perangkat (`DEVICE_TIMEOUT_SEC=30`), batas risk/vent, & ringkasan batch |
| `GET` | `/api/telemetri/riwayat?jam=6` | Wajib | `ringkasan` | Data historis sensor yang sudah di-downsample/bucket untuk grafik (`1`, `6`, `24`, `72` jam) |
| `GET` | `/api/kejadian` | Wajib | `ringkasan` | Daftar log kejadian terbaru (perubahan risiko, scan masuk) |
| `GET` | `/api/barang` | Wajib | `riwayat` | Ringkasan daftar barang/batch terbaru untuk panel Ringkasan |
| `GET` | `/api/tracking` | Wajib | `riwayat` | Daftar lengkap riwayat tracking QR (mendukung pencarian & filter) |
| `GET` | `/api/tracking/:kode` | Wajib | `riwayat` | Detail lengkap 1 batch QR (varietas, lot, MC, grade, target silo, & snapshot) |
| `POST` | `/api/kontrol` | Wajib | `kendali` | Kirim perintah aktuator (`mode`, `fan`, `vent`, `conveyor`, `reject`) ke MQTT |
| `GET` | `/api/kamera/snapshots` | Wajib | `kamera` | Daftar foto snapshot hasil scan QR terbaru untuk galeri |
| `GET` | `/api/snapshots/:file` | Publik | `kamera` | Menyajikan berkas gambar JPEG dari folder `data/snapshots/` |

### Ambang Batas Risiko & Histeresis (`core/risk/risk.go`)

| Parameter | Batas Naik `WARNING` | Pulih `WARNING` | Batas Naik `CRITICAL` | Pulih `CRITICAL` |
|---|:---:|:---:|:---:|:---:|
| **Suhu (`°C`)** | `> 35°C` | `< 33°C` | `> 40°C` | `< 38°C` |
| **Kelembapan (`%RH`)** | `> 65%` | `< 62%` | `> 75%` | `< 72%` |
| **Gas (`ADC`)** | `> 2175` | `< 2050` | `> 2500` | `< 2375` |

---

## 6. Skema Database SQLite (`data/silo.db`)

Database menggunakan **SQLite mode `WAL`** (`busy_timeout=5000`, `foreign_keys=1`, `MaxOpenConns=1`) yang diinisialisasi otomatis di `core/db/db.go`. Data `readings` dan `events` yang lebih tua dari **`RETENTION_DAYS=30` hari** dibersihkan otomatis tiap 1 jam (`PurgeOlderThan`).

```mermaid
erDiagram
    users {
        INTEGER id PK "AUTOINCREMENT"
        TEXT email UK "NOT NULL, UNIQUE"
        TEXT nama "NOT NULL"
        TEXT password_hash "bcrypt hash"
    }

    readings {
        INTEGER id PK "AUTOINCREMENT"
        INTEGER ts "Unix timestamp (INDEX idx_readings_ts)"
        TEXT device_id "Contoh: silo-01"
        REAL temperature "Suhu DHT22 (C)"
        REAL humidity "Kelembapan DHT22 (%RH)"
        REAL gas_level "Nilai gas MQ-2 (ADC)"
        TEXT risk "NORMAL | WARNING | CRITICAL"
        INTEGER fan "0=OFF, 1=ON"
        INTEGER buzzer "0=OFF, 1=ON"
        TEXT mode "AUTO | MANUAL"
        TEXT conveyor "STOPPED | RUNNING | SCANNING | ERROR"
        REAL distance_cm "Jarak HC-SR04 (cm)"
        INTEGER vent "0=Tutup, 1=Buka"
    }

    scans {
        INTEGER id PK "AUTOINCREMENT"
        INTEGER ts "Unix timestamp (INDEX idx_scans_ts)"
        TEXT device_id "Contoh: silo-01"
        TEXT batch_id UK "UNIQUE (UPSERT on conflict)"
        TEXT material "Varietas / bahan baku"
        TEXT payload "JSON mentah isi QR lengkap"
        TEXT snapshot "Nama file JPEG di data/snapshots/"
    }

    events {
        INTEGER id PK "AUTOINCREMENT"
        INTEGER ts "Unix timestamp (INDEX idx_events_ts)"
        TEXT device_id "Contoh: silo-01"
        TEXT jenis "Contoh: RISIKO, SCAN"
        TEXT level "INFO | WARNING | CRITICAL"
        TEXT pesan "Deskripsi kejadian terbaca operator"
    }
```

### Penjelasan 4 Tabel & Penyimpanan File

| Tabel | Indeks | Peran & Mekanisme Khusus |
|---|---|---|
| **`users`** | `UNIQUE(email)` | Menyimpan akun operator/admin (di-upsert saat startup dari `ADMIN_EMAIL` & `ADMIN_PASSWORD` di `.env` dalam bentuk hash `bcrypt`) |
| **`readings`** | `idx_readings_ts(ts)` | Time-series seluruh pembacaan telemetri tiap ~2 detik; dipakai halaman `/ringkasan`, grafik tren, dan status aktuator di `/kendali`. Retensi otomatis 30 hari |
| **`scans`** | `idx_scans_ts(ts)`, `UNIQUE(batch_id)` | Riwayat seluruh barang **VALID** yang lulus scan QR. Memakai `ON CONFLICT(batch_id) DO UPDATE` sehingga pemindaian ulang kode batch yang sama memperbarui timestamp & mempertahankan `payload`/`snapshot` tanpa duplikasi baris |
| **`events`** | `idx_events_ts(ts)` | Audit log perubahan status risiko (misal `NORMAL → WARNING`) dan masuknya batch baru. Retensi otomatis 30 hari |
| **Folder `data/snapshots/`** | *(Filesystem)* | Menyimpan file `.jpg` hasil decode `snapshot_b64` dari MQTT agar database SQLite tetap ringan (tabel `scans` hanya menyimpan nama filenya) |
