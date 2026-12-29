# Changelog

Catatan teknis perubahan. Format mengikuti [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/) dan penomoran [Semantic Versioning](https://semver.org/lang/id/).
Selama versi masih `0.x`, aplikasi belum dirilis dan perubahan yang tidak kompatibel masih bisa terjadi.

## [1.2.3]

### Ditambahkan
- Kolom **Kamar** dan **Status** (`Santri`/`Alumni`) di tabel tab **Kartu santri** (di sebelah kiri kolom **Foto**).
- Elemen kartu baru **Kelas** (label default `Kelas:`) dan **Kamar** (label default `Kamar:`), tersembunyi secara default pada template yang sudah tersimpan.
- Opsi label pada elemen kartu **Nama** dan **No. Induk** dengan nilai default kosong.
- Tombol mode layar penuh di kiri atas topbar.
- Opsi urutan **Kamar** dan **Kelas** serta tombol ubah arah urutan (`↓`/`↑`) di tab **Kartu & surat**.

### Diubah
- Filter di tab **Kartu & surat** disamakan dengan tab **Data santri**: kotak pencarian di atas, diikuti satu baris filter **Status**, **Kelamin**, dan **Urutkan**.
- Tombol **Pilih semua yang tampil** dan **Kosongkan pilihan** digabung menjadi satu checkbox **Pilih semua** di paling kiri.
- Pilihan ukuran kertas (**A4** / **Folio**) dipindahkan ke sebelah kiri tombol **Cetak kartu** dengan tinggi yang disamakan.
- Formulir **Alamat sekarang (opsional)** dihapus saat mengubah status santri menjadi alumni; perubahan alamat cukup dilakukan pada alamat asli di atas.

### Diperbaiki
- QR code nomor induk pada endpoint `/api/finance/students/{id}/qr` sekarang tetap tampil untuk data alumni (tidak lagi dibatasi hanya `status = 'santri'`).
- Tombol mode layar penuh sekarang tampil di layar desktop maupun mobile.

## [1.1.0]

### Ditambahkan
- Isian alamat (dusun, desa, kecamatan, kabupaten) di kartu santri, dengan label dan lebar teks yang bisa diatur. Pada template yang sudah tersimpan, isian ini tersembunyi sampai dicentang.
- Isian tetala, nama ayah, dan nama ibu di kartu santri, dengan label yang bisa diubah. Pada template yang sudah tersimpan, ketiganya tersembunyi sampai dicentang.
- Tombol untuk menambah dan menghapus baris tanda tangan di template surat.
- Pesan "Template tersimpan" setelah menyimpan template kartu atau surat.

### Diperbaiki
- Menyimpan template surat tidak lagi memunculkan baris tanda tangan baru.

## [1.0.0]

### Ditambahkan
- Pembatalan per isian di log audit, dengan pilihan nilai bila isian sudah diubah lagi.
- Pembatalan satu impor Excel sekaligus.
- Arsip santri dan alumni yang bisa dipulihkan.
- Peringatan data ganda di formulir dan impor Excel.
- Alamat sekarang untuk alumni dan tanda tanggal boyong perkiraan.
- Daftar koorda dengan pembagian per kabupaten, kecamatan, atau desa, serta ekspor.
- Foto santri (opsional).
- Template kartu santri dan template surat, dengan cetak dari browser.
- Nomor versi aplikasi (`VERSION`, `GET /health`, bagian bawah halaman).

### Diubah
- Menghapus santri sekarang mengarsipkan, tidak lagi menghapus permanen.
- Pembayaran yang dibatalkan ditandai, tidak dihapus, dan tidak ikut dijumlahkan.
- Kolom Excel bertambah: tanggal boyong perkiraan dan alamat sekarang.
- Log audit menampilkan nilai sebelum dan sesudah, serta bisa dicari.

### Database
- Migrasi `003`, `004`, dan `005`. Jalankan `php bin/migrate.php` dari folder `backend`.
- Folder `backend/storage/uploads` harus ikut dibackup.

### Dasar proyek
- Data santri dan alumni, pendidikan (ujian, nilai, komentar), keuangan (tarif, tagihan, tabungan, koperasi), akun admin per peran, serta impor dan ekspor Excel.
