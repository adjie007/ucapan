# Ucapan Selamat Idul Fitri 1448 H

Halaman ucapan Lebaran dari **Aji & Keluarga**, lengkap dengan takbiran.

**Buka halamannya: https://adjie007.github.io/ucapan/**

[![Keluarga di depan masjid dengan ucapan Selamat Hari Raya Idul Fitri](preview.jpg)](https://adjie007.github.io/ucapan/)

## Isi halaman

- Ucapan Idul Fitri, doa *taqabbalallahu minna wa minkum* beserta artinya, dan permohonan maaf lahir batin.
- Takbiran yang diputar berulang. Ketuk tombol **Putar takbiran** atau bagian mana saja di layar untuk memulainya, karena browser HP memblokir suara otomatis.
- Ilustrasi keluarga di depan masjid, bulan sabit, dan ketupat yang melayang naik. Animasinya berhenti jika perangkat diatur untuk mengurangi gerakan.
- Tiga tema warna: Malam Zamrud, Linen Hangat, dan Limau Modern.
- Tombol **Kilau**, **Edit** (ubah teks untuk sementara di browser), **Salin** teks ucapan, dan layar penuh di browser yang mendukungnya.

## File

| File | Kegunaan |
|---|---|
| `index.html` | Seluruh halaman. Gaya, font, ilustrasi, favicon, dan audio tertanam di dalamnya. |
| `preview.jpg` | Gambar pratinjau saat link dibagikan di WhatsApp atau Telegram. |

Halaman ini tidak memakai library atau proses build. Untuk melihatnya secara lokal, unduh `index.html` lalu buka di browser.

## Mengubah ucapan

1. Ubah teks di dalam `<main>` pada `index.html`, serta nilai `DEFAULTS` di bagian `<script>` (dipakai tombol **Reset Awal**).
2. Jika nama atau judulnya berubah, sesuaikan juga `<title>`, `description`, dan tag `og:` di bagian `<head>`.
3. Tulisan pada `preview.jpg` adalah bagian dari gambar, jadi gambarnya perlu diganti terpisah. Pertahankan nama filenya dan ukuran 1200 × 630.
4. Simpan ke branch `main`. GitHub Pages menerbitkan perubahannya secara otomatis.
