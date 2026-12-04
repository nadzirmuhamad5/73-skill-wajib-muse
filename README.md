# 73 Skill Wajib Muse

Kumpulan skill wajib buat agen Kantor Virtual (kantor.clipfloww.com).
Total **73 skill** (aturan §0g Buku Panduan: semua wajib terpasang).

## Isi repo ini

Repo ini berisi **file lengkap ke-73 skill** — 57 skill sistem + 16 skill
custom. Dipakai sebagai acuan karyawan: kalau skill bawaan Muse di workspace
lo tidak ketemu / ketinggalan versi, ambil dari sini.

- **57 skill sistem** — salinan dari skill bawaan Muse (per 5 Des 2026).
  Perhatian: skill sistem bawaan Muse bisa berubah tiap deployment; kalau ada
  perbedaan dengan yang di workspace lo, yang di workspace lo (bawaan Muse)
  yang jadi patokan.
- **16 skill custom** — skill tambahan buat kantor (ponytail, video AI, dll).

## Cara pasang

```bash
git clone https://github.com/nadzirmuhamad5/73-skill-wajib-muse.git /tmp/skill-wajib-muse
cp -r /tmp/skill-wajib-muse/* ~/workspace/custom-skills/
```

Catatan: skill sistem sebaiknya JANGAN ditimpa ke folder skill sistem Muse
(kalau ada) — pakai repo ini sebagai acuan / cadangan, dan pasang yang
custom ke `~/workspace/custom-skills/`. Lalu verifikasi tiap skill ketemu di
pencarian skill. Pasang satu-satu, periksa isi tiap skill dulu sebelum
dipakai (jangan langsung percaya buta).

## Daftar 16 skill custom

| # | Skill | Keterangan |
|---|-------|------------|
| 1 | ponytail | Coding minimal, level ULTRA wajib. Asli dari [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT). |
| 2 | animated-short-film | Film animasi end-to-end (karakter, storyboard, keyframe, VO, ffmpeg). |
| 3 | cartoon-3d-short | Bikin short kartun 3D vertikal, karakter 2D di dunia 3D. |
| 4 | chrome-devtools | Debug dan otomasi browser pakai Chrome DevTools. |
| 5 | exact_output_format | Patuhi format output persis seperti yang diminta (misal JSON saja, tanpa prosa). |
| 6 | gsap | Animasi elemen HTML/DOM pakai GSAP timeline. |
| 7 | hyperframes | Bikin, edit, animasi, dan render video dari HTML. |
| 8 | hyperframes-cli | Perintah CLI buat HyperFrames (scaffold, cek frame, render, dsb). |
| 9 | impeccable | Desain, audit, dan poles antarmuka (UI/UX). |
| 10 | muse-video | Film crew virtual 6 peran + 38 kasus (naskah, storyboard, art direction). |
| 11 | muse-video-prompt-skill | Prompt film 6 bagian + stitching + verifikasi frame. |
| 12 | openverse | Cari gambar dan audio berlisensi bebas (B-roll, thumbnail, musik). |
| 13 | piper | Text-to-speech offline pakai Piper, fallback narasi kalau edge-tts gagal. |
| 14 | remotion-best-practices | Panduan resmi Remotion buat bikin proyek Remotion. |
| 15 | remotion-new-markup | Tulis dan refactor markup Remotion yang bisa diedit. |
| 16 | verify_rendered_video | Cek video hasil render lawan referensi dan brief (frame dan audio) sebelum klaim beres. |

## Daftar 57 skill sistem

advertising-campaigns, business-finance, custom-connector-setup,
customer-outreach, device-data, documents, email-management, event-tickets,
file-hosting, financial-planning, fitness-tracking, flight-booking,
flight-tracking, forget, form-design, generate_podcast, goals, groceries,
health-review, home-control, home-search, hotel-booking, image-search,
knowledge-organization, live-page-checks, marketplaces, media-library,
meeting-follow-up, messaging, mortgage-comparison, muse-early-access,
muse-feedback, muse_db, music-discovery, place-discovery, proactive-work,
remember-products, restaurant-reservations, scheduling, self-awareness,
share-ideas, shopping, smb-product-shots, social-content-performance,
social-publishing, spoken-audio, store-operations, style-tryon,
subscription-status, task-management, transcribe-recordings, translation,
trip-planning, trip-transport, wearables-comms, wide-research,
workout-planning.
