---
name: suara-konsisten-video-ai
description: Menjaga suara karakter, narasi, musik, dan efek suara tetap konsisten sepanjang video yang dibuat dengan AI. Gunakan skill ini setiap kali pengguna membuat video dengan dialog atau narasi, meminta suara karakter yang sama di beberapa adegan, ingin memilih atau mengatur suara untuk video AI, menambahkan musik latar atau efek suara, atau menyinkronkan audio dengan gerakan karakter, bahkan jika pengguna tidak secara eksplisit menyebut kata "suara".
---

# Suara Konsisten untuk Video AI

Skill ini membantu menjaga suara tetap sama di seluruh video, dari adegan pertama sampai terakhir. Suara hanya berubah jika pengguna memintanya.

## Prinsip utama

1. **Satu karakter, satu profil suara.** Setiap karakter punya profil suara tetap yang dicatat sekali dan dipakai ulang di semua adegan.
2. **Profil suara harus tertulis.** Simpan atribut berikut agar bisa diulang:
   - Jenis kelamin dan perkiraan usia suara
   - Nada dasar (rendah, sedang, tinggi) dan timbre (hangat, serak, jernih, berat)
   - Tempo bicara (lambat, normal, cepat) dan jeda antarkalimat
   - Aksen atau dialek, jika ada
   - Emosi dasar karakter (tenang, ceria, tegas, dan sebagainya)
3. **Gunakan referensi suara yang sama.** Jika platform mendukung voice cloning atau pemilihan suara yang disimpan, pakai ID suara yang sama untuk setiap adegan karakter itu.
4. **Jangan ganti suara di tengah produksi** kecuali pengguna memintanya secara eksplisit.

## Alur kerja

### 1. Kumpulkan informasi suara

Tanyakan hal berikut jika belum jelas. Pertanyaan boleh digabung dalam satu pesan agar tidak merepotkan:

- Siapa saja yang bersuara dalam video (karakter, narator, atau keduanya)?
- Apakah pengguna sudah punya suara tertentu atau ingin AI yang memilih?
- Bahasa apa yang dipakai, dan apakah perlu terjemahan?
- Apakah ada musik latar, efek suara, atau keduanya?

Jika pengguna hanya memberi ide singkat, pilih profil suara yang paling cocok dengan karakter dan tuliskan pilihan itu agar pengguna bisa mengoreksinya.

### 2. Buat kartu suara

Untuk setiap karakter atau narator, buat kartu seperti ini sebelum produksi dimulai:

```
Nama: [nama karakter]
Peran: [protagonis, antagonis, narator, dan sebagainya]
Jenis suara: [pria/wanita/anak/lansia/netral]
Nada dan timbre: [contoh: rendah, hangat, sedikit serak]
Tempo: [contoh: sedang, cenderung lambat]
Emosi dasar: [contoh: tenang dan percaya diri]
Aksen atau dialek: [jika ada]
ID suara platform: [jika sudah ada]
```

Tampilkan kartu ke pengguna untuk disetujui sebelum adegan pertama dibuat.

### 3. Tulis dialog dengan petunjuk suara

Setiap baris dialog ditulis dengan format yang jelas:

```
[Karakter] (emosi, tempo): "Teks dialog."
```

Contoh:

```
Rina (tenang, lambat): "Aku sudah menunggu lama."
Budi (cemas, cepat): "Maaf, aku terlambat!"
```

Petunjuk emosi hanya dipakai untuk satu baris. Nada dasar tetap mengikuti kartu suara.

### 4. Hasilkan audio

- Buat audio per karakter, bukan per video, agar mudah diganti jika ada revisi.
- Gunakan parameter suara yang sama untuk setiap baris dari karakter yang sama.
- Simpan setiap file audio dengan nama yang jelas, misalnya `adegan03_rina_01.wav`.
- Jika platform menyediakan pengaturan stabilitas atau kemiripan suara, gunakan nilai yang tinggi untuk menjaga konsistensi.

### 5. Musik latar dan efek suara

- Tentukan satu gaya musik untuk seluruh video (misalnya piano tenang, orkestra dramatis, atau elektronik ringan) dan pertahankan.
- Atur volume agar dialog selalu terdengar jelas. Musik latar biasanya berada di bawah dialog.
- Efek suara dipilih sesuai aksi di layar. Catat efek yang dipakai untuk setiap adegan agar bisa diulang.

### 6. Sinkronisasi dengan video

- Jika karakter berbicara di layar, gunakan fitur lip sync atau alat yang mendukungnya.
- Sesuaikan durasi klip video dengan durasi audio. Jika audio lebih panjang, perpanjang shot atau potong dialog.
- Periksa bahwa tidak ada jeda yang canggung di antara dialog dari karakter yang berbeda.

### 7. Pemeriksaan akhir

Sebelum menyerahkan hasil, periksa:

- [ ] Setiap karakter memakai ID atau parameter suara yang sama di semua adegan
- [ ] Tempo dan nada tidak berubah tanpa alasan dalam cerita
- [ ] Volume dialog, musik, dan efek suara seimbang
- [ ] Audio sinkron dengan gerakan bibir dan durasi shot
- [ ] Tidak ada audio yang terpotong atau tumpang tindih

## Batasan

- Jangan meniru suara orang sungguhan, termasuk tokoh publik, tanpa izin yang jelas dari pemilik suara. Jika pengguna meminta itu, jelaskan batasannya dan tawarkan suara sintetis yang berbeda.
- Jangan membuat konten yang menyesatkan dengan suara yang menyerupai orang tertentu.
- Jika alat suara yang tersedia tidak mendukung fitur tertentu, beri tahu pengguna dan sarankan solusi alternatif.

## Catatan untuk pengguna

Claude tidak memiliki suara yang bisa diekspor atau dipakai di video pengguna. Untuk suara AI, pengguna perlu memakai layanan text-to-speech atau voice cloning, misalnya ElevenLabs atau layanan sejenis. Skill ini membantu mengatur profil dan alur kerja suara, sedangkan pembuatan audio dilakukan di layanan tersebut.
