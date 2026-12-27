# alibrohimiy
untuk aplikasi manajemen pondok pesantren al-ibrohimiy, mulai dari sekretariat, pendidikan, keuangan, alumni, dan lain-lain

## Setup (XAMPP)

1. Instal XAMPP untuk Windows dengan PHP 8.1 atau lebih baru, lalu buka XAMPP Control Panel dan klik **Start** pada MySQL. Untuk panduan ini, Apache tidak perlu dijalankan.
2. Buat database `alibrohimiy` dengan collation `utf8mb4_unicode_ci` melalui <http://localhost/phpmyadmin> atau Command Prompt dengan perintah `C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS alibrohimiy CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"`. Sesuaikan jalur jika XAMPP dipasang di lokasi lain.
3. Dari folder `backend`, salin `.env.example` menjadi `.env` dengan `copy .env.example .env`.
4. Atur `APP_ORIGIN` di `.env` sesuai alamat IP komputer server (cek dengan `ipconfig` di Command Prompt). Sesuaikan `DB_PASSWORD` jika akun MySQL Anda memakai kata sandi.
5. Dari Command Prompt atau PowerShell di folder `backend`, jalankan migrasi dengan `C:\xampp\php\php.exe bin/migrate.php` (sesuaikan jalur jika perlu).
6. Buat akun super admin pertama (lihat [panduan setup komputer pondok](PANDUAN-SETUP-KOMPUTER-PONDOK.md)).

## Jalankan aplikasi

1. Pastikan MySQL XAMPP berjalan (start).
2. Dari folder `backend`, jalankan server PHP dengan `C:\xampp\php\php.exe -S 0.0.0.0:3000 router.php` atau dengan mengklik file `start-alibrohimiy.bat` (pastikan jalur XAMPP dan folder `alibrohimiy` sesuai di dalam file tersebut)
3. Buka <http://localhost:3000> di browser.
4. Untuk perangkat lain pada jaringan yang sama, buka `http://IP-KOMPUTER-SERVER:3000` (contoh: <http://192.168.1.1:3000>). Jika IP berubah, perbarui `APP_ORIGIN` di `backend/.env` dan gunakan alamat IP baru.

## Autostart XAMPP & PHP (opsional)

Proyek menyediakan `start-alibrohimiy.bat` untuk menjalankan server PHP. Periksa dan sesuaikan jalur XAMPP dan proyek di dalam file tersebut bila perlu. Buat shortcut file `.bat` itu di folder Startup Windows (tekan `Win+R`, lalu ketik `shell:startup`). Pastikan layanan MySQL XAMPP berjalan otomatis atau dimulai sebelum server PHP.






Untuk penjelasan lengkap, termasuk ekstensi PHP, pengaturan impor Excel, akses jaringan, dan backup, baca [PANDUAN-SETUP-KOMPUTER-PONDOK.md](PANDUAN-SETUP-KOMPUTER-PONDOK.md).

## Versi

Nomor versi ada di [VERSION](VERSION). Lihat [CHANGELOG.md](CHANGELOG.md) untuk rincian perubahan.
