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

- Teknologi: vanilla HTML/CSS/JS dalam satu `index.html` (tanpa framework/build step); Supabase via CDN untuk Auth + database; localStorage untuk data demo/jadwal; fitur cetak browser.
- Proyek terhubung ke GitHub. Isi repo: `index.html`, `README.md`, `.gitignore`, dan `package-lock.json` kosong tanpa `package.json` — error `npm install` bisa diabaikan.
- Kendala aktif dari pengguna: jangan hapus file, jangan ubah kode, jangan buat tabel DB/akun petugas/isikan data pasien, jangan publikasi — sampai diminta.
- **Penyebab "No preview available"** (sudah dijelaskan ke pengguna): Bolt menjalankan Preview via perintah dev yang membaca `package.json`; file itu tidak ada. Solusi yang ditunggu izin: buat `package.json` sederhana dengan static dev server (tanpa menyentuh kode aplikasi).
- Kondisi database Supabase: **belum ada tabel** `patients`/`staff_profiles` dan belum ada akun petugas → login dan data pasien selalu gagal meski kode benar.
- Bug teridentifikasi (belum diperbaiki): fungsi render tabel pasien terpotong/menyatu dengan fungsi stiker; status "terkirim" hanya ke localStorage; popup uji "Tombol login tertekan" tertinggal di tombol Masuk; jabatan Kepala Instalasi tidak bisa login & menu Monitoring tak muncul; porsi Dapur selalu 0 (waktu makan "Belum ditentukan" saat load dari DB); tanggal lahir tidak tersimpan ke DB.

## Open questions & assumptions

- Menunggu keputusan pengguna, dua opsi yang ditawarkan: (a) buat `package.json` agar Preview berjalan, atau (b) lanjut ke pembuatan tabel database.
- Rencana bertahap yang sudah diajukan (menunggu persetujuan):
  - Tahap 1: buat tabel `patients` + `staff_profiles` dengan RLS, akun Ahli Gizi pertama, perbaiki fungsi tabel pasien & hapus popup uji.
  - Tahap 2: persist distribusi/waktu makan/tanggal lahir ke DB, lengkapi Kepala Instalasi + Monitoring, pindahkan jadwal petugas ke DB.
  - Tahap 3: riwayat distribusi harian, pencarian/filter pasien, aktivasi akun petugas baru oleh Ahli Gizi dari aplikasi.
- Asumsi: cara sementara menjalankan aplikasi adalah membuka `index.html` langsung di browser (login tetap gagal sampai DB diisi).