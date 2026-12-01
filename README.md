# 10 Skill AI Berikutnya — Bikin Video

Sepuluh skill AI berikutnya dari seri **Berbagi Skill AI** oleh eratestnet — batch ke-2. Semuanya soal bikin video: dari generate klip, menjaga karakter dan suara tetap konsisten, sampai storyboard dan talking head. Semuanya bisa langsung kamu coba.

> Video pembahasannya: seri tutorial eratestnet "Berbagi Skill AI" (Episode 1, Episode 4, dan Episode 5).

## Daftar skill

| No | Skill | Isinya | Satu contoh konkret |
|----|-------|--------|---------------------|
| 1 | `ai-video-gen` | Bikin video lengkap dari teks: gambar (DALL-E, Stable Diffusion, Flux), video (LumaAI, Runway, Replicate), voice-over (OpenAI TTS, ElevenLabs), lalu dirakit dengan FFmpeg. | Tulis "pantai saat senja", jadilah klip 5 detik lengkap dengan voice-over. |
| 2 | `video-generation` | Generate video AI dari teks atau gambar lewat z-ai-web-dev-sdk (Veo 3.1 dan model lainnya), dengan task async: kirim, pantau status, unduh hasilnya. | Generate klip produk pakai Veo 3.1 lewat satu perintah CLI. |
| 3 | `agnes-video` | Bikin video AI gratis dengan Agnes Video: text-to-video, image-to-video, keyframes, presenter digital, baca puisi, sampai naskah jadi video — tanpa langganan dan tanpa kredit. | Bikin video puisi dari teks, gratis, tanpa langganan dan tanpa kredit. |
| 4 | `veo3-video-gen` | Generate dan sambung klip pendek dengan Google Veo 3.x lewat Gemini API (google-genai): generate, pantau, unduh MP4, lalu stitch beberapa segmen jadi satu klip. | Generate 3 segmen iklan Veo 3 lalu sambung jadi satu klip. |
| 5 | `adaptasi-cerita-otomatis` | Dari ide singkat langsung jadi cerita yang matang: baca ide pengguna, kenali jenis ceritanya, lalu sesuaikan genre, gaya, tokoh, durasi, bahasa, dan format output — sampai naskah, storyboard, dan video. | Cerita yang sama diubah jadi naskah, storyboard, lalu video. |
| 6 | `video-karakter-konsisten` | Bikin prompt video per adegan dengan karakter yang tetap sama persis: kunci dulu character sheet-nya (wajah, rambut, pakaian, gaya visual), lalu pakai di semua adegan. | Alya tetap sama persis wajahnya di 30 adegan berbeda. |
| 7 | `storyboard-creation` | Storyboard film dan video: jenis shot, sudut kamera, gerakan kamera, aturan 180 derajat, dan format anotasi — lengkap dengan shot list. | Shot list lengkap dengan jenis kamera dan aturan 180 derajat. |
| 8 | `suara-konsisten-video-ai` | Menjaga suara karakter, narasi, musik, dan efek suara tetap konsisten di semua adegan: satu karakter, satu profil suara tertulis, dipakai ulang di semua episode. | Kartu suara Alya: satu suara, dipakai di semua episode. |
| 9 | `talking-head-production` | Video talking head dengan avatar AI, lip-sync, dan voice-over (P-Video-Avatar, OmniHuman, PixVerse, Fabric) — untuk video presenter, kursus, dan konten media sosial. | Avatar presenter menjelaskan produk dengan lip-sync. |
| 10 | `visual-suara-konsisten` | Mengunci gaya visual dan suara (narator/dialog/musik) sekali di awal, lalu dipakai tanpa perubahan di semua adegan atau klip — hanya diubah kalau pengguna memintanya. | Gaya visual + suara dikunci sekali, dipakai di semua klip. |

## Cara pakai

1. Unduh atau clone repo ini.
2. Salin folder skill yang kamu butuhkan ke direktori skill AI-agent kamu (misalnya `~/.claude/skills/` untuk Claude Code).
3. Ikuti instruksi di `SKILL.md` masing-masing skill.

## Catatan penting — baca dulu sebelum pakai

Beberapa skill di sini **tidak bisa langsung jalan begitu saja** — ada yang butuh CLI, akun, atau kredit vendor. Baca `SKILL.md`-nya dulu sebelum dipakai:

- `video-generation` memakai z-ai-web-dev-sdk dan butuh API key vendor.
- `veo3-video-gen` memakai Gemini API (Google) dan butuh API key + kuota/penagihan Google.
- `ai-video-gen` memakai layanan seperti DALL-E, Replicate, LumaAI, Runway, dan ElevenLabs — sebagian besar berbayar atau butuh API key.
- `storyboard-creation` dan `talking-head-production` memakai inference.sh CLI (`belt`) — instal dulu lewat `npx skills add belt-sh/cli`.
- `agnes-video` gratis dan open source (MIT), tapi tetap butuh satu API key gratis Agnes dan service-nya jalan lokal.
- `adaptasi-cerita-otomatis`, `video-karakter-konsisten`, `suara-konsisten-video-ai`, dan `visual-suara-konsisten` adalah skill panduan/prompt — tidak butuh akun atau kredit khusus, tinggal ikuti langkahnya.

Harga dan syarat tiap vendor bisa berubah — yang tertulis di `SKILL.md` adalah acuan saat skill ini dikumpulkan.

## Seri Berbagi Skill AI

Repo ini bagian dari seri tutorial eratestnet yang membahas semua skill AI satu per satu.

- Batch sebelumnya (10 skill pertama): [10-Skill-Ai-new](https://github.com/eratestnetweb3/10-Skill-Ai-new)
- Semua 57 skill bisa dicari di [Ruang Tool AI](https://muse.ai/s/ruang-tool-ai-zxd6xrth5xj637/hhDjW_1LWFsfHUH4QC_qal643KIGAbIbRTKQAAfKJ14)

## Catatan

Skill-skill di sini dikumpulkan dari berbagai sumber (termasuk inference.sh, z-ai, Agnes Video, dan kontributor komunitas) untuk dipakai bersama AI-agent. Periksa lisensi masing-masing skill sebelum dipakai untuk keperluan komersial.
