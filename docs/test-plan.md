# Test Plan KosFinder

Pengujian dilakukan manual di emulator Android dengan backend Supabase asli serta diverifikasi dengan unit/widget test otomatis (`flutter test`).

| ID | AC terkait | Langkah | Hasil yang diharapkan | Hasil nyata | Lulus |
|---|---|---|---|---|---|
| TP01 | US01-AC1 | Buka aplikasi dengan internet aktif | Daftar kos tampil dari Supabase | Daftar kos tampil | Ya |
| TP02 | US01-AC2 | Kosongkan data kos lalu buka aplikasi | Pesan "Belum ada kos yang terdaftar" | Belum diuji manual |  |
| TP03 | US01-AC3 | Matikan internet lalu buka aplikasi | Pesan "Gagal memuat data, periksa koneksi internet Anda" dan tombol Coba Lagi, tidak crash | Belum diuji manual |  |
| TP04 | US01-AC4 | Buka aplikasi tanpa login dan pilih kos | Daftar kos dan detail kos dapat diakses tanpa diminta login | Daftar dan detail dapat diakses tanpa login | Ya |
| TP05 | US02-AC1 | Ketuk salah satu kartu kos | Halaman detail terbuka dengan info lengkap kos | Halaman detail terbuka lengkap | Ya |
| TP06 | US02-AC2 | Ketuk nomor WhatsApp di halaman detail | Nomor tersalin ke clipboard dan SnackBar "Nomor WhatsApp berhasil disalin" tampil | Belum diuji manual |  |
| TP07 | US03-AC1 | Cari "singaraja" lalu "Singaraja" | Hasil sama, pencarian tidak peka huruf besar-kecil pada nama atau area | Hasil sama | Ya |
| TP08 | US03-AC2 | Terapkan filter harga maksimal | Kos dengan harga di atas batas tidak tampil | Kos di atas batas tidak tampil | Ya |
| TP09 | US03-AC3 | Centang filter fasilitas "WiFi" dan "AC" | Hanya kos yang memiliki minimal kedua fasilitas tersebut yang tampil | Belum diuji manual |  |
| TP10 | US03-AC4 | Terapkan pencarian/filter yang tidak cocok dengan kos mana pun | Pesan "Tidak ada kos yang sesuai dengan kriteria pencarian" | Belum diuji manual |  |
| TP11 | US04-AC1 | Buka Login > Daftar, isi email valid dan sandi >= 6 karakter, ketuk Daftar | Akun terdaftar di Supabase Auth dan pemilik langsung masuk ke Dashboard Pemilik | Belum diuji manual (lulus widget test) |  |
| TP12 | US04-AC2 | Masukkan email dan kata sandi pemilik yang benar, ketuk Masuk | Autentikasi berhasil dan diarahkan ke Dashboard Pemilik | Belum diuji manual (lulus widget test) |  |
| TP13 | US04-AC3 | Masukkan email atau kata sandi yang salah, ketuk Masuk | Muncul pesan "Email atau kata sandi salah" | Pesan "Email atau kata sandi salah" tampil | Ya |
| TP14 | US04-AC4 | Di Dashboard Pemilik, ketuk tombol logout di pojok kanan atas | Sesi berakhir dan kembali ke daftar kos sebagai pencari | Belum diuji manual (lulus widget test) |  |
| TP15 | US05-AC1 | Login sebagai Pemilik A, tekan `+`, isi form valid (nama, area, alamat, harga angka, WA), simpan | Data tersimpan dengan `owner_id` Pemilik A dan muncul di dashboard serta katalog | Belum diuji manual (lulus widget test) |  |
| TP16 | US05-AC2 | Kosongkan nama/area/WA atau isi harga `0` pada form kos, ketuk simpan | Pesan validasi tampil dan request tidak dikirim ke Supabase | Belum diuji manual (lulus widget test) |  |
| TP17 | US06-AC1 | Di Dashboard Pemilik A, ketuk ikon edit, ubah harga/fasilitas, simpan | Data di Supabase terbarui | Belum diuji manual (lulus widget test) |  |
| TP18 | US06-AC2 | Login sebagai Pemilik B, coba ubah kos milik Pemilik A (UI & request backend) | Kos milik A tidak tampil di dashboard B; request update langsung ditolak RLS (0 baris terubah) | Belum diuji manual (policy RLS `auth.uid() = owner_id` aktif di `001_init.sql`) |  |
| TP19 | US07-AC1 | Ketuk ikon hapus pada kartu kos milik sendiri | Muncul dialog konfirmasi "Apakah Anda yakin ingin menghapus kos ini secara permanen?" | Belum diuji manual (lulus widget test) |  |
| TP20 | US07-AC2 | Setujui dialog konfirmasi dengan mengetuk "Hapus" | Record terhapus permanen dari Supabase dan hilang dari daftar | Belum diuji manual (lulus widget test) |  |
| TP21 | US07-AC3 | Login sebagai Pemilik B, coba hapus kos milik Pemilik A via backend | Request hapus ditolak oleh policy RLS Supabase (0 baris terhapus) | Belum diuji manual (policy RLS `auth.uid() = owner_id` aktif di `001_init.sql`) |  |

## Catatan
- Seluruh fitur **Slice 1 sampai Slice 4** (T01–T16) sudah diimplementasikan dan lulus `flutter analyze` serta `flutter test`.
- Fitur **Slice 5 (bonus / US08 ketersediaan kamar)** belum dikerjakan (T17–T18 masih `Pending`).
- Pastikan migrasi `supabase/migrations/001_init.sql` dan `002_grant_authenticated.sql` telah dijalankan di Supabase SQL Editor agar hak akses DML `authenticated` dan RLS berjalan penuh.
