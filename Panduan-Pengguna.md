# 📖 Dokumentasi Lengkap SISARPRAS

Selamat datang di dokumentasi resmi **SISARPRAS (Sistem Informasi Sarana & Prasarana Sekolah)**. 

Dokumen ini dirancang untuk membantu Anda mulai dari nol (instalasi) hingga mahir menggunakan seluruh fitur yang tersedia.

---

## 📑 Daftar Isi

- [📖 Dokumentasi Lengkap SISARPRAS](#-dokumentasi-lengkap-sisarpras)
  - [📑 Daftar Isi](#-daftar-isi)
  - [1. Persyaratan Sistem](#1-persyaratan-sistem)
  - [2. Panduan Instalasi](#2-panduan-instalasi)
    - [Langkah 1: Clone Repositori](#langkah-1-clone-repositori)
    - [Langkah 2: Instal Dependensi](#langkah-2-instal-dependensi)
    - [Langkah 3: Konfigurasi Environment](#langkah-3-konfigurasi-environment)
    - [Langkah 4: Migrasi \& Seeder](#langkah-4-migrasi--seeder)
    - [Langkah 5: Storage Link](#langkah-5-storage-link)
    - [Langkah 6: Build Assets \& Jalankan](#langkah-6-build-assets--jalankan)
  - [3. Konfigurasi Awal (Settings)](#3-konfigurasi-awal-settings)
  - [4. Manajemen Role \& Pengguna](#4-manajemen-role--pengguna)
  - [5. Panduan Penggunaan Fitur (Berdasarkan Role)](#5-panduan-penggunaan-fitur-berdasarkan-role)
  - [6. Panduan Teknis (Developer)](#6-panduan-teknis-developer)
  - [7. Troubleshooting (Masalah Umum)](#7-troubleshooting-masalah-umum)

---

## 1. Persyaratan Sistem

Sebelum menginstal, pastikan server/komputer Anda memenuhi persyaratan berikut:

- **PHP** >= 8.2 (Ekstensi: BCMath, Ctype, cURL, DOM, Fileinfo, JSON, Mbstring, OpenSSL, PCRE, PDO, PDO_PGSQL, Tokenizer, XML)
- **Composer** >= 2.0
- **Node.js** >= 18.x & **NPM** >= 9.x
- **PostgreSQL** >= 14 (Direkomendasikan versi 18)
- **Web Server** (Apache/Nginx) atau `php artisan serve` untuk lokal.

---

## 2. Panduan Instalasi

Ikuti langkah-langkah berikut untuk menjalankan SISARPRAS di lingkungan lokal.

### Langkah 1: Clone Repositori
```bash
git clone https://github.com/TantoHerd/sisarpras.git
cd sisarpras
```

### Langkah 2: Instal Dependensi
```bash
# Dependensi PHP
composer install

# Dependensi Frontend
npm install
```

### Langkah 3: Konfigurasi Environment
```bash
cp .env.example .env
php artisan key:generate
```

Buka file .env dan sesuaikan bagian database:
```bash
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=sisarpras_db
DB_USERNAME=postgres
DB_PASSWORD=password_anda
```
(Pastikan database sisarpras_db sudah dibuat di PostgreSQL).

### Langkah 4: Migrasi & Seeder
```bash
php artisan migrate --seed
```
Perintah ini akan membuat tabel, mengisi data awal (Kategori, Satuan, Role, Admin default, dll).

### Langkah 5: Storage Link
```bash
php artisan storage:link
```
Wajib dijalankan agar foto barang dapat ditampilkan.

### Langkah 6: Build Assets & Jalankan
```bash
# Build frontend (Tailwind CSS & Alpine.js)
npm run build

# Jalankan server lokal
php artisan serve
```
Buka http://127.0.0.1:8000 di browser Anda.

---

## 3. Konfigurasi Awal (Settings)

Sebelum menggunakan sistem, Admin wajib melakukan konfigurasi awal. Login sebagai Admin, lalu buka menu Pengaturan.

Tab Informasi Sekolah
1. Isi Nama Sekolah, Alamat, Telepon, Email, dan NPSN.
2. Unggah Logo Sekolah (format PNG/JPG, maks 2MB). Logo ini akan muncul di aplikasi, label, PDF, dan Excel.

Tab Kepala Sekolah
1. Isi Nama Kepala Sekolah dan NIP.
2. Data ini akan otomatis muncul di bagian tanda tangan laporan PDF dan Excel.

Tab Preferensi
1. Timezone: Pastikan memilih Asia/Jakarta.
2. Pengingat Garansi: Atur berapa hari sebelum garansi habis sistem harus memberi notifikasi (default: 30 hari).

Tab Peminjaman
1. Durasi Pinjam: Batas maksimal hari peminjaman (default: 7 hari).
2. Denda: Jika ingin mengaktifkan denda keterlambatan, centang "Aktifkan Denda" dan tentukan nominalnya.

Tab Portal Siswa
1. Toggle Portal: Aktifkan agar siswa/guru bisa mengakses halaman /portal.
2. Maksimal Pinjaman: Batas jumlah barang yang bisa dipinjam siswa.

---

## 4. Manajemen Role & Pengguna

Sistem memiliki 4 role utama. Admin dapat menambahkan user melalui menu Manajemen User.

1. Admin: Akses penuh ke seluruh sistem, termasuk pengaturan dan master data.
2. Petugas Sarpras: Mengelola inventaris, penerimaan, peminjaman, BHP, opname, dan laporan. Tidak bisa akses pengaturan dan master data.
3. Kepala Sekolah: Hanya bisa melihat dashboard dan mencetak laporan.
4. Guru / Staf: Bisa mengajukan peminjaman dan permintaan BHP.

---

## 5. Panduan Penggunaan Fitur (Berdasarkan Role)

**5.1 Admin (Full Akses)**
    A. Master Data (Kategori, Lokasi, Supplier, Sumber Dana, Satuan)
        1. Buka menu Master Data di sidebar.
        2. Anda bisa menambah, mengedit, atau menghapus data.
        3. Catatan Penting: Data master (seperti Kategori dan Satuan) tidak bisa dihapus jika sudah dipakai oleh barang.
   
    B. Import Data (Excel)
        1. Buka menu Manajemen User atau Data Barang.
        2. Klik tombol Import Excel.
        3. Unduh Template yang disediakan.
        4. Buka Sheet "Petunjuk" di file Excel untuk melihat daftar referensi (Kategori, Lokasi, Satuan) yang valid.
        5. Isi data di Sheet "Data Import", lalu unggah kembali.
        6. Tips: Jika ada baris yang gagal, sistem akan menampilkan alasannya di kotak kuning.

    C. Pengaturan Sistem
        1. Buka menu Pengaturan. Di sini Anda bisa mengubah logo, tanda tangan kepsek, dan pengaturan denda.

**5.2 Petugas Sarpras (Operasional)**
    A. Master Data (Kategori, Lokasi, Supplier, Sumber Dana, Satuan)
    Digunakan saat sekolah membeli/menerima barang baru dari supplier.
        1. Buka menu Penerimaan Barang → klik Penerimaan Baru.
        2. Isi Tanggal, Supplier, dan No. Invoice (opsional).
        3. Di bagian "Barang yang Diterima", klik Tambah Baris.
        4. Pilih salah satu:
            - Pilih Barang Existing: Jika barang sudah terdaftar, tinggal pilih dan isi jumlah.
            - Buat Barang Baru: Jika belum ada, isi Nama, Kategori, Satuan, dan Jumlah. Sistem akan otomatis membuatkan kode barang.
        5. Klik Simpan. Stok akan bertambah dan tercatat di log pergerakan stok.
        6. (Opsional) Di halaman Detail Penerimaan, jika ada barang baru, klik tombol "Lengkapi Detail" untuk mengunggah foto dan mengisi spesifikasi.

    B. Stok Opname (Audit Fisik)
    Digunakan untuk mencocokkan stok sistem dengan stok fisik di gudang.
        7. Buka menu Stok Opname → Buka Sesi Baru.
        8. Pilih Lokasi/Gudang yang ingin dihitung.
        9. Sistem akan menampilkan daftar barang beserta stok sistem.
        10. Masukkan Stok Fisik (jumlah asli di lapangan).
        11. Sistem akan menghitung selisihnya secara otomatis. Klik Selesaikan & Koreksi Stok untuk menyimpan.
        12. Stok sistem akan disesuaikan dan tercatat sebagai "Penyesuaian" di pergerakan stok.

    C. Pergerakan Stok (Mutasi)
        13. Buka menu Pergerakan Stok.
        14. Di sini Anda bisa melihat log semua barang masuk (dari penerimaan/opname) dan barang keluar (dari permintaan BHP).
        15. Gunakan filter tanggal di bagian bawah untuk melihat mutasi dalam periode tertentu.

    D. Permintaan BHP
        16. Buka menu Permintaan BHP.
        17. Jika ada permintaan dari portal, statusnya akan masuk ke sini.
        18. Klik detail, lalu klik Setujui (stok otomatis berkurang) atau Tolak (dengan alasan).

    E. Cetak Label Massal
        19. Buka menu Data Barang.
        20. Centang beberapa barang yang ingin dicetak.
        21. Klik tombol Cetak Label Massal yang muncul di atas tabel.
        22. Halaman print otomatis terbuka (ukuran A4, 18 label per halaman) lengkap dengan QR Code dan logo sekolah.

**5.3 Kepala Sekolah (Monitoring)**

Kepala sekolah hanya memiliki akses ke Dashboard dan Laporan.

1. Buka menu Laporan di sidebar.
2. Pilih laporan yang ingin dilihat:
    - Laporan Inventaris: Untuk melihat total aset, kondisi, dan nilai aset sekolah.
    - Laporan Peminjaman: Untuk melihat siapa yang sedang meminjam barang.
    - Laporan Perawatan: Untuk melihat biaya yang dikeluarkan untuk perbaikan.
3. Klik Cetak PDF untuk mendapatkan laporan resmi dengan kop surat dan tanda tangan Anda (diambil dari pengaturan).
4. Klik Export Excel jika ingin mengolah data lebih lanjut.

**5.4 Guru / Staf (Peminjam)**

    A. Peminjaman Barang
        1. Buka menu Ajukan Pinjam.
        2. Pilih barang yang ingin dipinjam, tentukan jumlah, dan isi keperluan.
        3. Klik Ajukan Peminjaman. Tunggu petugas menyetujui.
        4. Cek status di menu Riwayat Pinjam.
    B. Permintaan BHP (Alat Tulis/Bahan)
        5. Buka menu Permintaan BHP.
        6. Pilih barang (bisa lebih dari satu), isi jumlah, dan keperluan.
        7. Ajukan. Karena BHP tidak perlu approval, stok akan langsung berkurang dan Anda bisa mengambilnya di ruang sarpras.

**5.5 Portal Publik (Siswa & Guru)**

Portal ini dirancang untuk menghemat waktu. Siswa/Guru tidak perlu login, cukup akses melalui komputer yang disediakan di ruang Sarpras.

1. Buka alamat http://ip-sekolah/portal.
2. Pilih Permintaan BHP (tanpa approval) atau Peminjaman Barang (perlu approval).
3. Autofill Identitas: Ketik nama Anda di kolom pencarian. Sistem akan otomatis mengisi NIS/NIP dan No HP Anda.
4. Pilih barang dan isi jumlah (bisa lebih dari satu barang).
5. Klik Kirim. Simpan nomor referensi untuk mengecek status.

---

## 6. Panduan Teknis (Developer)

Struktur Folder Utama
- app/Services/: Berisi logika bisnis (Penerimaan, Peminjaman, Stok).
- app/Repositories/: Berisi query database.
- app/Imports/ & app/Exports/: Logika Import/Export Excel.
- database/migrations/: Skema database.
- resources/views/: Tampilan (Blade).

Perintah Artisan Penting
- php artisan stock:check-low-stock: Cek manual stok menipis & kirim notifikasi.
- php artisan warranty:check-expiring: Cek manual garansi yang akan habis.
- php artisan schedule:run: Jalankan pengecekan otomatis (biasanya dijadwalkan via Cron Job tiap menit).

Desain Sistem
- Warna Utama: Cobalt #0064e0
- Font: Montserrat
- Framework CSS: Tailwind CSS
- Icons: Font Awesome 6

---

## 7. Troubleshooting (Masalah Umum)

Q: Muncul error 419 Page Expired saat submit form.
A: Ini terjadi karena session kedaluwarsa. Solusi: Jalankan php artisan optimize:clear, lalu refresh browser (Ctrl+Shift+R).

Q: Data tidak tersimpan padahal form sudah diisi.
A: Periksa apakah ada pesan error merah di atas form. Jika tidak ada, cek storage/logs/laravel.log untuk melihat error database (misalnya ada kolom yang wajib diisi).

Q: Import Excel gagal, semua baris dilewati.
A: Pastikan ejaan Kategori, Lokasi, dan Satuan di Excel sama persis dengan yang ada di Master Data (perhatikan huruf besar/kecil dan spasi). Lihat Sheet "Petunjuk" di template Excel.

Q: Stok tidak bertambah setelah Penerimaan Barang.
A: Pastikan saat menyimpan penerimaan, tidak ada pesan error. Cek juga di menu Pergerakan Stok, apakah log "Masuk" tercatat.

Q: Waktu di sistem tidak sesuai (selisih jam).
A: Buka .env, pastikan APP_TIMEZONE=Asia/Jakarta. Lalu jalankan php artisan config:clear.

---