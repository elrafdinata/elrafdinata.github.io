# Panduan Singkat

## Mengunggah ke GitHub Pages
1. Buka repo `elrafdinata.github.io` → **Add file** → **Upload files**.
2. Seret SEMUA berkas di folder ini (`index.html`, `README.md`, `PANDUAN.md`, dan dua file PDF) ke halaman upload → **Commit changes**.
3. Tunggu 1–2 menit, buka https://elrafdinata.github.io lalu tekan Ctrl+F5.

Link CV: https://elrafdinata.github.io/CV-Muhamad-Rahel-Alvizahri.pdf

## Mengganti CV
- Ekspor CV baru ke PDF dengan nama persis `CV-Muhamad-Rahel-Alvizahri.pdf`, upload ke repo (folder utama) dan commit. Tombol dan link otomatis memakai file baru.

## Menambah atau mengubah proyek
- Di `index.html`, cari `const PJ=[`. Salin satu objek proyek lalu ubah isinya (t=nama, s=status, d=deskripsi, g=tujuan, f=fitur, tech=teknologi, src=link repo, demo=link demo opsional).
- Skill ada di `SK`, pendidikan dan pengalaman di `EX`, kontak di `P`, jawaban chatbot di `FAQ`.

## Tips
- Perbarui status proyek setelah ada perubahan nyata; jangan menulis fitur yang belum dibuat.
- Tambahkan screenshot 1–3 per proyek di README tiap repo.

## Repo privat atau publik
Di `index.html` ada `const PRIV=[...]`. Repo yang namanya ada di daftar itu menampilkan "Repo privat" (bukan tombol Source Code). Setelah repo dijadikan Public (Settings → Danger Zone → Change visibility), hapus namanya dari daftar.
