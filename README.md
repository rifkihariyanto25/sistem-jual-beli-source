# E-commerce Produk Digital

Aplikasi web untuk menjual produk digital, dilengkapi panel admin untuk mengelola katalog dan isi halaman. Proyek ini dibangun dengan Laravel dan Filament.

## Fitur

- Beranda dengan produk populer, produk terbaru, testimoni, dan tanya jawab
- Halaman detail produk beserta voucher yang sedang berlaku
- Halaman pembayaran
- Panel admin untuk produk, kategori, pesanan, metode pembayaran, dan pengaturan situs

## Teknologi

- Laravel 12
- PHP 8.2
- Filament 5
- Tailwind CSS 4 dan Vite

## Cara Menjalankan

Prasyarat: PHP 8.2 atau lebih baru, Composer, dan Node.js.

```bash
git clone https://github.com/rifkihariyanto25/Digital-Product-Ecommerce.git
cd Digital-Product-Ecommerce
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
npm run build
php artisan serve
```

Sesuaikan koneksi basis data pada berkas `.env` sebelum menjalankan migrasi.

Panel admin tersedia di `http://localhost:8000/admin`. Akun awal dibuat oleh `database/seeders/DatabaseSeeder.php` dan sebaiknya diganti sebelum aplikasi dipublikasikan.
