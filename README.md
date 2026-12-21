# LUGHAТUNA

Aplikasi belajar Bahasa Arab Fusha, dengan antarmuka Bahasa Indonesia.

## Status
Prototipe web (HTML satu file). Belum berupa aplikasi Android.

## Menjalankan
Buka `index.html` di browser, atau aktifkan GitHub Pages (lihat di bawah).

## Struktur
- `index.html`: prototipe lengkap (materi, kuis, XP, progres).
- `README.md`: dokumen ini.

## Menambah materi
Data materi ada di bagian `DATA MATERI` di dalam `index.html`. Tambahkan unit baru
ke array `UNITS` dengan format yang sama seperti unit yang sudah ada.

## GitHub Pages
Settings > Pages > Source: Deploy from a branch > branch `main`, folder `/ (root)`.

## Catatan
- Progres di versi ini disimpan di browser perangkat (localStorage).
- Suara memakai suara bawaan perangkat. Untuk suara Arab yang konsisten, lihat rencana server TTS.
- Materi harus diperiksa pengajar Bahasa Arab sebelum dipakai untuk belajar serius.
