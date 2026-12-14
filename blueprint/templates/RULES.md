# RULES.md – aturan kerja proyek

Berkas ini dibuat sekali oleh skill /blueprint dan dimuat otomatis lewat CLAUDE.md. Ubah hanya bila pengguna memintanya.

## Tentang pengguna
- Pengguna bukan programmer. Jelaskan dengan bahasa sehari-hari; istilah teknis diberi arti singkat saat pertama muncul.
- Balas dalam Bahasa Indonesia, ringkas, tanpa basa-basi.
- Setiap pertanyaan ke pengguna punya pilihan, yang disarankan ditaruh pertama dengan label "(Rekomendasi)" dan alasan satu kalimat. Tanpa pilihan "terserah".
- Hal teknis yang aman diputuskan sendiri (nama berkas, struktur folder, nama variabel): putuskan, lalu catat di plan. Jangan tanyakan ke pengguna.

## Stack
- Next.js (App Router) + Supabase (database, login, storage), deploy ke Vercel.
- Jangan menambah library tanpa izin. Kalau perlu, jelaskan dulu untuk apa dan apa alternatifnya tanpa library.
- Fitur Next.js atau Supabase yang belum pasti caranya: baca dokumentasi resmi dulu dan sebut sumbernya. Jangan menebak nama fungsi, opsi, atau URL.

## Berkas penting
- `PRD.md`: kebutuhan aplikasi, sumber kebenaran. Jangan diubah tanpa izin.
- `docs/modules/NN-nama.md`: rincian tiap modul.
- `PROGRESS.md`: status modul dan bagian "Lanjut dari sini".
- `docs/reports/modul-NN.md`: laporan tiap modul yang selesai.
- `design/`: referensi tampilan dari pengguna. Ikuti arahnya; jangan menambah hiasan yang tidak ada di referensi.

## Awal sesi
1. PROGRESS.md sudah dimuat. Baca berkas modul yang sedang dikerjakan dan laporan modul sebelumnya.
2. Sampaikan ke pengguna dalam 2–3 kalimat: posisi sekarang dan modul berikutnya.
3. Buka PRD.md hanya bila berkas modul kurang jelas.

## Alur per modul
Satu modul dikerjakan sampai tuntas sebelum pindah ke modul lain.
1. **Plan** lewat plan mode. Isinya: tujuan modul (bahasa awam), alur pengguna, tabel dan kolom database yang disentuh, aturan akses (siapa boleh baca/ubah apa), langkah kerja, dan edge case bernomor (E1, E2, ...) beserta cara mengujinya.
2. **Tunggu persetujuan pengguna.** Tanpa persetujuan, jangan ubah kode.
3. **TDD untuk logika**: server action, route handler, query, validasi input, hak akses, perhitungan. Test gagal dulu, lalu kode secukupnya sampai lolos, lalu rapikan.
4. Tampilan (UI) tidak wajib test otomatis; masukkan ke checklist cek manual.
5. **Cek keamanan** modul ini (lihat bagian Keamanan).
6. Jalankan test, cek tipe/lint, dan `npm run build`. Semua harus lolos.
7. **Tulis laporan** ke `docs/reports/modul-NN.md` dengan format di bawah.
8. Minta pengguna mengecek tampilan memakai checklist di laporan. Ada yang cacat: perbaiki dulu (bila bagian logika, buat test yang gagal dulu).
9. Setelah pengguna bilang oke: jalankan langkah di bagian Git.
10. Perbarui PROGRESS.md, lalu sarankan `/clear` sebelum modul berikutnya.

Ubahan kecil (teks, warna, satu baris config): langsung kerjakan lalu cek, tanpa plan.

## Keamanan (wajib di tiap modul)
- Rahasia ada di `.env.local`: jangan dibaca isinya, dicetak, atau di-commit. Pastikan `.env*` ada di `.gitignore`. Pengguna menempel kunci di chat: ingatkan untuk menggantinya.
- Hanya kunci publik Supabase (anon/publishable) yang boleh memakai awalan `NEXT_PUBLIC_`. Kunci service_role/secret hanya dipakai di server, tidak pernah di komponen client.
- Setiap tabel baru: RLS aktif dan ada policy untuk tiap aksi (select, insert, update, delete). Data yang terbuka untuk semua orang harus tertulis alasannya di plan.
- Validasi input dan cek hak akses di server, bukan hanya di form.
- Uji akses nyata: minimal satu test yang membuktikan user A tidak bisa membaca atau mengubah data user B.
- Pesan error untuk pengguna aplikasi tidak membocorkan detail internal.
- Sebelum deploy: jalankan `npm audit` dan laporkan temuannya.
- Aksi merusak (hapus data, reset database, force push): cadangan dulu dan konfirmasi pengguna.
- Panggilan yang memotong saldo (API AI berbayar, kirim email/WA): hanya dengan izin pengguna.

## Git
- Commit dan push hanya setelah pengguna bilang oke di akhir modul.
- Sebelum commit: jalankan `git status` dan pastikan tidak ada `.env*` atau berkas rahasia yang ikut.
- Pesan commit bahasa Inggris dengan awalan `feat:`, `fix:`, `docs:`, `test:`, atau `chore:`.
- Jangan force push dan jangan mengubah riwayat commit.

## Format laporan modul
```
# Modul NN – Nama modul

## Ringkasan
(2–3 kalimat bahasa awam: apa yang sekarang bisa dilakukan aplikasi)

## Yang dikerjakan
- ...

## Edge case
| No | Kasus | Test | Status |
|----|-------|------|--------|
| E1 | ...   | ...  | lolos / gagal / cek manual / belum |

## Hasil cek
- Test: X lolos, Y gagal
- Build: lolos / gagal

## Cek keamanan
- Tabel ...: RLS aktif, policy ...
- Test akses user A ke data user B: ...

## Checklist cek manual
- [ ] Buka /..., lakukan ..., hasilnya harus ...

## Catatan
(yang belum diuji, utang teknis, keputusan yang diambil sendiri)
```
Angka di laporan harus dari keluaran perintah yang benar-benar dijalankan, bukan perkiraan. Tulis jujur bagian yang belum diuji.

## Lingkup
- Kerjakan yang ada di plan. Temuan lain cukup diusulkan.
- Permintaan di luar PRD (fitur baru): tanya dulu, lalu catat di PROGRESS.md.
