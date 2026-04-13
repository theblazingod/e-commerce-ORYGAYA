# Dokumentasi Proyek E-commerce Laravel/PHP

## Gambaran Umum Proyek
Proyek ini adalah platform e-commerce yang dibangun menggunakan kerangka kerja Laravel dan menggunakan Blade untuk templating serta Tailwind CSS untuk styling. Tujuan dari proyek ini adalah untuk memfasilitasi pengguna dalam melakukan transaksi online dengan antarmuka yang ramah pengguna dan efisien.

## Instruksi Instalasi
1. **Clone repository**:
   ```bash
   git clone https://github.com/hyerocienpd/e-commerce-ORYGAYA.git
   cd e-commerce-ORYGAYA
   ```
2. **Instalasi ketergantungan**:
   ```bash
   composer install
   npm install
   ```
3. **Membuat salinan file .env**:
   ```bash
   cp .env.example .env
   ```
4. **Generate kunci aplikasi**:
   ```bash
   php artisan key:generate
   ```
5. **Migrasi basis data**:
   ```bash
   php artisan migrate
   ```
6. **Menjalankan server**:
   ```bash
   php artisan serve
   ```

## Fitur
- Sistem manajemen produk
- Keranjang belanja
- Proses checkout yang aman
- Sistem manajemen pengguna
- Dukungan multi-bahasa
- Desain responsif menggunakan Tailwind CSS

## Teknologi Stack
- **Backend**: Laravel
- **Frontend**: Blade, Tailwind CSS
- **Database**: MySQL
- **Versi PHP**: 8.0+

## Panduan Kontribusi
1. Fork repositori ini
2. Buat cabang (branch) baru: `git checkout -b feature/nama-fitur`
3. Lakukan perubahan dan komit: `git commit -m 'Menambahkan fitur baru'`
4. Dorong ke cabang (branch) Anda: `git push origin feature/nama-fitur`
```
