# M-Files Analytics & Dashboard Report Gateway

Sebuah mesin dashboard pelaporan berbasis konfigurasi real-time yang terhubung langsung ke REST API M-Files Web Service (MFWS). Proyek ini melakukan agregasi, penelusuran (traversal), dan visualisasi data M-Files vault menggunakan grafik interaktif yang modern.

---

## 🚀 Fitur Utama

* **8 Widget Analitik Actionable**: Dashboard dilengkapi 8 chart bawaan yang dirancang untuk kebutuhan nyata pengelolaan dokumen M-Files — mulai dari distribusi class, workflow tracking, checkout monitoring, hingga trend aktivitas bulanan.
* **Pelaporan Berbasis Konfigurasi**: Menambahkan atau mengubah laporan cukup dengan memperbarui file konfigurasi JSON (`config/reports.json`).
* **Penelusuran View Hierarkis (Rekursif)**: Secara otomatis menelusuri view bersarang (nested views), sub-view, folder virtual, dan tingkat pengelompokan (grouping levels) M-Files (misalnya memproses path seperti `/views/v124/v117/items` atau `/views/v2/L8/items`).
* **Visualisasi Data Interaktif**: Menyajikan grafik responsif yang modern (Doughnut, Bar, Pie, Area, Horizontal Bar) yang ditenagai oleh ApexCharts.
* **Manajer Koneksi Dinamis**: Uji dan perbarui endpoint vault, kredensial pengguna, serta view pelaporan aktif langsung dari dropdown pilihan di UI (tanpa perlu mengetik ID secara manual).
* **Penerjemah Metadata (Translator)**: Mengambil struktur `/structure/classes` dan `/structure/objecttypes` secara otomatis dari vault untuk memetakan ID numerik mentah ke nama ramah yang mudah dibaca (misalnya mengubah Class ID `31` menjadi `"Employee"`).
* **Mode Demo Sandbox**: Coba dashboard secara instan menggunakan data simulasi lokal (mock data) cukup dengan mengaktifkan tombol sakelar, tanpa memerlukan koneksi aktif ke server M-Files.

---

## 📊 Dashboard Report Widgets

Dashboard menyediakan **8 widget analitik** yang tersusun dalam 3 baris:

### Baris 1 — Core Document Analytics

| Widget | Tipe Chart | Insight |
|--------|------------|---------|
| **Document Distribution** | Doughnut | Komposisi dokumen per Class dengan total di tengah |
| **Workflow State Pipeline** | Horizontal Bar | Tracking bottleneck workflow — mana yang "stuck" |
| **Object Type Breakdown** | Pie | Proporsi Documents vs Contacts vs Projects |

### Baris 2 — Operational Intelligence

| Widget | Tipe Chart | Insight |
|--------|------------|---------|
| **Top Document Classes** | Bar | Top 10 Class paling banyak — capacity planning |
| **Checkout Activity** | Doughnut | Berapa dokumen sedang dikerjakan vs tersedia |
| **File Type Distribution** | Pie | PDF vs DOCX vs XLSX — format compliance |

### Baris 3 — Trends & Comparison

| Widget | Tipe Chart | Insight |
|--------|------------|---------|
| **Modification Timeline** | Area | Trend aktivitas modifikasi dokumen per bulan (12 bulan terakhir) |
| **Document Volume by Views** | Bar | Perbandingan volume dokumen antar folder/views |

### Summary Stats Bar

Di bagian atas dashboard, terdapat 4 kartu ringkasan:
- **Active Reports** — Jumlah widget report yang aktif
- **Total Objects** — Total objek yang teragregasi dari semua report
- **Checked Out** — Jumlah dokumen yang sedang di-checkout (warna kuning jika > 0)
- **System State** — Status koneksi: `Live` (hijau) atau `Demo` (kuning)

---

## 🛠️ Arsitektur & Teknologi

### Backend (Node.js & Express)
* Terletak di direktori root.
* Mengambil data secara rekursif dari REST endpoint M-Files menggunakan penelusuran paralel berbasis Promise.
* Melakukan pengelompokan data in-memory, penghapusan duplikasi, dan caching struktur metadata vault.
* Mengelola token autentikasi secara dinamis untuk mencegah terjadinya kunci "token storm" akibat query konkuren yang banyak.
* **6 mode agregasi data**: `class`, `state`, `type`, `checkout`, `extension`, `modified-month`, dan `views`.

### Frontend (Vue 3, Vite & Tailwind CSS)
* Terletak di dalam folder `/frontend`.
* Memiliki antarmuka tema gelap (dark mode) dengan desain glassmorphism yang modern dan premium.
* Menggunakan Axios untuk berkomunikasi dengan server REST API gateway lokal.
* Mendukung 5 tipe chart: `bar`, `pie`, `doughnut`, `area`, dan `line`.

---

## ⚙️ Pengaturan Konfigurasi

Buat berkas `.env` di direktori root untuk mengatur nilai default koneksi Anda:

