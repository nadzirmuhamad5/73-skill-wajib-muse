---
name: openverse
description: Search freely licensed images and audio from Openverse (api.openverse.org) without an API key — for B-roll, thumbnails, backgrounds, and music/SFX in videos. Use when a video needs a stock photo, illustration, or sound that is free to reuse, with the right license and attribution.
---

# Openverse — gambar & audio bebas lisensi, tanpa API key

Openverse (oleh WordPress) mengindeks 800+ juta karya berlisensi Creative Commons
dari Flickr, Freesound, dan lain-lain. **Tidak perlu API key** untuk search
(tanpa key ada rate limit anonim: 20 req/menit, 200 req/hari — cukup untuk
pemakaian biasa). Selalu cantumkan atribusi dari field `attribution` hasil API.

## Cari gambar

```
GET https://api.openverse.org/v1/images/?q=<kata kunci>&page_size=10
```

Contoh terverifikasi (28 Nov 2026, HTTP 200):

```
curl "https://api.openverse.org/v1/images/?q=cat&page_size=2"
→ {"result_count": 240, "page_count": 120, "page_size": 2, "results": [
  {"id": "de42d499-d660-47b4-b203-28d5589c31d2",
   "title": "Cat bliss",
   "url": "https://live.staticflickr.com/2706/5840168826_486f364c6c_b.jpg",
   "creator": "@Doug88888", "license": "by-nc-sa", "license_version": "2.0",
   "provider": "flickr", "width": 1024, "height": 819,
   "attribution": "\"Cat bliss\" by @Doug88888 is licensed under CC BY-NC-SA 2.0. ...",
   "thumbnail": "https://api.openverse.org/v1/images/de42d499.../thumb/",
   "foreign_landing_url": "https://www.flickr.com/photos/29468339@N02/5840168826"}]}
```

## Cari audio (musik & SFX)

```
GET https://api.openverse.org/v1/audio/?q=<kata kunci>&page_size=10
```

Contoh terverifikasi (28 Nov 2026, HTTP 200):

```
curl "https://api.openverse.org/v1/audio/?q=rain&page_size=1&license=by&license_type=commercial"
→ result_count: 240
  title: "Rain, Moderate, C.wav", license: by
  url: https://cdn.freesound.org/previews/401/401275_5121236-hq.mp3
  foreign: https://freesound.org/people/InspectorJ/sounds/401275
```

## Parameter penting

| Parameter | Contoh | Keterangan |
| --- | --- | --- |
| `q` | `q=sunset beach` | Kata kunci (wajib) |
| `license` | `license=by` | `by`, `by-sa`, `by-nc`, `by-nc-sa`, `by-nd`, `by-nc-nd`, `cc0`, `pdm`. Bisa koma: `license=by,cc0` |
| `license_type` | `license_type=commercial` | `commercial` (boleh dipakai komersial), `modification` (boleh diubah), atau keduanya: `commercial,modification` |
| `page_size` | `page_size=10` | 1–500, default 20 |
| `page` | `page=2` | Halaman berikut |
| `size` (images) | `size=large` | `small`, `medium`, `large` |
| `extension` | `extension=jpg` | `jpg`, `png`, `gif` (images); `mp3`, `ogg`, `flac` (audio) |
| `duration` (audio) | `duration=short` | `short` (<30 dtk), `medium`, `long` |
| `category` (images) | `category=photograph` | `photograph`, `illustration`, `digitized_artwork` |

**Untuk Viralin (konten komersial):** selalu pakai `license_type=commercial`
dan sebaiknya `license=by,by-sa,cc0,pdm` (hindari `*-nc` / `*-nd`).

## Download

- Field `url` = file langsung (gambar/audio) — download dengan `curl -L -o file.ext "<url>"`.
- Field `thumbnail` = pratinjau kecil (hanya images).
- Field `foreign_landing_url` = halaman sumber (Flickr/Freesound) untuk cek lisensi.
- Simpan atribusi (`attribution`) bersama file untuk kredit di deskripsi video.

## Batas

- Tanpa key: 20 request/menit, 200/hari per IP. Kalau kena 429, tunggu 1 menit.
- API tidak butuh registrasi; jangan kirim API key apa pun.
