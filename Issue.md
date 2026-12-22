# Issue #01 — Inisialisasi Project (Node.js + Next.js + Drizzle ORM + PostgreSQL)

Status: Open
Assignee: AI Agent
Ruang Lingkup: Setup Awal Saja (Belum ada fitur bisnis, UI kompleks, atau autentikasi)

## Tujuan
Menyiapkan kerangka dasar website di folder root (`.`) secara deterministik dan dapat diverifikasi lewat CLI.

## Runtime & Stack Wajib
- Runtime: Node.js + npm
- Framework: Next.js (App Router, TypeScript)
- ORM: Drizzle ORM (`drizzle-orm`, `drizzle-kit`)
- Database: PostgreSQL (`pg` atau `postgres`)

## Langkah Eksekusi
1. Verifikasi Runtime
   - Pastikan `node -v` dan `npm -v` tersedia dan kompatibel dengan Next.js.

2. Inisialisasi Project di Root (`.`)
   - Buat kerangka Next.js (TypeScript, App Router, direktori `src/`) langsung di folder `.` tanpa membuat subfolder baru.
   - Pertahankan file yang sudah ada (`Issue.md`, `promting.txt`, `.git/`).

3. Install Dependency
   - Install `drizzle-orm` dan driver PostgreSQL (`pg` atau `postgres`).
   - Install `drizzle-kit` (dan `@types/pg` jika memakai `pg`) sebagai dev dependency.

4. Buat Struktur Dasar
   - `src/app/` — entrypoint Next.js App Router
   - `src/db/index.ts` — koneksi PostgreSQL dan export instance Drizzle
   - `src/db/schema.ts` — schema awal minimal (placeholder)
   - `drizzle.config.ts` — konfigurasi Drizzle Kit menuju `src/db/schema.ts` dan `DATABASE_URL`
   - `.env.example` — template berisi `DATABASE_URL`
   - `.gitignore` — wajib mengabaikan `.env`, `node_modules`, `.next`

5. Verifikasi & Laporan
   - Jalankan `npm run build` dan pastikan tidak ada error TypeScript/build.
   - Pastikan `drizzle.config.ts` dan schema terbaca bersih lewat CLI (`npx drizzle-kit ...`).
   - Laporkan daftar file yang dibuat/diubah, versi package terpasang, dan hasil perintah verifikasi.

## Batasan untuk Agent
- Jangan tambah library di luar stack di atas kecuali dibutuhkan sebagai peer dependency.
- Simpan seluruh file project dan `node_modules` di dalam workspace ini (`D:\Project\Learning 1`).
- Jangan pernah commit `.env` atau menulis kredensial langsung di kode.
- Berhenti setelah setup dasar dan verifikasi selesai; tunggu issue berikutnya sebelum membuat fitur.
