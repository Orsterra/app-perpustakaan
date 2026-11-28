# Skenario Demo UAS - Aplikasi Perpustakaan Digital Kampus

Dokumen ini berisi urutan langkah demo aplikasi `app-perpustakaan` sesuai alur penggunaan utama dan pengujian API.

## Prasyarat Sebelum Demo
1. Pastikan layanan MySQL/database aktif dan konfigurasi `.env` sudah sesuai.
2. Jalankan migrasi dan seeding data awal jika diperlukan:
   ```bash
   php artisan migrate:fresh --seed
   ```
3. Jalankan **dua instance server** di dua terminal terpisah:
   - Terminal 1 (Server utama / browser):
     ```bash
     php artisan serve --port=8000
     ```
   - Terminal 2 (Server internal API untuk `Http::get()`):
     ```bash
     php artisan serve --port=8011
     ```

---

## Urutan Langkah Demo

### 1. Login ke Aplikasi
- Buka `http://127.0.0.1:8000/login`.
- Masuk menggunakan akun admin (`admin@pens.ac.id` / `password`) atau akun petugas (`petugas1@pens.ac.id` / `password`).
- Pastikan setelah login langsung diarahkan ke halaman Dashboard (`/`) dan nama pengguna tampil di navbar.

### 2. Tampilkan Dashboard
- Di halaman utama (`/`), tunjukkan tiga kartu statistik (**Total Buku**, **Total Anggota**, **Peminjaman Aktif**) yang datanya diambil dari endpoint `GET /api/stats` melalui server port `8011`.

### 3. Tambah Kategori *(Role Admin)*
- Buka menu **Kategori** (`/categories`), lalu buat kategori baru (misalnya nama kategori dan deskripsinya), kemudian simpan dan pastikan muncul pada daftar kategori.

### 4. Tambah Buku
- Buka menu **Buku** (`/books`), klik tombol tambah buku, isi data buku (judul, penulis, penerbit, tahun terbit, stok, kategori), lalu simpan dan verifikasi buku muncul pada tabel (serta cek pagination di bagian bawah).

### 5. Tambah Anggota
- Buka menu **Anggota** (`/members`), tambahkan data anggota baru (nama, NIM, email, nomor telepon, alamat, status), lalu simpan dan cek data muncul pada daftar anggota.

### 6. Buat Transaksi Peminjaman
- Buka menu **Peminjaman** (`/loans`), buat transaksi peminjaman baru dengan memilih anggota, petugas, tanggal pinjam, tanggal kembali, dan satu atau lebih buku, lalu simpan.

### 7. Lihat Daftar Peminjaman Aktif
- Pada halaman daftar peminjaman (`/loans`), tunjukkan transaksi yang baru dibuat berstatus aktif (`dipinjam`) beserta informasi anggota dan daftar buku yang dipinjam.

### 8. Proses Pengembalian Buku
- Klik aksi pengembalian pada transaksi peminjaman aktif (`PUT /loans/{id}/kembalikan`), lalu pastikan status transaksi berubah menjadi `dikembalikan` dan tanggal kembali tercatat.

### 9. Tampilkan Laporan Peminjaman
- Buka menu **Laporan** (`/loans/report`) atau klik tombol **Lihat Laporan Peminjaman** dari Dashboard.
- Tunjukkan tabel laporan peminjaman yang bersumber dari `GET /api/loans` beserta navigasi halaman (pagination) jika tersedia.

### 10. Demo Endpoint API di Postman
- Buka Postman dan arahkan ke `http://127.0.0.1:8011/api` (dengan header `Accept: application/json`).
- Peragakan beberapa endpoint utama, seperti:
  - `GET /api/books` (daftar buku + pagination/filter)
  - `POST /api/books` (tambah buku valid `201 Created` dan uji validasi gagal `422 Unprocessable Entity`)
  - `GET /api/members` dan `GET /api/loans`
  - `GET /api/stats` (ringkasan statistik)