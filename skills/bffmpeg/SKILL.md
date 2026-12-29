---
name: bffmpeg
description: Use the pure-Blood bffmpeg CLI and pkg/media library to probe, synthesize, transcode, and filter WAV/PCM audio, MP4/MOV containers, and images with zero FFI.
---

# bffmpeg

`bffmpeg` is a pure-Blood (zero FFI) media toolkit with library `pkg/media` and CLI `apps/bffmpeg`.

## Build & Verify

```sh
blood test
blood lint
blood build
```

## CLI Commands

- Probe media metadata (`.wav`, `.mp4`, `.mov`, `.m4a`, or images; optional JSON):
  `bffmpeg probe [--json] FILE`
- Synthesize a sine-wave tone (`.wav` or `.mp4`/`.mov` output):
  `bffmpeg tone [--freq HZ] [--duration SEC] [--rate HZ] [--channels N] -o OUT.wav`
- Transcode and filter audio or images:
  `bffmpeg -i IN [OPTIONS] -o OUT`

## Key Flags

- `-i PATH`: input file (`.wav`, `.mp4`/`.mov`, `.png`/`.jpg`/`.webp`/`.bmp`/`.tif`/`.gif`/`.qoi`/`.ppm`)
- `-o PATH`: output file (`.wav`, `.mp4`/`.mov`, `.png`/`.jpg`/`.webp`/`.bmp`/`.tif`)
- `-y`: overwrite output file without prompting (accepted cleanly; writes are atomic overwrites)
- `--json`: with `probe`, emit structured JSON metadata
- `-ss SEC`, `-t SEC`: audio trim start and duration
- `-ar HZ`: resample audio output
- `-ac N`: convert audio channels (`1` or `2`)
- `-af FILTERS`: `volume=DB`, `normalize=DB`, `fade=IN:OUT`, `reverse`
- `-vf FILTERS`: `scale=WxH`, `crop=W:H:X:Y`, `hflip`, `vflip`, `rotate90`, `grayscale`, `invert`, `brightness=DELTA`, `boxblur=R`
- `-q N`: JPEG quality `1..100` (default `90`)

## Constraints

- Audio decoding supports 8/16/24-bit integer PCM and 32-bit IEEE float WAV; library provides `encode_wav_pcm16` and `encode_wav_f32`; CLI writes `.wav` (16-bit LE PCM) and `.mp4`/`.mov` (PCM `sowt` track).
- Scope limit: pure-Blood zero-FFI WAV/PCM + basic ISO BMFF/MP4 + single-frame image subset only — NOT a full replacement for FFmpeg's 400+ codecs (no H.264/HEVC/AV1/AAC/MP3/Opus/FLAC or multi-frame video coding).
- Blood (`0.0.26`) is pre-alpha software.
- Pure Blood only — keep zero FFI dependencies and preserve `blood-lint.json` (`{"lexicon": true, "allow": []}`).

## Benchmarks (3-run median)

`bffmpeg` (in `blood-toolchain` Linux `x86_64` container) vs host `ffmpeg 9.0.1` (`/usr/local/bin/ffmpeg`):
- Audio (10s 44.1 kHz stereo WAV → `-ss 1 -t 5 -ac 1 -ar 16000 -af volume=-3,reverse` → WAV): `21.92 ms` vs `84.95 ms` (**74.2% faster**, 3.88×).
- Image (1920×1080 PNG → `-vf scale=960x540,hflip,grayscale` → JPG): `38.49 ms` vs `101.99 ms` (**62.3% faster**, 2.65×).
