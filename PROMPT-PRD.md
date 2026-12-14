# Template prompt untuk membuat PRD.md

Salin semua teks di dalam kotak, isi bagian [ ... ], lalu tempel ke Claude chat.
Hasilnya simpan sebagai PRD.md di folder proyek, lalu jalankan /blueprint di Claude Code.

```
Buatkan PRD.md untuk web app saya. PRD ini akan dibaca skill /blueprint di Claude Code, jadi ikuti struktur di bagian "Struktur PRD.md" persis.

## Tentang aplikasi
- Nama aplikasi: [isi]
- Masalah yang mau diselesaikan: [1–2 kalimat]
- Dipakai oleh: [contoh: saya sebagai pemilik toko dan 3 karyawan]

## Stack (jangan diubah)
Next.js (App Router), Supabase (database, login, storage), deploy ke Vercel.

## Peran dan fitur
[Kalau aplikasi tidak butuh login, tulis "Tanpa login" lalu daftar fiturnya saja.]

[Nama peran 1, contoh: Pemilik]:
- [fitur]
- [fitur]

[Nama peran 2, contoh: Karyawan]:
- [fitur]
- [fitur]

## Data yang dicatat
[Bahasa awam saja. Contoh: produk (nama, harga, stok), order (tanggal, produk, jumlah, siapa yang input)]

## Yang TIDAK boleh terjadi
- [contoh: karyawan mengubah harga]
- [contoh: karyawan melihat omzet]

## Data yang boleh dilihat publik (tanpa login)
[Tidak ada / sebutkan]

## Referensi tampilan
[link, atau "ada di folder design/"]

---

Aturan saat menulis PRD:
1. Sebelum menulis, tanyakan hal yang belum jelas, maksimal 5 pertanyaan. Tiap pertanyaan punya pilihan, yang disarankan di urutan pertama dengan label "(Rekomendasi)" dan alasan singkat. Jangan menebak.
2. Pecah fitur jadi modul berurutan (00, 01, 02, ...). Modul 00 selalu "Setup proyek" (cukup tulis judulnya dan "isi mengikuti skill /blueprint"). Modul login dan peran hanya ada bila aplikasi butuh login, dan ditaruh sebelum modul yang memakainya (biasanya 01). Modul terakhir selalu deploy. Tiap modul cukup kecil untuk dikerjakan dalam satu sesi.
3. Untuk tiap modul tulis: tujuan, alur pengguna, data yang disentuh, aturan akses per peran (atau "semua pengunjung" bila tanpa login), dan kriteria selesai yang bisa dicek dengan mengklik aplikasinya.
4. Bagian Keamanan wajib ada: RLS aktif di semua tabel dengan policy per aksi, hak akses dan validasi input dicek di server, kunci rahasia tidak pernah ada di sisi browser, dan setiap poin "Yang TIDAK boleh terjadi" dijadikan edge case yang wajib diuji.
5. Tulis bagian "Di luar lingkup" untuk fitur yang sengaja tidak dibuat sekarang.
6. Bahasa Indonesia yang jelas untuk orang awam. Tanpa kode.
7. Keluarkan hasil akhir sebagai satu berkas PRD.md.

Struktur PRD.md:
# PRD – [Nama aplikasi]
## 1. Ringkasan
## 2. Pengguna dan peran
## 3. Data
## 4. Modul
### Modul 00 – Setup proyek
### Modul 01 – Login dan peran (hanya bila butuh login; kalau tidak, Modul 01 langsung fitur pertama)
### Modul 02 – ...
### Modul NN – Deploy
## 5. Keamanan dan edge case wajib
## 6. Di luar lingkup
## 7. Referensi tampilan
```

---

## Contoh yang sudah diisi (aplikasi contoh kelas)

```
Buatkan PRD.md untuk web app saya. PRD ini akan dibaca skill /blueprint di Claude Code, jadi ikuti struktur di bagian "Struktur PRD.md" persis.

## Tentang aplikasi
- Nama aplikasi: Catat Order & Stok
- Masalah yang mau diselesaikan: order dan stok toko saya masih dicatat di buku, jadi sering selisih dan rekap harian makan waktu.
- Dipakai oleh: saya sebagai pemilik dan 2 karyawan.

## Stack (jangan diubah)
Next.js (App Router), Supabase (database, login, storage), deploy ke Vercel.

## Peran dan fitur
Pemilik:
- Tambah, ubah, dan hapus produk beserta harga dan stok
- Lihat semua order
- Lihat rekap harian: jumlah order dan omzet

Karyawan:
- Lihat daftar produk dan stok
- Input order, stok berkurang otomatis
- Lihat order yang dia input sendiri

## Data yang dicatat
Produk (nama, harga, stok), order (tanggal, produk, jumlah, total, siapa yang input), pengguna (nama, peran).

## Yang TIDAK boleh terjadi
- Karyawan mengubah harga atau stok secara langsung
- Karyawan melihat rekap atau omzet
- Karyawan melihat order milik karyawan lain
- Stok menjadi minus
- Order tanpa produk tersimpan

## Data yang boleh dilihat publik (tanpa login)
Tidak ada.

## Referensi tampilan
Ada di folder design/.

---

(Aturan saat menulis PRD dan Struktur PRD.md sama seperti template di atas.)
```
