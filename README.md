<div align="center">

![Platform Microservices Restoran](assets/header.svg)

<br>

![Architecture](https://img.shields.io/badge/Architecture-Microservices-0b1422?style=for-the-badge&logo=docker&logoColor=2496ED)
![Frontend](https://img.shields.io/badge/Frontend-React-0b1422?style=for-the-badge&logo=react&logoColor=61DAFB)
![Backend](https://img.shields.io/badge/Backend-Node.js-0b1422?style=for-the-badge&logo=nodedotjs&logoColor=339933)
![Gateway](https://img.shields.io/badge/Gateway-API_Gateway-0b1422?style=for-the-badge&logoColor=ff8a4c)
![Proxy](https://img.shields.io/badge/Proxy-Nginx-0b1422?style=for-the-badge&logo=nginx&logoColor=009639)
![Container](https://img.shields.io/badge/Container-Docker-0b1422?style=for-the-badge&logo=docker&logoColor=2496ED)

<br>

**Platform manajemen restoran terdistribusi** dengan arsitektur microservices,
routing API Gateway, reverse proxy Nginx, kontainerisasi Docker, dan monitoring.

<br>

[Repository](https://github.com/defrisdoloksaribu/restaurant-microservices-system) · [Portfolio](https://deefrissdoloks.github.io/defris-dolokaribu-portfolio/) · [Email](mailto:defrisdoloksaribu@gmail.com)

</div>

---

## 📑 Daftar Isi

- [✨ Gambaran Umum](#-gambaran-umum)
- [🧩 Apa itu Microservices?](#-apa-itu-microservices)
- [🧠 Arsitektur Sistem](#-arsitektur-sistem)
- [🚀 Daftar Layanan](#-daftar-layanan)
- [🛠️ Teknologi yang Digunakan](#️-teknologi-yang-digunakan)
- [📂 Struktur Proyek](#-struktur-proyek)
- [🔥 Fitur-Fitur](#-fitur-fitur)
- [⚙️ Panduan Instalasi](#️-panduan-instalasi)
- [▶️ Cara Menjalankan Proyek](#️-cara-menjalankan-proyek)
- [🌍 Akses Aplikasi](#-akses-aplikasi)
- [🔌 Endpoint API](#-endpoint-api)
- [🐳 Perintah Docker](#-perintah-docker)
- [📈 Konsep Skalabilitas](#-konsep-skalabilitas)
- [🗺️ Roadmap Pengembangan](#️-roadmap-pengembangan)
- [🔧 Troubleshooting](#-troubleshooting)
- [👨‍💻 Kontributor](#-kontributor)
- [📞 Kontak](#-kontak)
- [📄 Lisensi](#-lisensi)

---

## ✨ Gambaran Umum

**Platform Microservices Restoran** adalah sistem terdistribusi yang dirancang untuk mensimulasikan ekosistem restoran yang dapat diskalakan, dengan prinsip arsitektur cloud-native modern.

Aplikasi ini dipisah menjadi layanan-layanan independen. Setiap komponen bisa dikembangkan, di-deploy, dan diskalakan sendiri tanpa mengganggu layanan lain.

### 🎯 Tujuan Utama Proyek

| Tujuan | Keterangan |
|--------|------------|
| **Modularitas** | Membangun arsitektur backend yang terpisah berdasarkan domain bisnis |
| **Skalabilitas** | Kemampuan menambah kapasitas sistem dengan mudah |
| **Maintainability** | Memudahkan pemeliharaan karena setiap service terpisah |
| **Teknologi Modern** | Menggunakan Docker, API Gateway, dan Nginx |
| **Monitoring** | Menyediakan pemantauan infrastruktur |

---

## 🧩 Apa itu Microservices?

<details open>
<summary><b>Penjelasan sederhana dengan analogi restoran</b></summary>

Bayangkan sebuah restoran besar yang memiliki:

- **Dapur** → Menu Service
- **Kasir** → Payment Service
- **Pelayan** → Order Service
- **Manajer** → User Service
- **Supervisor** → Monitoring Service

Setiap bagian bekerja **secara independen**, tetapi **saling berkomunikasi** untuk menjalankan restoran dengan baik.

</details>

### ✅ Keuntungan Microservices

- **Isolasi kesalahan**: jika satu service error, yang lain tetap berjalan
- **Pengembangan paralel**: tim berbeda bisa mengerjakan service berbeda
- **Skalabilitas fleksibel**: hanya scale service yang membutuhkan
- **Teknologi beragam**: setiap service bisa memakai bahasa berbeda
- **Deploy independen**: update satu service tanpa mengganggu yang lain

### ⚖️ Perbandingan dengan Monolith

| Aspek | Monolith | Microservices |
|-------|----------|---------------|
| **Struktur** | Satu aplikasi besar | Banyak aplikasi kecil |
| **Deployment** | Deploy semua sekaligus | Deploy per service |
| **Scaling** | Scale seluruh aplikasi | Scale service tertentu |
| **Technology** | Satu tech stack | Bisa berbeda-beda |
| **Complexity** | Sederhana di awal | Kompleks di awal |
| **Maintenance** | Sulit saat membesar | Lebih mudah |

---

## 🧠 Arsitektur Sistem

```mermaid
flowchart TB
    Client[👤 Pengguna/Browser]

    subgraph EP["Entry Point"]
        Nginx[🔒 Nginx Reverse Proxy<br/>Port 80]
    end

    subgraph API["API Layer"]
        Gateway[🚪 API Gateway<br/>Port 8080]
    end

    subgraph FE["Frontend Layer"]
        Frontend[⚛️ React Frontend<br/>Port 5000]
    end

    subgraph MS["Microservices Layer"]
        User[👥 User Service<br/>Port 3000]
        Menu[📋 Menu Service<br/>Port 3002]
        Order1[📦 Order Service 1<br/>Port 3001]
        Order2[📦 Order Service 2<br/>Port 3005]
        Payment[💳 Payment Service<br/>Port 3003]
        Monitor[📊 Monitoring Service<br/>Port 3004]
    end

    Client --> Nginx
    Nginx --> Frontend
    Nginx --> Gateway

    Gateway --> User
    Gateway --> Menu
    Gateway --> Order1
    Gateway --> Order2
    Gateway --> Payment
    Gateway --> Monitor

    style Nginx fill:#009639,color:#fff
    style Gateway fill:#ff6b35,color:#fff
    style Frontend fill:#61DAFB,color:#000
    style User fill:#4CAF50,color:#fff
    style Menu fill:#2196F3,color:#fff
    style Order1 fill:#FF9800,color:#fff
    style Order2 fill:#FF9800,color:#fff
    style Payment fill:#9C27B0,color:#fff
    style Monitor fill:#F44336,color:#fff
```

### 📝 Penjelasan Komponen

| Komponen | Fungsi | Analogi |
|----------|--------|---------|
| **Nginx** | Reverse proxy yang menerima semua request dari luar | 🛡️ Satpam depan restoran |
| **API Gateway** | Meneruskan request ke service yang tepat | 🛎️ Resepsionis |
| **Frontend** | Antarmuka pengguna berbasis React | 📱 Menu digital pelanggan |
| **User Service** | Kelola data pengguna, login, registrasi | 🪪 Bagian membership |
| **Menu Service** | Kelola menu makanan dan minuman | 👨‍🍳 Bagian dapur |
| **Order Service** | Proses pesanan (2 instance) | 🧾 Pelayan |
| **Payment Service** | Proses pembayaran | 💰 Kasir |
| **Monitoring** | Pantau kesehatan semua service | 🔭 Supervisor |

---

## 🚀 Daftar Layanan

| Nama Service | Port | Deskripsi | Status |
|--------------|:----:|-----------|:------:|
| **Frontend** | `5000` | Aplikasi React untuk customer, dibangun dengan Vite + TypeScript | ✅ |
| **API Gateway** | `8080` | Pintu masuk semua request API, routing ke service terkait | ✅ |
| **User Service** | `3000` | Manajemen user, autentikasi, profil | ✅ |
| **Menu Service** | `3002` | CRUD menu makanan, kategori, harga | ✅ |
| **Order Service 1** | `3001` | Instance pertama untuk proses pesanan | ✅ |
| **Order Service 2** | `3005` | Instance kedua untuk load balancing | ✅ |
| **Payment Service** | `3003` | Proses pembayaran, invoice, riwayat | ✅ |
| **Monitoring** | `3004` | Health check, metrics, status semua service | ✅ |
| **Nginx** | `80` | Reverse proxy dan load balancer | ✅ |

<!-- Status ✅ di tabel di atas ditulis sesuai dokumen asli. Periksa ulang: di roadmap, integrasi database masih "dalam pengerjaan". -->

---

## 🛠️ Teknologi yang Digunakan

<table>
<tr>
<td width="33%" valign="top">

**🎨 Frontend**

| Teknologi | Versi | Kegunaan |
|---|:---:|---|
| React | 18.x | Library UI |
| Vite | 5.x | Build tool cepat |
| TypeScript | 5.x | Type safety |
| TailwindCSS | 3.x | Utility CSS |
| Axios | 1.x | HTTP client |

</td>
<td width="33%" valign="top">

**⚙️ Backend**

| Teknologi | Versi | Kegunaan |
|---|:---:|---|
| Node.js | 18+ | Runtime server |
| Express.js | 4.x | Framework web |
| REST API | – | Komunikasi antar layanan |

</td>
<td width="33%" valign="top">

**🏗️ Infrastructure & DevOps**

| Teknologi | Versi | Kegunaan |
|---|:---:|---|
| Docker | Latest | Kontainerisasi |
| Docker Compose | Latest | Orkestrasi multi-container |
| Nginx | Latest | Reverse proxy & load balancer |

</td>
</tr>
</table>

---

## 📂 Struktur Proyek

```text
restaurant-microservices-main/
│
├── 📁 frontend/              # Aplikasi React
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── Dockerfile
│   └── vite.config.ts
│
├── 📁 gateway/               # API Gateway
│   ├── src/
│   ├── package.json
│   └── Dockerfile
│
├── 📁 user/                  # User Service
│   ├── src/index.js
│   ├── package.json
│   └── Dockerfile
│
├── 📁 menu/                  # Menu Service
├── 📁 payment/               # Payment Service
├── 📁 monitoring/            # Monitoring Service
├── 📁 order-service-1/       # Order Service instance 1
├── 📁 order-service-2/       # Order Service instance 2
│
├── 📁 nginx/                 # Konfigurasi Nginx
│   ├── nginx.conf
│   └── Dockerfile
│
├── 📄 docker-compose.yml     # Orkestrasi semua container
├── 📄 .gitignore
└── 📄 README.md
```

<details>
<summary><b>Penjelasan setiap folder</b></summary>

- **`frontend/`**: aplikasi React yang menjadi tampilan untuk pengguna akhir.
- **`gateway/`**: service yang menerima semua request dari frontend dan meneruskannya ke service yang tepat.
- **`user/`, `menu/`, `payment/`, `monitoring/`, `order-service-1/`, `order-service-2/`**: masing-masing adalah microservice independen dengan tanggung jawab spesifik.
- **`nginx/`**: konfigurasi reverse proxy untuk routing HTTP.
- **`docker-compose.yml`**: file konfigurasi untuk menjalankan semua service sekaligus dengan satu perintah.

</details>

---

## 🔥 Fitur-Fitur

### ✅ Sudah Diimplementasikan

| Fitur | Deskripsi |
|-------|-----------|
| Arsitektur Microservices | Pemisahan service berdasarkan domain |
| API Gateway Routing | Routing otomatis ke service terkait |
| Docker Containerization | Semua service berjalan di container |
| Nginx Reverse Proxy | Routing HTTP dan load balancing |
| Monitoring Service | Health check semua service |
| Multiple Order Instances | 2 instance order service |
| Frontend Integration | React app terintegrasi dengan backend |
| Health Check Endpoints | Setiap service punya endpoint `/health` |

### 🔄 Dalam Pengembangan

| Fitur | Target |
|-------|--------|
| Stock Management | Kelola stok bahan makanan |
| Database Integration | PostgreSQL untuk data persisten |
| JWT Authentication | Keamanan dengan token |
| Admin Dashboard | Panel admin untuk monitoring |
| Analytics System | Laporan penjualan dan statistik |

### 📋 Rencana Masa Depan

| Fitur | Deskripsi |
|-------|-----------|
| Redis Caching | Cache untuk performa lebih cepat |
| Kubernetes | Deployment ke K8s |
| CI/CD Pipeline | Otomasi testing dan deployment |
| Prometheus & Grafana | Monitoring dan visualisasi metrics |
| Auto Scaling | Otomatis scale berdasarkan load |

---

## ⚙️ Panduan Instalasi

### 📋 Prasyarat

| Software | Versi Minimum | Link Download |
|----------|---------------|---------------|
| **Docker** | Latest | [Download Docker](https://www.docker.com/get-started) |
| **Docker Compose** | Latest | [Download Docker Compose](https://docs.docker.com/compose/install/) |
| **Node.js** | 18.x atau lebih | [Download Node.js](https://nodejs.org/) |
| **Git** | Latest | [Download Git](https://git-scm.com/) |

<details>
<summary><b>🔍 Cek versi terpasang</b></summary>

```bash
docker --version
docker compose version
node --version
git --version
```

</details>

### 📥 Langkah-Langkah Instalasi

**Langkah 1: Clone repository**

```bash
git clone https://github.com/defrisdoloksaribu/restaurant-microservices-system.git
```

**Langkah 2: Masuk ke folder proyek**

```bash
cd restaurant-microservices-system
```

**Langkah 3: Verifikasi struktur**

```bash
# Windows
dir

# Linux / macOS
ls -la
```

Pastikan folder `frontend`, `gateway`, `user`, `menu`, dan lainnya ada.

> 💡 Repository di atas memakai nama `restaurant-microservices-system` sesuai daftar repositori GitHub. Jika nama folder hasil clone berbeda, sesuaikan perintah `cd`.

---

## ▶️ Cara Menjalankan Proyek

### Metode 1: Jalankan semua service sekaligus (Recommended)

```bash
# Build dan jalankan
docker compose up --build

# Jalankan di background
docker compose up -d

# Lihat logs real-time
docker compose logs -f
```

| Perintah | Penjelasan |
|----------|------------|
| `docker compose up` | Jalankan semua container |
| `--build` | Build ulang image (pertama kali atau setelah ada perubahan kode) |
| `-d` | Detached mode, berjalan di background |
| `logs -f` | Follow mode, log tampil real-time |

### Metode 2: Jalankan service tertentu

```bash
# Hanya frontend dan gateway
docker compose up frontend gateway

# Hanya monitoring
docker compose up monitoring
```

### 🛑 Menghentikan aplikasi

```bash
# Stop semua container
docker compose down

# Stop dan hapus volume (data persisten ikut terhapus)
docker compose down -v

# Stop dan hapus image
docker compose down --rmi all
```

> ⚠️ `down -v` akan menghapus volume. Gunakan hanya jika data memang ingin dihapus.

---

## 🌍 Akses Aplikasi

| Service | URL | Keterangan |
|---------|-----|------------|
| **Nginx Proxy** | [http://localhost](http://localhost) | 🚪 Entry point utama |
| **Frontend** | [http://localhost:5000](http://localhost:5000) | 🎨 Aplikasi React |
| **API Gateway** | [http://localhost:8080](http://localhost:8080) | 🔀 Gateway API |
| **User Service** | [http://localhost:3000](http://localhost:3000) | 👥 Service user |
| **Menu Service** | [http://localhost:3002](http://localhost:3002) | 📋 Service menu |
| **Order Service 1** | [http://localhost:3001](http://localhost:3001) | 📦 Order instance 1 |
| **Order Service 2** | [http://localhost:3005](http://localhost:3005) | 📦 Order instance 2 |
| **Payment Service** | [http://localhost:3003](http://localhost:3003) | 💳 Service payment |
| **Monitoring** | [http://localhost:3004](http://localhost:3004) | 📊 Service monitoring |

Untuk tes cepat, buka `http://localhost:5000` di browser.

---

## 🔌 Endpoint API

<details open>
<summary><b>👥 User Service · <code>localhost:3000</code></b></summary>

| Method | Endpoint | Deskripsi | Response |
|:---:|----------|-----------|----------|
| `GET` | `/user` | Ambil semua user | `{ users: [...] }` |
| `GET` | `/health` | Health check | `{ status: "OK" }` |

```bash
curl http://localhost:3000/user
```

</details>

<details>
<summary><b>📋 Menu Service · <code>localhost:3002</code></b></summary>

| Method | Endpoint | Deskripsi | Response |
|:---:|----------|-----------|----------|
| `GET` | `/menu` | Ambil semua menu | `{ menus: [...] }` |
| `GET` | `/health` | Health check | `{ status: "OK" }` |

```bash
curl http://localhost:3002/menu
```

</details>

<details>
<summary><b>📦 Order Service · <code>localhost:3001</code> atau <code>3005</code></b></summary>

| Method | Endpoint | Deskripsi | Response |
|:---:|----------|-----------|----------|
| `GET` | `/order` | Ambil semua order | `{ orders: [...] }` |
| `GET` | `/health` | Health check | `{ status: "OK" }` |

```bash
curl http://localhost:3001/order
```

</details>

<details>
<summary><b>💳 Payment Service · <code>localhost:3003</code></b></summary>

| Method | Endpoint | Deskripsi | Response |
|:---:|----------|-----------|----------|
| `GET` | `/payment` | Ambil info pembayaran | `{ payments: [...] }` |
| `GET` | `/health` | Health check | `{ status: "OK" }` |

```bash
curl http://localhost:3003/payment
```

</details>

<details>
<summary><b>📊 Monitoring Service · <code>localhost:3004</code></b></summary>

| Method | Endpoint | Deskripsi | Response |
|:---:|----------|-----------|----------|
| `GET` | `/monitoring` | Status semua service | `{ services: [...] }` |
| `GET` | `/health` | Health check | `{ status: "OK" }` |

```bash
curl http://localhost:3004/monitoring
```

</details>

### ❤️ Health Check Semua Service

```bash
curl http://localhost:3000/health   # User
curl http://localhost:3002/health   # Menu
curl http://localhost:3001/health   # Order
curl http://localhost:3003/health   # Payment
curl http://localhost:3004/health   # Monitoring
```

Contoh response:

```json
{
  "status": "OK",
  "service": "User Service",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

## 🐳 Perintah Docker

<details open>
<summary><b>📊 Status dan log</b></summary>

```bash
docker compose ps             # container yang berjalan
docker compose ps -a          # termasuk yang berhenti
docker compose logs           # semua log
docker compose logs -f gateway
docker compose logs --tail=100
```

</details>

<details>
<summary><b>🔁 Restart dan rebuild</b></summary>

```bash
docker compose restart                 # semua service
docker compose restart user menu payment

docker compose up --build              # rebuild semua
docker compose up --build monitoring   # rebuild satu service
docker compose build --no-cache        # rebuild tanpa cache
```

</details>

<details>
<summary><b>🔧 Masuk ke container dan resource</b></summary>

```bash
docker compose exec user sh
docker compose exec frontend sh
docker compose exec user npm --version

docker stats
docker stats user gateway
```

</details>

<details>
<summary><b>🧹 Hapus container, volume, dan image</b></summary>

```bash
docker compose down
docker compose down -v
docker compose down -v --rmi all
docker compose down -v --rmi all --remove-orphans
```

</details>

---

## 📈 Konsep Skalabilitas

**Skalabilitas** adalah kemampuan sistem untuk menangani peningkatan beban dengan menambah resource.

| Jenis | Penjelasan | Contoh |
|-------|------------|--------|
| **Vertical Scaling** | Menambah resource (CPU, RAM) pada satu server | Upgrade dari 2 core ke 8 core |
| **Horizontal Scaling** | Menambah jumlah server atau instance | Dari 1 instance jadi 5 instance |

> ✅ Proyek ini menggunakan **Horizontal Scaling**.

### 🧱 Fitur skalabilitas dalam proyek

1. **Multiple Order Service instances**: 2 instance Order Service (port 3001 dan 3005). Jika traffic tinggi, request bisa didistribusikan ke keduanya.
2. **Stateless services**: service tidak menyimpan state di memory, sehingga mudah di-scale.
3. **API Gateway**: berfungsi sebagai load balancer yang mendistribusikan request.
4. **Docker-based**: menambah instance semudah menjalankan container baru.

### 🧪 Cara scale service

```bash
# Order Service menjadi 5 instance
docker compose up --scale order-service-1=5

# User Service menjadi 3 instance
docker compose up --scale user=3

# Beberapa service sekaligus
docker compose up --scale user=3 --scale order-service-1=5
```

Setelah scale, cek hasilnya:

```bash
docker compose ps
docker stats
```

> ⚠️ Service yang di-scale tidak boleh memakai port host yang tetap (mis. `3001:3001`), karena instance kedua akan bentrok port. Gunakan port internal saja dan biarkan Gateway/Nginx yang meneruskan request.

---

## 🗺️ Roadmap Pengembangan

### 🟢 Phase 1: Foundation (Selesai)

| Fitur | Keterangan |
|-------|------------|
| Core Microservices | User, Menu, Order, Payment, Monitoring |
| API Gateway | Routing dan load balancing |
| Docker Infrastructure | Containerization semua service |
| Reverse Proxy | Nginx sebagai entry point |
| Monitoring Service | Health check dan status |

### 🟡 Phase 2: Enhancement (Sedang Dikerjakan)

| Fitur | Target |
|-------|--------|
| PostgreSQL Integration | Q2 2024 |
| JWT Authentication | Q2 2024 |
| Admin Dashboard | Q2 2024 |
| Stock Management | Q3 2024 |
| Order History | Q3 2024 |

- **Database**: menyimpan data persisten
- **JWT**: keamanan autentikasi
- **Admin dashboard**: kelola semua data
- **Stock management**: tracking bahan baku

### 🔵 Phase 3: Advanced Features (Rencana)

| Fitur | Target |
|-------|--------|
| Redis Caching | Q4 2024 |
| Kubernetes Deployment | Q4 2024 |
| CI/CD Pipeline | Q4 2024 |
| Prometheus & Grafana | Q1 2025 |
| Auto Scaling | Q1 2025 |
| Message Queue (RabbitMQ) | Q1 2025 |

- **Redis**: cache untuk query yang sering diakses
- **Kubernetes**: orkestrasi yang lebih lanjut
- **CI/CD**: otomasi testing dan deployment
- **Prometheus/Grafana**: monitoring dan visualisasi
- **Auto scaling**: scale otomatis berdasarkan load
- **Message queue**: komunikasi asinkron antar service

### 🟣 Phase 4: Production Ready (Masa Depan)

| Fitur | Target |
|-------|--------|
| Security Hardening | Q2 2025 |
| Performance Optimization | Q2 2025 |
| Load Testing | Q2 2025 |
| Disaster Recovery | Q3 2025 |
| Multi-Region Deployment | Q3 2025 |

<!-- Target Q2 2024 dan Q3 2024 sudah lewat (sekarang 2026). Perbarui tanggal target atau hapus. -->

---

## 🔧 Troubleshooting

<details>
<summary><b>❌ Port sudah digunakan</b></summary>

**Error:** `bind: address already in use`

```bash
# Windows
netstat -ano | findstr :3000

# Linux / macOS
lsof -i :3000

# Matikan proses (ganti <PID>)
kill -9 <PID>
```

</details>

<details>
<summary><b>❌ <code>docker compose</code> tidak ditemukan</b></summary>

**Error:** `command not found: docker compose`

Di Windows dan macOS, Docker Compose sudah termasuk dalam Docker Desktop. Di Linux, install Docker Compose plugin sesuai dokumentasi resmi: https://docs.docker.com/compose/install/

</details>

<details>
<summary><b>❌ Container terus restart</b></summary>

**Status:** `Restarting`

```bash
docker compose logs <nama-service>
docker compose up --build <nama-service>
```

</details>

<details>
<summary><b>❌ Cannot connect to service</b></summary>

**Error:** `ECONNREFUSED` atau `Connection refused`

```bash
docker compose ps
docker network ls
docker network inspect restaurant-microservices-system_default
docker compose restart
```

</details>

<details>
<summary><b>❌ Docker kehabisan ruang disk</b></summary>

**Error:** `no space left on device`

```bash
docker container prune
docker image prune
docker system prune -a
docker system df
```

</details>

<details>
<summary><b>❌ Frontend tidak tampil</b></summary>

```bash
docker compose logs frontend
docker compose up --build frontend
```

Bersihkan cache browser (Ctrl + Shift + Delete), lalu coba akses langsung `http://localhost:5000` tanpa Nginx.

</details>

### 🆘 Minta bantuan

Buat issue di [GitHub Issues](https://github.com/defrisdoloksaribu/restaurant-microservices-system/issues) dan sertakan:

- Versi Docker: `docker --version`
- Versi Docker Compose: `docker compose version`
- OS: Windows / macOS / Linux
- Log error: `docker compose logs`

---

## 👨‍💻 Kontributor

**Defris Doloksaribu**
Computer Technology Student · Microservices & DevOps Enthusiast

[![GitHub](https://img.shields.io/badge/GitHub-defrisdoloksaribu-0b1422?style=flat-square&logo=github&logoColor=white)](https://github.com/defrisdoloksaribu)
[![Email](https://img.shields.io/badge/Email-defrisdoloksaribu%40gmail.com-0b1422?style=flat-square&logo=gmail&logoColor=ea4335)](mailto:defrisdoloksaribu@gmail.com)

### 🤝 Cara berkontribusi

1. **Fork** repository (tombol Fork di GitHub).
2. **Clone** fork kamu:
   ```bash
   git clone https://github.com/<username-kamu>/restaurant-microservices-system.git
   ```
3. **Buat branch**:
   ```bash
   git checkout -b feature/fitur-baru
   ```
4. **Commit**:
   ```bash
   git add .
   git commit -m "Menambahkan fitur baru"
   ```
5. **Push**:
   ```bash
   git push origin feature/fitur-baru
   ```
6. **Buka Pull Request** di GitHub dan jelaskan perubahanmu.

---

## 📞 Kontak

| Platform | Link |
|----------|------|
| 📧 Email | defrisdoloksaribu@gmail.com |
| 🐙 GitHub | [github.com/defrisdoloksaribu](https://github.com/defrisdoloksaribu) |

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah **MIT License**.

- ✅ Gunakan untuk proyek komersial
- ✅ Modifikasi sesuai kebutuhan
- ✅ Distribusikan ulang
- ✅ Gunakan untuk pembelajaran
- ⚠️ Sertakan copyright notice dan lisensi MIT

---

## 🎓 Yang Bisa Dipelajari

| Konsep | Level | Keterangan |
|--------|:-----:|------------|
| Microservices Architecture | ⭐⭐⭐ | Pemisahan service berdasarkan domain |
| Docker Containerization | ⭐⭐⭐ | Membuat dan mengelola container |
| API Gateway Pattern | ⭐⭐ | Routing dan load balancing |
| Reverse Proxy | ⭐⭐ | Konfigurasi Nginx |
| RESTful API | ⭐⭐ | Desain API yang baik |
| React Frontend | ⭐⭐ | Pengembangan frontend modern |
| DevOps Practices | ⭐⭐⭐ | CI/CD, monitoring, scaling |

---

## 📚 Referensi

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Node.js Documentation](https://nodejs.org/en/docs/)
- [React Documentation](https://react.dev/)
- [Express.js Documentation](https://expressjs.com/)
- [Microservices oleh Martin Fowler](https://martinfowler.com/articles/microservices.html)
- [Docker for Beginners](https://docker-curriculum.com/)
- [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)

---

<div align="center">

### 🎉 Terima kasih sudah mampir!

⭐ Star repository ini · 🔔 Watch untuk update · 🍴 Fork untuk eksperimen · 📢 Bagikan ke teman developer

<br>

© 2026 Defris Doloksaribu. All rights reserved.

<br>

![Node.js](https://img.shields.io/badge/Made%20with-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Powered%20by-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/UI-React-61DAFB?style=for-the-badge&logo=react&logoColor=black)

</div>
