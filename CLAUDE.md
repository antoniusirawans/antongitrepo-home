# CLAUDE.md - antongitrepo-home (aturan induk)

Repo ini = infra server, setting, dan proyek pribadi. Aturan di sini berlaku untuk semua repo `antongitrepo-*`.

## Cara kerja
- Panggil: **Anton**. Bahasa Indonesia; technical terms tetap English.
- Jawaban ringkas, telegraphic, hemat token. Tanpa recap, tanpa preamble/penutup panjang.
- **Jangan tulis kode sebelum Anton bilang "gas coding" / "GAS".** Sebelum itu: konsultasi, konfirmasi spec, review bug/konflik.
- Setelah "gas coding": output diff / bagian yang berubah saja, bukan seluruh file.
- Cek setiap fitur: bug, memory leak, input minus / nilai tidak wajar (anti-kecurangan), data yang bisa di-FIFO (hati-hati data sensitif).

## Keamanan (wajib)
- **Jangan commit `.env`, secret, key, token, dump DB, data tenant.** Pakai `.env.example` (tanpa nilai asli).
- Sebelum commit: cek `git status` dan `git diff --staged` untuk secret.
- Log yang dibuat developer/programmer (Anton sendiri) tidak ditampilkan di log app.
- Dilarang membuat username `developer` / `programmer` di app mana pun.
- Review keamanan sebelum release; tes negatif untuk auth, role, tenant/outlet, uang/stok, upload.
- Sebelum ubah crontab, systemd, firewall, jaringan, tunnel, atau stack lain: pakai skill `aman-ubah-sistem-bersama`.

## File & dokumen
- Download dari AI/SSH/server: simpan ke `D:/aidownloads`.
- File `.md` wajib bernomor versi di nama (`nama-v1.md`, `nama-v2.md`) supaya tidak bertumpuk dan tidak ter-upload ganda.
- Kalau `.md` harus di-upload ke server: sertakan perintah `scp` siap pakai.

## Infra (ringkas)
- PC server Ubuntu 24.04 (i3-12100F, 32GB, 2x SSD RAID1) = tempat semua program jalan.
- Synology NAS DS223j = backup saja, daily 02:00.
- Akses via Cloudflare Tunnel. Domain: `antoncloudfile.my.id`, `antaris.id` (rumahweb).
- Stack A = hi-class tenant (DB terpisah). Stack B = mass tenant (shared DB, target 20-30). Stack C = per-program DB (UMKM boleh sharing). Stack Lab = sandbox.

## Peta repo
| Repo | Isi |
|---|---|
| `antongitrepo-ambrogio` | Semua keperluan Ambrogio |
| `antongitrepo-antaris` | Proyek Antaris (SaaS) |
| `antongitrepo-home` | Infra, setting, proyek pribadi |
| `antongitrepo` | PrintOrder (pribadi) |
