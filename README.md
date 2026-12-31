# KerinFinance – Aplikasi Pengelolaan Keuangan Mahasiswa

Aplikasi Laravel 13 + Blade + MySQL, dengan antarmuka pink pastel. Tidak menggunakan Node.js/npm dan tidak mengisi transaksi palsu.

## Kebutuhan
- PHP 8.3–8.5 (proyek ini disiapkan untuk PHP 8.5.12)
- Composer 2.x
- MySQL/MariaDB dari XAMPP
- Ekstensi PHP: openssl, pdo_mysql, mbstring, fileinfo, curl, dom, xml, tokenizer, ctype, filter, hash, session, zip

## Instalasi di Windows + XAMPP
1. Ekstrak folder `KerinFinance` ke `C:\xampp\htdocs\KerinFinance` (jangan menimpa folder proyek lain).
2. Buka `C:\xampp\php\php.ini` dengan Notepad sebagai Administrator.
3. Pastikan `extension_dir="ext"`, lalu cari dan aktifkan baris berikut (hapus titik koma `;` di depannya jika ada):
   - `extension=zip`
   - `extension=pdo_mysql`
   - `extension=mbstring`
   - `extension=fileinfo`
   - `extension=curl`
   - `extension=openssl`
   - `extension=gd` (opsional)
4. Simpan php.ini. Tutup terminal lama, buka CMD baru, jalankan `php -m` dan pastikan `zip` serta `pdo_mysql` muncul. Jika Composer tetap memakai PHP lain, pastikan PATH mengarah ke `C:\xampp\php`.
5. Jalankan XAMPP Control Panel dan klik Start pada MySQL.
6. Buka `http://localhost/phpmyadmin`, buat database bernama `kerinfinance` dengan collation `utf8mb4_unicode_ci`.
7. Di terminal VS Code, masuk ke folder proyek lalu jalankan:

   ```powershell
   cd C:\xampp\htdocs\KerinFinance
   Copy-Item .env.example .env
   composer install
   php artisan key:generate
   php artisan migrate
   php artisan serve
   ```
8. Buka `http://127.0.0.1:8000`, lalu pilih Daftar untuk membuat akun.

## Jika `Copy-Item` tidak berjalan
Gunakan CMD: `copy .env.example .env`.

## Fitur
- Registrasi, login, logout, hash password, validasi form.
- Dashboard ringkasan bulanan dan grafik enam bulan.
- CRUD transaksi pemasukan/pengeluaran, filter tanggal/jenis/kategori.
- Kategori pribadi.
- Anggaran bulanan dan peringatan pemakaian 80%/100%.
- Laporan bulanan dan grafik.
- Ubah profil dan password.
- Semua query transaksi, kategori, dan anggaran dibatasi berdasarkan user yang login.

## Catatan keamanan dan penggunaan
- Tidak ada data transaksi dummy. Akun dan data dibuat oleh pengguna sendiri.
- Untuk pengujian, buat dua akun berbeda dan pastikan data masing-masing tidak terlihat silang.
- Jangan mengunggah file `.env` atau folder `vendor` ke repositori publik.
- Grafik memakai Chart.js CDN dan font Google Fonts, sehingga tampil paling lengkap saat internet tersedia.
- Aplikasi dijalankan melalui `php artisan serve`; tidak perlu memindahkan folder `public` ke root XAMPP.

## Pengujian manual
1. Daftar akun A, login, tambahkan kategori pemasukan/pengeluaran.
2. Tambahkan pemasukan dan pengeluaran; cek dashboard dan riwayat.
3. Edit lalu hapus salah satu transaksi.
4. Atur anggaran bulan ini; tambah pengeluaran hingga 80% dan 100% untuk memeriksa peringatan.
5. Buka laporan, ganti bulan, dan cek rekap.
6. Ubah nama/email dan password di Profil.
7. Daftar akun B dan pastikan akun B tidak melihat data akun A.
8. Coba URL edit transaksi milik akun A saat login sebagai akun B; aplikasi harus menampilkan 404.

## Troubleshooting
- `could not find driver`: aktifkan `extension=pdo_mysql` di `C:\xampp\php\php.ini`.
- Composer gagal mengekstrak ZIP: aktifkan `extension=zip`, tutup dan buka terminal, cek `php --ini` dan `php -m`.
- `No application encryption key`: jalankan `php artisan key:generate`.
- Tabel belum ada: pastikan MySQL aktif, database benar, lalu `php artisan migrate`.
- Setelah mengubah `.env`: jalankan `php artisan config:clear`.
