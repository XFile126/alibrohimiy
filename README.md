# alibrohimiy
untuk aplikasi manajemen pondok pesantren al-ibrohimiy, mulai dari sekretariat, pendidikan, keuangan, alumni, dan lain-lain

## Setup (XAMPP)

1. Instal XAMPP untuk Windows dengan PHP 8.1 atau lebih baru, lalu buka XAMPP Control Panel dan klik **Start** pada MySQL. Untuk panduan ini, Apache tidak perlu dijalankan.
2. Buat database `alibrohimiy` dengan collation `utf8mb4_unicode_ci` melalui <http://localhost/phpmyadmin> atau Command Prompt dengan perintah `C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS alibrohimiy CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"`. Sesuaikan jalur jika XAMPP dipasang di lokasi lain.
3. Di folder `backend`, salin `.env.example` menjadi `.env`. Kemudian atur `APP_ORIGIN` di `.env` sesuai alamat IP komputer server (cek dengan `ipconfig` di Command Prompt). Sesuaikan `DB_PASSWORD` jika akun MySQL Anda memakai kata sandi.
4. Dari Command Prompt atau PowerShell di folder `backend`, jalankan migrasi dengan `C:\xampp\php\php.exe bin/migrate.php` (sesuaikan jalur jika perlu).
5. Buat akun super admin pertama (lihat [panduan setup komputer pondok](PANDUAN-SETUP-KOMPUTER-PONDOK.md)).

## Jalankan aplikasi

1. Pastikan MySQL XAMPP berjalan (start).
2. Jalankan `start-alibrohimiy.bat` dari folder proyek. File ini mengatur folder dan lokasi `router.php` menggunakan lokasi file itu sendiri, jadi proyek tetap bisa berjalan meskipun dipindahkan. Jika ingin menjalankan server manual, dari folder proyek gunakan `C:\xampp\php\php.exe -S 0.0.0.0:3000 -t . backend\router.php`.
3. Buka <http://localhost:3000> di browser.
4. Untuk perangkat lain pada jaringan yang sama, buka `http://IP-KOMPUTER-SERVER:3000` (contoh: <http://192.168.1.1:3000>). Jika IP berubah, perbarui `APP_ORIGIN` di `backend/.env` dan gunakan alamat IP baru.

## Autostart XAMPP & PHP (opsional)

Proyek menyediakan `start-alibrohimiy.bat` untuk menjalankan server PHP. Periksa dan sesuaikan jalur XAMPP dan proyek di dalam file tersebut bila perlu. Buat shortcut file `.bat` itu di folder Startup Windows (tekan `Win+R`, lalu ketik `shell:startup`). Pastikan layanan MySQL XAMPP berjalan otomatis atau dimulai sebelum server PHP.

## Eksport Excel (Backup)

Lakukan eksport data santri dan alumni secara berkala, kemudian upload ke Google drive secara manual agar data lebih aman


Untuk penjelasan lengkap, termasuk ekstensi PHP, akses jaringan, dan backup, baca [PANDUAN-SETUP-KOMPUTER-PONDOK.md](PANDUAN-SETUP-KOMPUTER-PONDOK.md).

## Versi

Nomor versi ada di [VERSION](VERSION). Lihat [CHANGELOG.md](CHANGELOG.md) untuk rincian perubahan.
