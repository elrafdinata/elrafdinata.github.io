# Cosmic Portfolio — Muhamad Rahel Alvizahri

Website portofolio statis (HTML/CSS/JS, tanpa build step).

## Menjalankan lokal
Buka `index.html` di browser, atau jalankan `python3 -m http.server 8000` lalu buka http://localhost:8000.

## Deploy lewat GitHub Pages
1. Push folder ini ke repositori GitHub.
2. Settings → Pages → Source: branch `main`, folder `/ (root)`.

## Catatan
- Data profil, skills, dan proyek ada di bagian `<script>` (objek `P`, `SK`, `PJ`).
- Data GitHub diambil dari GitHub API publik; jika gagal, tombol profil tetap tampil.
- Chatbot Cosmic AI saat ini memakai fitur khusus claude.ai dan TIDAK berfungsi di luar itu.
  Agar aktif di hosting sendiri, perlu backend (mis. Node/Express `POST /api/chat`) yang menyimpan API key
  di environment variable, lalu ganti fungsi `send()` agar memanggil endpoint tersebut.
