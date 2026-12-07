# 📦 Artilia — Sistem Manajemen Inventori & Peminjaman Barang (Legacy Edition)

**Artilia** adalah sistem informasi manajemen inventori berbasis web untuk mengelola stok barang, barang masuk/keluar, peminjaman aset, pemeliharaan, pengadaan, serta pelaporan dengan dukungan multi-role (**Admin**, **Operator**, dan **User**).

> [!NOTE]
> Pengembangan versi lanjutan (dengan modul *Workshop Digital Twin*, *Defect Scanner*, *Kalibrasi*, dan *K3 Safety*) berada di repository [`artilia-apps`](https://github.com/rayyanbabab/artilia-apps).

---

## 🚀 Fitur Utama

- **Autentikasi & Manajemen User**: Kontrol akses berbasis peran (*Admin*, *Operator*, *User*) serta manajemen profil pengguna.
- **Inventori Terstruktur**: Pengelolaan data barang, kategori, pemasok (*supplier*), lokasi penyimpanan, dan impor data massal.
- **Sirkulasi Barang & Peminjaman**: Tracking barang masuk/keluar, pengajuan peminjaman, persetujuan admin, serta pemindaian kode (*scan*).
- **Pengadaan & Pemeliharaan**: Pengelolaan permintaan pengadaan (*procurement*) dan pencatatan *maintenance* barang.
- **Analitik & Laporan**: Dashboard statistik, riwayat aktivitas pengguna, notifikasi, serta ekspor laporan PDF & Excel.

---

## 🛠️ Tech Stack

- **Backend**: PHP 8.2+, Laravel, Blade, Livewire, Inertia.js
- **Frontend**: Vue 3, Tailwind CSS, Vite
- **Ekspor & QR**: `barryvdh/laravel-dompdf`, `phpoffice/phpspreadsheet`, `simplesoftwareio/simple-qrcode`
- **Database**: MySQL / MariaDB

---

## ⚙️ Instalasi & Menjalankan Secara Lokal

1. **Clone repository & install dependensi**
   ```bash
   git clone https://github.com/rayyanbabab/artilia.git
   cd artilia
   composer install
   npm install
   ```

2. **Setup `.env` & database**
   ```bash
   cp .env.example .env
   php artisan key:generate
   php artisan migrate --seed
   ```

3. **Jalankan aplikasi**
   ```bash
   php artisan serve
   npm run dev
   ```