```env
MFWS_URL=http://localhost/REST
MFWS_USERNAME=Admin
MFWS_PASSWORD=password_anda
MFWS_VAULT_GUID={CF1079B6-08D7-466D-868B-A2894F6F98FF}
PORT=3000
```

---

## 🏃 Cara Menjalankan Aplikasi

### 1. Prasyarat
Pastikan Anda sudah menginstal [Node.js](https://nodejs.org/) (versi 16+ disarankan).

### 2. Instalasi Dependensi
Jalankan perintah berikut di direktori root untuk menginstal dependensi backend dan frontend:
```bash
# Instal dependensi backend
npm install

# Instal dependensi frontend
npm run install:frontend
```

### 3. Menjalankan Server Development
Jalankan kedua server (backend di port `3000` dan frontend dev server di port `5173`) secara bersamaan:
```bash
npm run dev
```

Buka browser Anda dan akses ke [http://localhost:5173](http://localhost:5173).

### 4. Membuat Build Produksi
Untuk melakukan kompilasi aset frontend siap dideploy:
```bash
npm run build
```

---

## 📋 Konfigurasi View Mapping

Di halaman **Config / Settings**, terdapat 4 dropdown untuk memetakan M-Files View ke widget report:

| Dropdown | Widget yang Dilayani |
|----------|---------------------|
| **Primary Document View** | Document Distribution, Top Classes, Checkout Activity, File Type Distribution, Modification Timeline |
| **Workflow Status View** | Workflow State Pipeline |
| **Objects by Type View** | Object Type Breakdown |
| **Documents by Views Source** | Document Volume by Views (kosongkan untuk crawl semua root view) |

> **Tip:** Cukup set "Primary Document View" ke satu view yang berisi semua dokumen Anda (misalnya "All Documents"), dan 5 widget akan otomatis mendapat data dari sumber yang sama dengan mode agregasi berbeda.

---

## 🔧 Menambahkan / Mengubah Laporan

Laporan dikonfigurasi di dalam berkas [config/reports.json](config/reports.json). Untuk menambahkan laporan baru, cukup tambahkan objek konfigurasi ke dalam array JSON:

```json
{
  "id": "my-custom-report",
  "title": "Judul Laporan Kustom",
  "type": "bar",
  "sourceViewId": "124",
  "groupBy": "class"
}
```

### Deskripsi Field Konfigurasi:

| Field | Deskripsi |
|-------|-----------|
| `id` | Identifikasi unik untuk endpoint laporan (juga digunakan sebagai URL path) |
| `title` | Judul yang ditampilkan pada bagian atas kartu grafik |
| `type` | Gaya grafik visual: `bar`, `pie`, `doughnut`, `area`, `line` |
| `sourceViewId` | ID View M-Files sumber data. Kosongkan untuk `docs-by-views` agar merujuk semua root view |
| `groupBy` | Mode agregasi data: `class`, `state`, `type`, `checkout`, `extension`, `modified-month`, atau `views` |

### Mode Agregasi (`groupBy`):

| Mode | Penjelasan |
|------|------------|
| `class` | Mengelompokkan objek berdasarkan Class (contoh: Purchase Invoice, Contract, dll) |
| `state` | Mengelompokkan berdasarkan Workflow State (contoh: Draft, Under Review, Approved) |
| `type` | Mengelompokkan berdasarkan Object Type (contoh: Document, Contact, Project) |
| `checkout` | Mengelompokkan menjadi "Checked Out" vs "Available" |
| `extension` | Mengelompokkan berdasarkan ekstensi file (PDF, DOCX, XLSX, dll) |
| `modified-month` | Mengelompokkan berdasarkan bulan terakhir dimodifikasi (timeline 12 bulan terakhir) |
| `views` | Menghitung jumlah item di setiap sub-view dari parent view yang dipilih |

---

## 📁 Struktur Proyek

```
Dashboard Report M-Files/
├── server.js                  # Backend Express server & M-Files gateway
├── start-project.js           # Cross-platform startup script
├── package.json               # Root dependencies & scripts
├── .env                       # Konfigurasi koneksi vault (tidak di-commit)
├── config/
│   ├── reports.json           # Definisi 8 widget report
│   └── vaultStore.js          # In-memory vault settings store
├── frontend/
│   ├── src/
│   │   ├── App.vue            # Layout utama, sidebar, dashboard & config tabs
│   │   ├── main.js            # Vue app entry point
│   │   ├── style.css          # Global CSS & design system tokens
│   │   └── components/
│   │       ├── DashboardChart.vue   # Chart widget (bar, pie, doughnut, area, line)
│   │       └── VaultSettings.vue    # Connection & view mapping config UI
│   ├── vite.config.js
│   └── package.json
├── Ref_API_Mfiles.json        # Referensi Postman Collection M-Files REST API
├── test-api.js                # Integration test script
└── sit-test.js                # System Integration Testing suite
```

> **Catatan:** Proyek ini dirancang khusus untuk vault M-Files dan memerlukan akses ke M-Files Web Service REST API.