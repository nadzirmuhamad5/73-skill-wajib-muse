---
name: piper
description: Offline neural text-to-speech with Piper — a fallback narrator for Viralin when edge-tts is blocked or unavailable. Install the binary, pick a voice model, synthesize WAV from text.
---

# Piper TTS

Piper is a fast, local, neural text-to-speech system (ONNX-based, fully
offline). Use it as the fallback narrator for Viralin when edge-tts is
blocked, slow, or unavailable. It has no API key, no network call, and no
per-character cost.

## Install

Binary releases: https://github.com/OHF-Voice/piper/releases

Easiest install on Linux — the `piper-tts` Python package (verified working
on this VM, 4 Dec 2026):

```bash
python3 -m venv ~/workspace/tools/piper/venv
~/workspace/tools/piper/venv/bin/pip install piper-tts
```

Voice models (`.onnx` + `.onnx.json` config) come from HuggingFace
`rhasspy/piper-voices`. The only Indonesian voice in the repo (verified
4 Dec 2026) is `id_ID-news_tts-medium` (63 MB), a news-reader voice:

```bash
cd ~/workspace/tools/piper
curl -sL -o id_ID-news_tts-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/id/id_ID/news_tts/medium/id_ID-news_tts-medium.onnx"
curl -sL -o id_ID-news_tts-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/id/id_ID/news_tts/medium/id_ID-news_tts-medium.onnx.json"
```

## Synthesize

```bash
echo "Halo, ini narasi Catatan Remy." | \
  ~/workspace/tools/piper/venv/bin/python -m piper \
  --model ~/workspace/tools/piper/id_ID-news_tts-medium.onnx \
  --output_file narasi.wav
```

Options that matter:

- `--model <file.onnx>` — the voice model (required).
- `--output_file <file.wav>` — where the WAV goes.
- `--length-scale 0.9` — faster speech (< 1.0); `1.1` — slower.
- `--noise-scale 0.667` and `--noise-w-scale 0.8` — defaults; lower noise
  scale sounds flatter, higher sounds more expressive.
- `--speaker <id>` — only for multi-speaker models.
- `--sentence-silence 0.2` — pause between sentences, in seconds.

Piper reads text from stdin, one sentence per line is fine. Keep lines short
(under ~200 chars) for stable prosody.

## Rules

- Prefer edge-tts for Catatan Remy narration (better prosody for long
  Indonesian scripts). Use Piper only as the offline fallback.
- Always verify the WAV exists and has audio (check duration with ffprobe)
  before handing it to a render.
- Voice quality tiers: `low` (fast, robotic), `medium` (good balance),
  `high` (best, slower). Medium is the default pick.
- Do not commit `.onnx` voice files to the Viralin repo — they are large.
  Keep them in a shared models directory on the VPS.
- Piper output is plain WAV (22050 Hz mono). Convert to the render's
  expected format with ffmpeg if needed.
