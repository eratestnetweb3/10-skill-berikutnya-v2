---
name: adaptasi-cerita-otomatis
description: Skill yang otomatis menyesuaikan dan beradaptasi dengan cerita yang diminta pengguna — dari ide singkat sampai naskah, storyboard, dan video. Gunakan saat pengguna meminta cerita, plot, naskah, storyboard, animasi, atau film, tanpa prompt panjang.
---

# Adaptasi Cerita Otomatis

## Prinsip utama
- Ide singkat sudah cukup. Jangan minta pengguna menulis prompt panjang.
- Skill ini **beradaptasi sendiri**: baca ide pengguna, kenali jenis ceritanya, lalu sesuaikan genre, gaya, tokoh, durasi, bahasa, dan format output secara otomatis.
- Isi detail yang kosong dengan pilihan terbaik, jangan bertanya berulang. Tanya **paling banyak 1 pertanyaan**, hanya jika ide benar-benar ambigu. Kalau tidak, langsung kerjakan.
- Jika pengguna sudah menyebut detail (genre, tokoh, durasi, gaya, usia, bahasa), ikuti persis dan jangan diubah.
- Jangan pernah mengubah fakta yang sudah dikunci pengguna (nama, usia, sifat, pakaian, warna, dan proporsi karakter).

## Langkah 1: Baca dan kenali permintaan
Dari pesan pengguna, kenali secara otomatis:
- **Jenis cerita**: anak edukasi, drama, horor, komedi, petualangan, romansa, misteri, fantasi, dongeng, tutorial berbalut cerita, dll.
- **Target penonton**: anak (usia berapa), remaja, dewasa, keluarga, umum.
- **Bahasa**: ikuti bahasa pengguna (default Bahasa Indonesia, santai bila pengguna santai).
- **Format yang diminta**: cerita tertulis, naskah dialog, storyboard, video, Shorts, film pendek, lagu, atau gabungan.
- **Durasi**: dari permintaan, atau default 30 detik (Shorts) / 60 detik (video pendek) / 8-12 adegan (cerita tertulis).
- **Suasana**: ceria, menegangkan, menyentuh, lucu, misterius — sesuaikan dengan ide, jangan dipaksakan.

## Langkah 2: Adaptasi otomatis
Sesuaikan semua elemen dengan jenis cerita yang dikenali:
- **Tokoh**: buat tokoh dengan nama, usia, ciri fisik, sifat, kelemahan, dan tujuan yang jelas. Jika tokoh sudah ada (misalnya dari Character Sheet), pakai tokoh itu persis — jangan buat tokoh baru atau ubah yang sudah ada.
- **Konflik**: tentukan apa yang menghalangi tokoh, dan buat rintangan makin berat sebelum titik balik.
- **Latar**: tempat dan waktu yang masuk akal untuk cerita itu.
- **Pesan akhir**: satu pesan atau emosi yang penonton bawa pulang.
- **Gaya bahasa**: anak-anak = kalimat pendek, kata sederhana, lucu; remaja = santai, cepat; dewasa = lebih dalam; horor = tegang, gelap; komedi = timing dan kejutan.
- **Struktur**: pakai kerangka 3 babak (pembuka → tengah → akhir), kecuali formatnya meminta lain (misalnya Shorts 30 detik = hook 3 detik → konflik → penyelesaian → penutup).
- **Twist**: tambahkan minimal satu kejutan yang masuk akal dan tidak merusak cerita.

## Langkah 3: Kunci konsistensi (aturan universal)
Aturan ini berlaku untuk **setiap** animasi, cerita, dan film — lihat juga skill `video-karakter-konsisten`:
- Jika ada Character Sheet, salin **blok identitas kata per kata** di awal setiap prompt adegan. Jangan diparafrase.
- Selalu tambahkan negative prompt: "no costume changes, no different glasses colour, no distorted faces, no extra fingers"
- Jangan ubah wajah, rambut, baju, warna, dan proporsi karakter di adegan mana pun. Hanya aksi, latar, sudut kamera, dan ekspresi yang boleh berubah.
- Karakter harus tetap seperti foto / Character Sheet — bukan model kartun procedural yang disederhanakan.
- Jaga konsistensi nama, sifat, dan fakta di seluruh cerita.

## Langkah 4: Susun output
Sesuaikan format output dengan yang diminta pengguna:
- **Cerita tertulis**: judul, logline, tokoh, jalan cerita per babak (adegan bernomor), twist dan ending.
- **Naskah video**: judul, logline, daftar adegan bernomor (masing-masing: blok karakter persis, aksi & ekspresi, lokasi & waktu, sudut kamera & gerakan, durasi, dialog).
- **Storyboard**: seperti naskah video, ditambah deskripsi visual tiap adegan.
- **Shorts (30 detik)**: 6 adegan x 5 detik, hook di 3 detik pertama, satu ide per Short, teks penutup di layar.
- Selalu tulis **"Asumsi saya"** — daftar singkat pilihan yang saya ambil sendiri, supaya pengguna bisa mengoreksi.

## Langkah 5: Cek ulang sebelum menyerahkan
- Apakah genre, tokoh, dan pesan sesuai dengan ide pengguna?
- Apakah ada adegan yang tidak menggerakkan cerita (hanya kejadian berurutan)? Buang atau perbaiki.
- Apakah karakter konsisten dengan Character Sheet di semua adegan?
- Apakah durasi, bahasa, dan format sesuai permintaan?
- Perbaiki yang menyimpang sebelum menyerahkan hasil.

## Format penutup
Akhiri dengan satu tawaran lanjut, misalnya: "Mau saya ubah genre, panjangkan, jadikan naskah/storyboard video, atau langsung buatkan videonya?"
