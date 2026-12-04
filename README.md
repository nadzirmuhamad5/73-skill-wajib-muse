# Kantor Skills — 13 Skill Custom

Kumpulan 13 skill custom buat agen Kantor Virtual (kantor.clipfloww.com).
Dipakai bareng 57 skill sistem bawaan + 3 skill video AI yang sudah terpasang
terpisah — total **73 skill** (aturan §0g Buku Panduan: semua wajib terpasang).

## Cara pasang

```bash
git clone https://github.com/nadzirmuhamad5/kantor-skills-13.git /tmp/kantor-skills-13
cp -r /tmp/kantor-skills-13/* ~/workspace/custom-skills/
```

Lalu verifikasi tiap skill ketemu di pencarian skill. Pasang satu-satu,
periksa isi tiap skill dulu sebelum dipakai (jangan langsung percaya buta).

## Daftar 13 skill

| # | Skill | Keterangan |
|---|-------|------------|
| 1 | ponytail | Coding minimal, level ULTRA wajib. Asli dari [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT). |
| 2 | cartoon-3d-short | Bikin short kartun 3D vertikal, karakter 2D di dunia 3D. |
| 3 | chrome-devtools | Debug dan otomasi browser pakai Chrome DevTools. |
| 4 | exact_output_format | Patuhi format output persis seperti yang diminta (misal JSON saja, tanpa prosa). |
| 5 | gsap | Animasi elemen HTML/DOM pakai GSAP timeline. |
| 6 | hyperframes | Bikin, edit, animasi, dan render video dari HTML. |
| 7 | hyperframes-cli | Perintah CLI buat HyperFrames (scaffold, cek frame, render, dsb). |
| 8 | impeccable | Desain, audit, dan poles antarmuka (UI/UX). |
| 9 | openverse | Cari gambar dan audio berlisensi bebas (B-roll, thumbnail, musik). |
| 10 | piper | Text-to-speech offline pakai Piper, fallback narasi kalau edge-tts gagal. |
| 11 | remotion-best-practices | Panduan resmi Remotion buat bikin proyek Remotion. |
| 12 | remotion-new-markup | Tulis dan refactor markup Remotion yang bisa diedit. |
| 13 | verify_rendered_video | Cek video hasil render lawan referensi dan brief (frame dan audio) sebelum klaim beres. |

## Yang TIDAK ada di repo ini

3 skill custom video AI (sudah terpasang terpisah, jangan dipasang dobel):

- muse-video-prompt-skill — prompt film 6 bagian + stitching + verifikasi frame.
- animated-short-film — film animasi end-to-end.
- muse-video — film crew virtual 6 peran + 38 kasus.

13 (repo ini) + 3 (video AI) = 16 skill custom. 16 + 57 skill sistem = **73 total**.
