# Panduan Instalasi dan Setup Laravel

Proyek ini dibangun menggunakan Laravel. Berikut adalah langkah-langkah untuk menginstal dan mengatur proyek ini.

## Prasyarat
Sebelum memulai, pastikan Anda telah menginstal hal berikut:
- PHP (versi 8.0 atau lebih baru)
- Composer
- Database (MySQL, PostgreSQL, dll.)

## Langkah 1: Kloning Repositori
Klon repositori dengan perintah berikut:
```bash
git clone https://github.com/hyerocienpd/e-commerce-ORYGAYA.git
```

## Langkah 2: Pemasangan Dependensi
Setelah kloning, navigasikan ke folder proyek dan jalankan perintah berikut untuk menginstal dependensi:
```bash
cd e-commerce-ORYGAYA
composer install
```

## Langkah 3: Konfigurasi File Lingkungan
Salin file `.env.example` ke `.env` dengan perintah:
```bash
cp .env.example .env
```
Kemudian buka file `.env` dan sesuaikan konfigurasi database dan pengaturan lainnya sesuai kebutuhan Anda.

## Langkah 4: Generate Kunci Aplikasi
Jalankan perintah berikut untuk menghasilkan kunci aplikasi:
```bash
php artisan key:generate
```

## Langkah 5: Migrasi Database
Lakukan migrasi database dengan menjalankan:
```bash
php artisan migrate
```

## Langkah 6: Menjalankan Server
Setelah langkah-langkah di atas selesai, Anda dapat menjalankan server pengembangan dengan perintah:
```bash
php artisan serve
```

Sekarang, Anda dapat mengakses aplikasi di `http://localhost:8000`. 

## Kesimpulan
Dengan mengikuti langkah-langkah di atas, Anda telah berhasil menginstal dan mengatur proyek Laravel ini. Untuk informasi lebih lanjut, silakan lihat dokumentasi resmi Laravel.