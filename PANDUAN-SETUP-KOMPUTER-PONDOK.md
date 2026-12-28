# Panduan Setup Aplikasi di Komputer Pondok (XAMPP)

Panduan ini menjelaskan cara menjalankan aplikasi di komputer pondok menggunakan **XAMPP** (PHP dan MySQL/MariaDB), tanpa Docker. Server PHP aplikasi berjalan di port `3000`; perangkat lain di jaringan lokal mengakses port tersebut dan tidak perlu mengakses database.

## 1. Persiapan XAMPP

1. Pasang **XAMPP untuk Windows** dengan PHP **8.1 atau lebih baru** serta MySQL 8.0+ atau MariaDB 10.4+. Contoh lokasi instalasi adalah `C:\xampp`.
2. Buka **XAMPP Control Panel** dan klik **Start** pada baris **MySQL**. Apache tidak diperlukan untuk langkah-langkah ini karena aplikasi berjalan melalui server PHP pada port `3000`.
3. Pastikan ekstensi PHP berikut aktif di `C:\xampp\php\php.ini` (barisnya tidak diawali `;`):
   - `pdo_mysql`
   - `mbstring`
   - `zip`
   - `curl`
   - `intl` *(disarankan untuk konversi tanggal Hijriah saat impor Excel)*

Untuk impor Excel hingga 20 MB, atur juga `upload_max_filesize=25M`, `post_max_size=26M`, `max_execution_time=180`, `max_input_time=180`, dan `memory_limit=256M` di `php.ini` XAMPP.

## 2. Buat database di MySQL/MariaDB XAMPP

Pastikan MySQL di XAMPP Control Panel berstatus **Running**. Pilih salah satu cara berikut:

- **Cara A — phpMyAdmin:** buka <http://localhost/phpmyadmin>, masuk sebagai `root` (XAMPP biasanya memakai kata sandi kosong secara bawaan), pilih **Databases**, buat database `alibrohimiy`, dan pilih collation `utf8mb4_unicode_ci`.

- **Cara B — Command Prompt:** jalankan perintah ini (sesuaikan jalur jika XAMPP tidak dipasang di `C:\xampp`):

  ```bat
  C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS alibrohimiy CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
  ```

  Jika akun `root` memakai kata sandi, tambahkan `-p` setelah `root`; perintah akan memintanya.

## 3. Arahkan terminal ke folder `backend` dan atur `.env`

Mulai langkah ini sampai selesai, terminal harus berada di dalam folder `backend`. Contoh berikut memakai lokasi proyek `D:\akode\alibrohimiy\backend`; sesuaikan jika proyek berada di lokasi lain.

Di Command Prompt, gunakan `/d` agar dapat berpindah drive sekaligus:

```bat
cd /d D:\akode\alibrohimiy\backend
```

*(Di PowerShell, gunakan `Set-Location D:\akode\alibrohimiy\backend`.)*

Salin file contoh menjadi `.env`:

```bat
copy .env.example .env
```

*(Di PowerShell gunakan `Copy-Item .env.example .env`.)*

Buka `.env` di folder `backend` dan sesuaikan nilainya (XAMPP biasanya memakai user `root` tanpa kata sandi; jika Anda mengatur kata sandi, isi `DB_PASSWORD`):

```env
APP_ENV=development
HOST=0.0.0.0
PORT=3000
APP_ORIGIN=http://localhost:3000,http://IP-KOMPUTER-PONDOK:3000

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=alibrohimiy
DB_USER=root
DB_PASSWORD=
```

Ganti `IP-KOMPUTER-PONDOK` dengan IPv4 komputer pondok di jaringan lokal (cek di cmd, jalankan ipconfig). Jangan membagikan file `.env` atau memasukkannya ke Git.

## 4. Buat tabel database (Migrasi)

Di Command Prompt atau PowerShell yang berada di folder `backend`, jalankan (sesuaikan jalur `C:\xampp` jika perlu):

```bat
C:\xampp\php\php.exe bin/migrate.php
```

Jika berhasil, akan muncul keterangan `Applied migration 001_initial_schema.sql` dan `Applied migration 002_seed_standard_classes.sql`.

## 5. Buat akun super admin pertama

Pilih email dan kata sandi unik sepanjang **16–72 byte UTF-8**.

Di **Command Prompt**:

```bat
set BOOTSTRAP_ADMIN_EMAIL=admin@pondok.local
set BOOTSTRAP_ADMIN_PASSWORD=GANTI_DENGAN_KATA_SANDI_KUAT_MINIMAL_16_KARAKTER
set BOOTSTRAP_ADMIN_NAME=Admin Pondok
C:\xampp\php\php.exe bin/bootstrap-admin.php
set BOOTSTRAP_ADMIN_EMAIL=
set BOOTSTRAP_ADMIN_PASSWORD=
set BOOTSTRAP_ADMIN_NAME=
```

Jika memakai **PowerShell**:

