# vibecoding-blueprint

Paket skill `/blueprint` untuk Claude Code. Dipakai di kelas vibecoding dengan stack Next.js + Supabase, deploy ke Vercel.

## Isi
- `blueprint/` – folder skill: `SKILL.md` dan `templates/` (RULES.md, CLAUDE.md, PROGRESS.md, settings.json, module.md)
- `PROMPT-PRD.md` – template prompt untuk membuat PRD.md di Claude chat

## Cara pakai
1. Salin folder `blueprint/` ke `~/.claude/skills/blueprint/`.
2. Buat PRD di Claude chat memakai `PROMPT-PRD.md`, simpan sebagai `PRD.md` di folder proyek.
3. Buka Claude Code di folder proyek, ketik `/blueprint`.
4. Setelah selesai, ketik `/clear`, lalu "mulai modul 01".
