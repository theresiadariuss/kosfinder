# KosFinder

Aplikasi Android berbasis Flutter untuk memudahkan pencari menemukan informasi kos secara cepat dan terstruktur tanpa perlu login, serta memudahkan pemilik kos mengelola data kos miliknya secara aman dengan backend Supabase dan Row Level Security (RLS).

## Identitas Pengembang
- **Nama**: Theresia Darius
- **NIM**: 2415051116
- **Kelas**: PTI 5A

## Fitur Tersedia (Slice 1 – 4)
- **Daftar Kos Publik (US01)**: Menampilkan daftar kos dari Supabase beserta nama, area, harga per bulan, tipe penghuni, ikon fasilitas, serta penanganan state kosong dan error koneksi.
- **Detail Kos & Salin Kontak (US02)**: Menampilkan rincian lengkap kos (alamat, deskripsi, fasilitas) dan fitur ketuk untuk menyalin nomor WhatsApp pemilik ke clipboard.
- **Pencarian & Filter (US03)**: Pencarian kata kunci *case-insensitive* pada nama/area serta filter harga sewa bulanan maksimal dan fasilitas (WiFi, AC, Kamar Mandi Dalam, Listrik Termasuk).
- **Autentikasi Pemilik Kos (US04)**: Registrasi, login, dan logout berbasis email & password melalui Supabase Auth. Pencari tanpa login tetap dapat menjelajahi katalog.
- **Manajemen Kos Pemilik / CRUD (US05 – US07)**: Tambah kos baru dengan validasi form, ubah data kos milik sendiri, dan hapus permanen dengan dialog konfirmasi. Seluruh hak akses mutasi ditegakkan di backend lewat kebijakan RLS Supabase (`auth.uid() = owner_id`).
- **Halaman About**: Menampilkan nama aplikasi dan identitas pengembang (`2415051116 - Theresia Darius`).

## Cara Menjalankan
Aplikasi membaca kredensial Supabase melalui `--dart-define` (tidak pernah ditulis di source code). Ganti nilai palsu di bawah dengan URL dan Anon/Publishable Key proyek Supabase Anda saat menjalankan secara lokal:

```bash
flutter pub get
flutter run --dart-define=SUPABASE_URL=https://contoh-project.supabase.co --dart-define=SUPABASE_ANON_KEY=contoh_anon_key_palsu
```

Untuk build APK release Android:

```bash
flutter build apk --release --dart-define=SUPABASE_URL=https://contoh-project.supabase.co --dart-define=SUPABASE_ANON_KEY=contoh_anon_key_palsu
```

Untuk menjalankan analisis statis dan seluruh pengujian otomatis (tanpa koneksi Supabase):

```bash
flutter analyze
flutter test
```

## Konfigurasi Database Supabase
Jalankan migrasi berikut secara berurutan di SQL Editor proyek Supabase:
1. `supabase/migrations/001_init.sql` (skema tabel `kos`, index, dan kebijakan RLS).
2. `supabase/migrations/002_grant_authenticated.sql` (hak akses `GRANT SELECT` untuk `anon` dan `SELECT, INSERT, UPDATE, DELETE` untuk `authenticated`).

## Batasan Versi 1
- Tidak mencakup pembayaran online, transaksi sewa, chat internal, tautan `wa.me`, upload foto, ulasan/rating, peta/GPS, rekomendasi AI, maupun verifikasi identitas pemilik.
- Filter berdasarkan tipe penghuni belum disediakan (tipe penghuni hanya disimpan dan ditampilkan).
- **Fitur Bonus (Slice 5 / US08)**: Pengelolaan dan tampilan jumlah kamar tersedia belum diimplementasikan di UI.
