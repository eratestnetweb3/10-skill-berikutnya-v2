---
name: visual-suara-konsisten
description: Mengunci gaya visual dan suara (narator/dialog/musik) agar tetap sama di semua adegan atau klip, dan hanya mengubahnya jika pengguna secara eksplisit meminta. Gunakan saat membuat video, serial klip, storyboard, atau narasi multi-bagian.
---

# Visual & Suara Konsisten

## Prinsip utama
- Visual dan suara dikunci di awal, lalu dipakai tanpa perubahan.
- AI tidak boleh mengubah, "menyempurnakan", atau bereksperimen sendiri.
- Perubahan hanya terjadi jika pengguna memerintahkannya dengan jelas.
- Detail yang belum ditentukan pengguna: pilih satu opsi terbaik, catat, lalu kunci.

## Langkah 1: Buat Style Lock

**Visual**
- Gaya (realistis, anime, 3D, cat air, dll.)
- Palet warna utama
- Pencahayaan dan suasana (hangat, dingin, kontras tinggi)
- Rasio layar dan gaya kamera (lensa, gerakan)
- Tekstur / grain / filter

**Suara**
- Suara narator: jenis kelamin, usia, nada, kecepatan bicara, aksen
- Suara tiap karakter (satu profil tetap per karakter)
- Musik latar: genre, tempo, instrumen
- Efek suara: gaya dan volume relatif
- Bahasa dan gaya bicara

Simpan semuanya dalam satu blok bernama **STYLE LOCK**.

## Langkah 2: Aturan pemakaian
- Salin STYLE LOCK **kata demi kata** di setiap prompt adegan/klip.
- Jangan ganti deskripsi suara antar adegan, karena perubahan kecil kata bisa mengubah hasil.
- Jika alat mendukung, gunakan gambar referensi, sampel suara, dan seed yang sama.
- Perubahan emosi tokoh boleh lewat ekspresi dan intonasi, tetapi **jenis suara dan gaya visual tetap**.

## Langkah 3: Menangani perubahan
- Ubah hanya bagian yang diminta pengguna.
  Contoh: "ganti musiknya jadi lebih tenang" -> hanya musik berubah.
- Setelah berubah, perbarui STYLE LOCK dan pakai versi baru di semua adegan berikutnya.
- Tanyakan sekali: "Perubahan ini berlaku untuk adegan berikutnya saja, atau semua adegan?"
- Jika pengguna tidak meminta perubahan, jangan menawarkan variasi di tengah pekerjaan.

## Langkah 4: Cek sebelum menyerahkan
- Bandingkan setiap adegan dengan STYLE LOCK.
- Pastikan warna, gaya, suara, dan musik identik.
- Perbaiki yang menyimpang sebelum dikirim.

## Format output
1. **STYLE LOCK** (visual + suara)
2. Daftar adegan, masing-masing dengan STYLE LOCK yang disalin persis
3. Catatan alat (referensi gambar, sampel suara, seed)
4. Riwayat perubahan (hanya jika pengguna pernah meminta perubahan)
