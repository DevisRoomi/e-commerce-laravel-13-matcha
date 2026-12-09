# MATCHAVERSE — Aplikasi E-Commerce Full-Stack (Laravel 13)

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel 13">
  <img src="https://img.shields.io/badge/PHP-8.3+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP 8.3+">
  <img src="https://img.shields.io/badge/Tailwind_CSS-3%20%2F%204-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?style=for-the-badge&logo=alpinedotjs&logoColor=black" alt="Alpine.js">
  <img src="https://img.shields.io/badge/License-MIT-15803D?style=for-the-badge" alt="MIT License">
</p>

**MATCHAVERSE** adalah aplikasi web e-commerce *full-stack* berbasis **Laravel 13** yang mencakup halaman *storefront* pelanggan (katalog produk, keranjang belanja, *wishlist*, sistem kupon diskon) hingga panel administrasi lengkap untuk manajemen merek, kategori, produk, kupon, dan ekspor data ke Excel.

---

## Fitur Utama

### Storefront Pelanggan
- **Beranda, Tentang & Kontak** — Halaman utama etalase, profil toko, serta formulir pesan kontak.
- **Katalog & Detail Produk (`/shop`)** — Penjelajahan produk dan halaman detail berbasis *slug*.
- **Keranjang Belanja (`/cart`)** — Tambah/ubah jumlah item, hapus produk, serta penerapan dan penghapusan kode kupon diskon.
- **Wishlist (`/wishlist`)** — Simpan produk favorit, hapus item, kosongkan daftar, atau pindahkan langsung ke keranjang.
- **Akun & Profil Pengguna (`/account/dashboard`, `/profile`)** — Autentikasi lengkap dengan **Laravel Breeze** dan pengelolaan profil pengguna.

### Panel Admin (`/admin`)
- **Manajemen Brand & Kategori** — CRUD lengkap untuk merek dan kategori produk.
- **Manajemen Produk** — CRUD produk dengan pengolahan gambar (**Intervention Image**), *bulk delete*, dan **ekspor katalog produk ke Excel** (`Maatwebsite/Excel`).
- **Manajemen Kupon Diskon** — CRUD kupon promo yang terintegrasi langsung dengan alur keranjang belanja.
- **Proteksi Role Admin** — Middleware khusus `auth.admin` untuk membatasi akses panel administrasi.

---

## Teknologi yang Digunakan

| Kategori | Teknologi |
| --- | --- |
| **Backend** | PHP 8.3+, Laravel 13, Laravel Breeze |
| **Frontend** | Blade Templates, Tailwind CSS, Alpine.js, Vite 7 |
| **Media & Ekspor** | Intervention Image Laravel v4, Maatwebsite Excel |
| **Pengujian & Kualitas** | PHPUnit 12, Laravel Pint, Laravel Pail |

---

## Instalasi & Menjalankan Secara Lokal

### Prasyarat
- **PHP** >= 8.3 & **Composer**
- **Node.js** >= 18 & **npm**
- **SQLite** atau **MySQL / MariaDB**

### Langkah Instalasi

1. **Clone repository:**
   ```bash
   git clone https://github.com/DevisRoomi/e-commerce-laravel-13-matcha.git
   cd e-commerce-laravel-13-matcha
   ```

2. **Install dependensi & setup environment:**
   ```bash
   composer run setup
   ```
   *(Perintah ini menjalankan `composer install`, menyalin `.env.example` ke `.env`, `key:generate`, migrasi database, `npm install`, dan `npm run build`.)*

3. **Jalankan mode development:**
   ```bash
   composer run dev
   ```
   Atau jalankan terpisah:
   ```bash
   php artisan serve
   npm run dev
   ```

4. **Buka aplikasi di browser:**
   ```text
   http://127.0.0.1:8000
   ```

---

## Struktur Utama

```text
e-commerce-laravel-13-matcha/
├── app/
│   ├── Http/Controllers/   # Home, Shop, Cart, Wishlist, Coupon, Product, Admin, User, Profile
│   └── Models/             # Brand, Category, Product, Coupon, User
├── database/               # Migrations & Seeders
├── resources/views/        # Template Blade (Storefront, Auth, Dashboard & Admin)
├── routes/                 # web.php & auth.php
└── public/                 # Aset publik & build Vite
```

---

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](./LICENSE).

---

**Author:** Abu Devis Jalaluddin Rumi ([@DevisRoomi](https://github.com/DevisRoomi))
