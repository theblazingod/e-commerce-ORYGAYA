# ORYGAYA E-Commerce

Project ini adalah aplikasi e-commerce berbasis Laravel yang dirancang untuk membantu proses penjualan produk secara online, mulai dari katalog produk, keranjang belanja, hingga manajemen pesanan dan data pelanggan. Aplikasi ini dikembangkan dengan pendekatan modern agar mudah dikelola baik dari sisi pengguna akhir maupun administrator.

## Gambaran Umum

ORYGAYA adalah platform toko online yang menggabungkan backend Laravel dengan frontend modern yang responsif. Proyek ini memanfaatkan Laravel 11 untuk logika aplikasi, Filament untuk panel admin, serta Vue.js dan Vite untuk antarmuka pengguna yang lebih interaktif. Selain itu, desain UI didukung oleh Tailwind CSS, Bootstrap, Flowbite, dan Preline agar tampilan website lebih menarik dan konsisten di berbagai perangkat.

## Fitur Utama

- Manajemen produk dan katalog
- Keranjang belanja dan proses checkout
- Sistem autentikasi pengguna
- Manajemen peran dan izin (role-based access)
- Panel admin untuk pengelolaan data aplikasi
- Tampilan responsif untuk desktop dan mobile
- Support untuk data awal/seeder untuk pengujian aplikasi
- Struktur aplikasi yang siap dikembangkan lebih lanjut

## Teknologi yang Digunakan

### Backend
- PHP 8.3
- Laravel 11
- Livewire
- Sanctum
- Spatie Permission
- Laravel Octane

### Frontend
- Blade Templates
- Inertia.js
- Vue.js 3
- Vite
- Tailwind CSS
- Bootstrap 5
- Flowbite
- Alpine.js

### Admin Panel
- Filament
- Filament Shield

### Database
- MySQL

## Struktur Proyek

```bash
app/                 # Logika aplikasi, model, controller, dan fitur utama
config/              # Konfigurasi aplikasi
database/            # Migration, factory, dan seeder
public/              # File publik yang dapat diakses langsung
resources/           # View, frontend assets, dan template
routes/              # Routing aplikasi
storage/             # File lokal aplikasi
tests/               # Unit test dan feature test
.env.example         # Contoh konfigurasi environment
composer.json        # Dependency PHP
package.json         # Dependency frontend
vite.config.js      # Konfigurasi Vite
```

## Persiapan Instalasi

1. Clone repository:

```bash
git clone https://github.com/hyerocienpd/e-commerce-ORYGAYA.git
cd e-commerce-ORYGAYA
```

2. Install dependency PHP:

```bash
composer install
```

3. Install dependency frontend:

```bash
npm install
```

4. Salin file environment:

```bash
cp .env.example .env
```

5. Generate key aplikasi:

```bash
php artisan key:generate
```

6. Konfigurasi database di file `.env` sesuai environment lokal Anda.

7. Jalankan migrasi database:

```bash
php artisan migrate
```

8. Jika diperlukan, jalankan seeder:

```bash
php artisan db:seed
```

## Menjalankan Aplikasi

Untuk mode development:

```bash
npm run dev
php artisan serve
```

Untuk build produksi:

```bash
npm run build
```

## Keterangan Tambahan

Proyek ini dibuat sebagai solusi e-commerce yang dapat dikembangkan lebih lanjut sesuai kebutuhan bisnis, seperti penambahan fitur pembayaran, katalog produk, sistem promo, pengelolaan stok, serta dashboard analitik. Dengan penggunaan stack Laravel modern dan teknologi frontend yang terintegrasi, proyek ini cocok sebagai basis untuk toko online yang siap dikembangkan secara scalable.

## Kontribusi

1. Fork repositori ini
2. Buat branch baru
3. Lakukan perubahan
4. Commit dan push ke branch Anda
5. Buat pull request

## Lisensi

Proyek ini menggunakan lisensi MIT.
