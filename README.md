# Aplikasi Penggajian (Python CLI)

Aplikasi berbasis terminal (CLI) sederhana menggunakan Python dan SQLite untuk membantu mencatat data karyawan, menghitung gaji bulanan, serta membuat slip gaji. Proyek ini dibuat untuk tugas mata kuliah **Algoritma dan Pemrograman**.

## Fitur

- **Manajemen Karyawan:** Tambah, ubah, hapus, dan filter data karyawan.
- **Tunjangan & Potongan:** Kelola daftar tunjangan dan potongan, lalu tetapkan ke masing-masing karyawan.
- **Perhitungan & Riwayat Gaji:** Menghitung total gaji berdasarkan komponen yang aktif, melihat riwayat pembayaran, serta memproses status transfer tertunda.
- **Slip Gaji & Notifikasi:** Pembuatan slip gaji PDF dan pengiriman email (sesuai konfigurasi lokal di folder `gaji/`).
- **Inisialisasi Otomatis:** Database SQLite dibuat dan diisi data contoh (`seed.py`) secara otomatis saat pertama kali dijalankan, lengkap dengan menu reset database.

## Struktur Folder

```text
├── main.py          # Menu utama aplikasi terminal
├── db.py            # Koneksi dan pembuatan tabel SQLite
├── seed.py          # Data contoh awal
├── karyawan/        # Fitur CRUD data karyawan
├── tunjangan/       # Fitur kelola & penetapan tunjangan
├── potongan/        # Fitur kelola & penetapan potongan
└── gaji/            # Perhitungan gaji, slip PDF, dan pengiriman email
```

## Cara Menjalankan

Pastikan Python 3 sudah terpasang, lalu jalankan dari direktori utama repositori:

```bash
python main.py
```
