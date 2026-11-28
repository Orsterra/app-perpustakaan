# App Perpustakaan

Aplikasi manajemen perpustakaan digital berbasis **Laravel 12** yang dilengkapi fitur autentikasi, pengelolaan kategori, buku, anggota, transaksi peminjaman & pengembalian, endpoint REST API, dashboard statistik, serta laporan peminjaman berbasis konsumsi API internal.

## Persyaratan Sistem
- PHP 8.2+ & Composer
- Database MySQL / MariaDB (misalnya via XAMPP/Laragon)
- Git
- Postman (opsional, untuk pengujian endpoint API secara langsung)

## Instalasi & Setup Project

1. **Clone repository dan pindah ke branch `dev`**
   ```bash
   git clone <url-repository-kamu> app-perpustakaan
   cd app-perpustakaan
   git checkout dev
   ```

2. **Install dependensi PHP**
   ```bash
   composer install
   ```

3. **Salin file `.env` dan generate application key**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   *(Jika memakai PowerShell di Windows, gunakan `copy .env.example .env`)*

4. **Konfigurasi database dan `INTERNAL_API_URL` di `.env`**
   Pastikan pengaturan database (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) sudah sesuai, lalu pastikan variabel berikut ada di `.env`:
   ```env
   APP_FAKER_LOCALE=id_ID
   INTERNAL_API_URL=[http://127.0.0.1:8011](http://127.0.0.1:8011)
   ```

5. **Jalankan migrasi dan seeder**
   ```bash
   php artisan migrate:fresh --seed
   ```
   Akun bawaan hasil seeding:
   - **Admin:** `admin@pens.ac.id` / password: `password`
   - **Petugas:** `petugas1@pens.ac.id` / password: `password`

## Menjalankan Aplikasi (Wajib Dua Server)

Karena `php artisan serve` memproses satu request per waktu, halaman **Dashboard** (`GET /api/stats`) dan **Laporan Peminjaman** (`GET /api/loans`) membutuhkan **dua terminal** yang berjalan bersamaan:

- **Terminal 1 (Server utama untuk akses browser):**
  ```bash
  php artisan serve --port=8000
  ```

- **Terminal 2 (Server internal API untuk panggilan `Http::get()`):**
  ```bash
  php artisan serve --port=8011
  ```

Setelah keduanya berjalan, buka `http://127.0.0.1:8000` di browser.

## Dokumentasi Tambahan
- Daftar endpoint API: lihat `API.md`
- Urutan skenario demo UAS: lihat `DEMO.md`