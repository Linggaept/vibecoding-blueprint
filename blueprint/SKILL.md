---
name: blueprint
description: Menyiapkan proyek Next.js + Supabase dari PRD.md – memecah PRD jadi modul, membuat RULES.md, PROGRESS.md, CLAUDE.md, dan pengaman .env. Dipanggil sekali di awal proyek dengan /blueprint.
disable-model-invocation: true
---

# /blueprint

Skill ini dijalankan sekali per proyek, sebelum ada kode aplikasi. Tugasnya hanya menyiapkan aturan dan rencana. Jangan menulis kode aplikasi, jangan menjalankan create-next-app, dan jangan memasang library di skill ini.

Pengguna bukan programmer. Jelaskan dengan bahasa sehari-hari dan ringkas, dalam Bahasa Indonesia.

## Langkah 1 – Cek kondisi folder
1. Pastikan `PRD.md` ada di root folder proyek. Kalau tidak ada: berhenti, jelaskan bahwa PRD dibuat dulu di Claude chat memakai template PROMPT-PRD, lalu disimpan sebagai `PRD.md` di folder ini.
2. Kalau `RULES.md` atau `PROGRESS.md` sudah ada: jangan ditimpa. Tanyakan ke pengguna dengan pilihan:
   - Batalkan, proyek ini sudah pernah di-blueprint (Rekomendasi)
   - Buat ulang, berkas lama disimpan sebagai `.bak`
3. Kalau `CLAUDE.md` sudah ada dan bukan buatan skill ini: jangan ditimpa. Tambahkan baris `@RULES.md` dan `@PROGRESS.md` di paling atas, lalu beri tahu pengguna.

## Langkah 2 – Baca PRD
Baca `PRD.md` sampai habis. Catat: nama aplikasi, daftar peran, daftar modul beserta isinya, data yang dicatat, daftar "Yang TIDAK boleh terjadi", data publik, dan referensi tampilan.

## Langkah 3 – Tanyakan yang kurang (maksimal 3 pertanyaan)
Tanya hanya hal yang tidak dijawab PRD. Pakai tool pertanyaan (AskUserQuestion) bila tersedia. Setiap pertanyaan punya pilihan, yang disarankan di urutan pertama dengan label "(Rekomendasi)" dan alasan satu kalimat.

Pertanyaan yang biasanya perlu:
- Jumlah peran, bila PRD tidak jelas. Rekomendasi: 2 peran.
- Ada data yang boleh dilihat tanpa login? Rekomendasi: tidak ada.
- Modul yang terlalu besar untuk satu sesi: dipecah dua? Rekomendasi: dipecah.

Jangan menanyakan stack. Stack dikunci: Next.js (App Router), Supabase, deploy ke Vercel.

## Langkah 4 – Susun daftar modul
Aturan penyusunan:
- Modul 01 selalu login dan peran. Modul terakhir selalu deploy.
- Urutkan supaya tiap modul hanya bergantung pada modul sebelumnya.
- Tiap modul cukup kecil untuk dikerjakan dalam satu sesi Claude Code. Kalau satu modul menyentuh lebih dari 3 tabel atau lebih dari 4 halaman, pecah.
- Setiap poin "Yang TIDAK boleh terjadi" di PRD harus masuk sebagai edge case wajib di modul yang relevan. Tidak boleh ada yang tercecer.

Tunjukkan daftar modul (nomor, nama, isi satu kalimat) ke pengguna dan minta persetujuan sebelum menulis berkas. Kalau pengguna minta ubah, ubah dulu lalu tunjukkan lagi.

## Langkah 5 – Tulis berkas
Setelah disetujui, buat berkas berikut. Template ada di `${CLAUDE_SKILL_DIR}/templates/`.

1. `docs/modules/NN-nama-kebab.md` untuk tiap modul, dari `templates/module.md`. Isi semua bagian dari PRD. Tabel aturan akses memakai nama peran dari PRD.
2. `RULES.md`: salin dari `templates/RULES.md` apa adanya.
3. `PROGRESS.md`: dari `templates/PROGRESS.md`. Isi tabel modul dengan semua modul berstatus "belum". Bagian "Lanjut dari sini": modul berikutnya 01.
4. `CLAUDE.md`: salin dari `templates/CLAUDE.md` (kecuali sudah ada, lihat Langkah 1).
5. `.claude/settings.json`: salin dari `templates/settings.json`. Kalau sudah ada, gabungkan isi `permissions.deny` tanpa menghapus aturan lama.
6. `.gitignore`: pastikan ada baris `.env*` dan `!.env.example`. Tambahkan bila belum ada; jangan hapus baris lain.
7. Folder `docs/reports/` (kosong, dengan berkas `.gitkeep`) dan folder `design/` bila belum ada.

Jangan membaca atau membuat `.env` maupun `.env.local`.

## Langkah 6 – Git
- Bila folder belum repo git: jalankan `git init`.
- Commit pertama hanya atas izin pengguna. Tanyakan dengan pilihan: commit sekarang dengan pesan `chore: add project blueprint` (Rekomendasi) / jangan commit dulu.
- Jangan push di skill ini.

## Langkah 7 – Penutup
Sampaikan ke pengguna, singkat:
1. Berkas yang dibuat.
2. Daftar modul.
3. Langkah berikutnya: ketik `/clear`, lalu "mulai modul 01". Mulai dari situ, setiap modul mengikuti alur di RULES.md: plan, persetujuan, kerjakan, cek, laporan, cek tampilan, push.

## Cek sebelum selesai
- [ ] Semua poin "Yang TIDAK boleh terjadi" di PRD muncul sebagai edge case di salah satu berkas modul.
- [ ] Modul pertama login dan peran, modul terakhir deploy.
- [ ] `.env*` ada di `.gitignore`.
- [ ] `CLAUDE.md` berisi `@RULES.md` dan `@PROGRESS.md`.
- [ ] Tidak ada kode aplikasi yang ditulis.
