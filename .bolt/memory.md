# Project memory

## Product intent & audience

- **SIPGIZI SARASWATI** — aplikasi internal Unit Gizi rumah sakit (bahasa pengguna: Indonesia sederhana).
- Target pengguna: petugas gizi rumah sakit dengan jabatan berbeda — Ahli Gizi, Pramusaji, Juru Masak, plus Kepala Instalasi (setengah terimplementasi).
- Inti alur kerja: kelola data pasien → tentukan diet/waktu makan → distribusi makanan → laporan & stiker label.

## Brand personality & voice

- Konteks formal/instansi rumah sakit; UI dan laporan dalam bahasa Indonesia.
- Pengguna meminta penjelasan dengan bahasa Indonesia sederhana — komunikasi non-teknis disukai.

## Visual design & UX direction

- Desain sudah ada dan dipertahankan; pengguna eksplisit melarang perubahan desain/kode/hapus file (patuhi hingga diminta lain).
- Fitur cetak penting: laporan distribusi (rekap per waktu makan, persentase progres, cetak/PDF) dan stiker label makanan format 4 kolom A4.
- Menu beradaptasi per jabatan pengguna.

## Decisions, constraints & rationale

- Teknologi: vanilla HTML/CSS/JS dalam satu `index.html` (tanpa framework); **Vite kini dipakai sebagai static dev server** via `package.json` baru (disetujui pengguna, dibuat tanpa menyentuh `index.html`); Supabase via CDN untuk Auth + database; localStorage untuk data demo/jadwal; fitur cetak browser.
- Isi repo kini: `index.html`, `README.md`, `.gitignore`, `package.json` (Vite), `package-lock.json`, `node_modules`. Vite sudah terpasang, build sukses, dan **Preview Bolt berjalan normal** — masalah "No preview available" selesai.
- Kendala aktif dari pengguna: jangan hapus file, jangan ubah kode, jangan buat tabel DB/akun petugas/isikan data pasien, jangan publikasi — sampai diminta.
- Kondisi database Supabase: **belum ada tabel** `patients`/`staff_profiles` dan belum ada akun petugas → login dan data pasien tetap gagal meski aplikasi tampil.
- Bug teridentifikasi (belum diperbaiki): fungsi render tabel pasien terpotong/menyatu dengan fungsi stiker; status "terkirim" hanya ke localStorage; popup uji "Tombol login tertekan" tertinggal di tombol Masuk; jabatan Kepala Instalasi tidak bisa login & menu Monitoring tak muncul; porsi Dapur selalu 0 (waktu makan "Belum ditentukan" saat load dari DB); tanggal lahir tidak tersimpan ke DB.

## Open questions & assumptions

- Langkah berikutnya yang ditunggu persetujuan: Tahap 1 — buat tabel `patients` + `staff_profiles` dengan RLS, akun Ahli Gizi pertama, perbaiki fungsi tabel pasien & hapus popup uji.
- Rencana bertahap yang sudah diajukan: Tahap 2 — persist distribusi/waktu makan/tanggal lahir ke DB, lengkapi Kepala Instalasi + Monitoring, pindahkan jadwal petugas ke DB. Tahap 3 — riwayat distribusi harian, pencarian/filter pasien, aktivasi akun petugas baru oleh Ahli Gizi.
- Cara menjalankan kini: Preview Bolt otomatis (Vite dev server); lokal: `npm install` lalu `npm run dev` (http://localhost:5173).