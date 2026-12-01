---
name: video-karakter-konsisten
description: Membuat prompt video per adegan dengan karakter yang tetap sama persis seperti deskripsi pengguna. Gunakan saat pengguna meminta video, storyboard, atau serangkaian klip dengan karakter yang sama.
---

# Video Karakter Konsisten

## Langkah 1: Kunci karakter (Character Sheet)
Sebelum membuat adegan, tulis satu blok deskripsi karakter dari permintaan pengguna:
- Nama / peran
- Usia, bentuk wajah, warna kulit
- Rambut (warna, panjang, gaya)
- Mata, ciri khas (tahi lalat, kacamata, bekas luka)
- Pakaian & aksesori tetap
- Gaya visual (realistis, anime, 3D, dll.)

Jika ada detail yang belum jelas, tanyakan sebelum lanjut. Jangan mengarang detail baru.

## Langkah 2: Aturan konsistensi
- Salin blok karakter **kata demi kata** di awal setiap prompt adegan.
- Jangan mengubah pakaian, rambut, atau ciri fisik kecuali pengguna meminta.
- Pertahankan gaya visual, pencahayaan, dan palet warna yang sama.
- Jika alat video mendukung gambar referensi, minta pengguna mengunggah satu gambar acuan dan gunakan di setiap klip.
- Gunakan seed yang sama bila tersedia.

## Aturan Universal — berlaku untuk SETIAP pembuatan animasi / cerita / film (aturan user 2026-11-27)
Aturan ini bukan hanya untuk satu proyek — terapkan di semua animasi, cerita, dan film yang dibuat untuk pengguna ini, kecuali pengguna sendiri yang mengubahnya:

1. **Identity block — kata per kata, di setiap video berikutnya.** Pakai blok identitas dari character sheet yang berlaku, sama persis kata per kata, sebagai referensi di awal setiap prompt adegan. Jangan diparafrase, jangan disingkat, jangan diubah urutannya.
   - Untuk Alya & Cindy, bloknya adalah:
   > "Alya, 10-year-old thin girl, long straight black hair, red round glasses, lavender long-sleeve top, light blue skirt; Cindy, 8-year-old chubby girl, shoulder-length brown hair with straight bangs, pink top, yellow overall dress, brown shoes, no hair clip. 3D children's cartoon, Pixar-like, smooth soft shading, big expressive brown eyes, bright morning palette light blue #A8D8EA and light green #B5E48C, warm key light from upper left, soft shadows, 50mm eye-level camera, portrait 9:16."
   - Gambar acuan kanonik: character sheet lengkap Alya & Cindy (depan, samping, belakang + 3 ekspresi) — pakai gambar itu sebagai referensi di setiap klip.
2. **Negative prompt — selalu tambahkan di setiap prompt adegan:**
   > "no costume changes, no different glasses colour, no distorted faces, no extra fingers"
3. **Aturan keras:** Jangan ubah wajah, rambut, baju, warna, dan proporsi karakter di scene mana pun. Hanya aksi, latar, sudut kamera, dan ekspresi yang boleh berubah.
4. Karakter harus tetap seperti foto / character sheet — BUKAN model kartun procedural yang disederhanakan.

## Langkah 3: Susun adegan
Untuk setiap adegan, tulis:
1. [Blok karakter] (disalin persis)
2. Aksi & ekspresi
3. Lokasi & waktu
4. Sudut kamera & gerakan
5. Durasi (3-8 detik per klip)

## Langkah 4: Cek ulang
Sebelum menyerahkan hasil, pastikan karakter di semua adegan identik dengan Character Sheet. Perbaiki yang menyimpang.

## Format output
- Character Sheet
- Daftar adegan bernomor, masing-masing berisi prompt lengkap
- Catatan alat (referensi gambar, seed) bila relevan.