```powershell
$env:BOOTSTRAP_ADMIN_EMAIL = "admin@pondok.local"
$env:BOOTSTRAP_ADMIN_PASSWORD = "GANTI_DENGAN_KATA_SANDI_KUAT_MINIMAL_16_KARAKTER"
$env:BOOTSTRAP_ADMIN_NAME = "Admin Pondok"
C:\xampp\php\php.exe bin/bootstrap-admin.php
Remove-Item Env:BOOTSTRAP_ADMIN_EMAIL
Remove-Item Env:BOOTSTRAP_ADMIN_PASSWORD
Remove-Item Env:BOOTSTRAP_ADMIN_NAME
```

Perintah bootstrap hanya membuat super admin jika belum ada. Tidak ada akun atau kata sandi bawaan. Simpan kata sandi admin di tempat yang aman.

## 6. Jalankan aplikasi

Di folder `backend`, jalankan server menggunakan PHP XAMPP (sesuaikan jalur instalasi bila perlu):

```bat
C:\xampp\php\php.exe -S 0.0.0.0:3000 router.php
```

Biarkan jendela terminal tersebut tetap terbuka selama aplikasi digunakan. Di komputer pondok, buka <http://localhost:3000> dan masuk menggunakan akun super admin yang dibuat tadi. Endpoint pemeriksaan server tersedia di <http://localhost:3000/health>.

> **Opsional (Apache XAMPP):** Jika ingin menggunakan Apache, atur Virtual Host agar `DocumentRoot` mengarah ke folder `backend/public` dan cantumkan domain/IP Virtual Host di `APP_ORIGIN`. Panduan utama tetap menggunakan server PHP pada port `3000`.

## 7. Jalankan aplikasi otomatis saat masuk Windows (opsional)

Proyek menyediakan `start-alibrohimiy.bat` untuk menjalankan server PHP melalui `C:\xampp\php\php.exe`. Periksa dan sesuaikan jalur XAMPP serta folder proyek di dalam file tersebut jika berbeda pada komputer pondok:

```bat
@echo off
cd /d D:\alibrohimiy\backend
C:\xampp\php\php.exe -S 0.0.0.0:3000 router.php
```

1. Pastikan MySQL XAMPP berjalan otomatis. Di XAMPP Control Panel, centang **Svc** pada baris MySQL untuk memasangnya sebagai Windows Service; atau buka Control Panel lalu klik **Start** pada baris MySQL.
2. Tekan `Win+R`, ketik `shell:startup`, lalu tekan Enter.
3. Buat shortcut menuju `start-alibrohimiy.bat` di folder Startup tersebut.
4. Pastikan MySQL berjalan sebelum server PHP menerima koneksi.

### Catatan menjalankan aplikasi otomatis

Jika port `3000` sudah dipakai, hentikan server lama dengan `Ctrl+C` sebelum menjalankan file `.bat`. Biarkan jendela server tetap aktif dan pastikan komputer tidak tidur agar aplikasi dapat diakses perangkat lain.





## 8. Akses dari komputer atau HP lain

1. Hubungkan perangkat ke Wi-Fi/LAN yang sama dengan komputer pondok.
2. Di komputer pondok, jalankan `ipconfig` di Command Prompt atau PowerShell.
3. Cari **IPv4 Address** pada adaptor jaringan yang aktif (Wi-Fi atau Ethernet).
4. Pastikan IP tersebut dicantumkan di `APP_ORIGIN` dalam [`backend/.env`](./backend/.env), misalnya:

   ```env
   APP_ORIGIN=http://localhost:3000,http://192.168.1.12:3000
   ```

5. Dari HP atau komputer lain, buka alamat yang sama dengan IP tersebut, misalnya <http://192.168.1.12:3000>.
6. Jika tidak terbuka, izinkan koneksi masuk **TCP port 3000** pada Windows Firewall untuk jaringan privat. Jangan membuka port MySQL `3306` ke jaringan.

Jika `backend/.env` diubah, hentikan server dengan `Ctrl+C`, lalu dari folder `backend` jalankan kembali `C:\xampp\php\php.exe -S 0.0.0.0:3000 router.php`. Jika alamat IP komputer berubah, perbarui `APP_ORIGIN` dan alamat yang dibuka di perangkat lain.

## Catatan penggunaan & backup

- Komputer pondok harus tetap menyala, **MySQL di XAMPP** harus berstatus **Running**, dan server PHP pada port `3000` harus tetap aktif.
- Perangkat lain hanya mengakses aplikasi melalui port `3000`; database tetap aman di komputer pondok.
- Lakukan backup database berkala melalui Command Prompt atau PowerShell (tambahkan `-p` jika akun MySQL memakai kata sandi):

  ```bat
  C:\xampp\mysql\bin\mysqldump.exe -u root alibrohimiy > backup-alibrohimiy.sql
  ```

  Salin juga folder `backend/storage/uploads`, karena foto santri, latar kartu, dan kop surat disimpan di sana.

- Untuk akses dari luar jaringan pondok atau penggunaan produksi terbuka, gunakan HTTPS, kata sandi database khusus (bukan `root` kosong), serta `COOKIE_SECURE=true` di `.env`.
