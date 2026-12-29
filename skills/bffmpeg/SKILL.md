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

- Probe media metadata (`.wav`, `.mp4`, `.mov`, `.m4a`, or images):
  `bffmpeg probe FILE`
- Synthesize a sine-wave tone (`.wav` or `.mp4`/`.mov` output):
  `bffmpeg tone [--freq HZ] [--duration SEC] [--rate HZ] [--channels N] -o OUT.wav`
- Transcode and filter audio or images:
  `bffmpeg -i IN [OPTIONS] -o OUT`

## Key Flags

- `-i PATH`: input file (`.wav`, `.mp4`/`.mov`, `.png`/`.jpg`/`.webp`/`.bmp`/`.tif`/`.gif`/`.qoi`/`.ppm`)
- `-o PATH`: output file (`.wav`, `.mp4`/`.mov`, `.png`/`.jpg`/`.webp`/`.bmp`/`.tif`)
- `-ss SEC`, `-t SEC`: audio trim start and duration
- `-ar HZ`: resample audio output
- `-ac N`: convert audio channels (`1` or `2`)
- `-af FILTERS`: `volume=DB`, `normalize=DB`, `fade=IN:OUT`, `reverse`
- `-vf FILTERS`: `scale=WxH`, `crop=W:H:X:Y`, `hflip`, `vflip`, `rotate90`, `grayscale`, `invert`
- `-q N`: JPEG quality `1..100` (default `90`)

## Constraints

- Audio output supports `.wav` (16-bit LE PCM) and `.mp4`/`.mov` (PCM `sowt` track); WAV decoding supports 8/16/24-bit integer PCM (not 32-bit float yet).
- Pure Blood only — keep zero FFI dependencies and preserve `blood-lint.json` (`{"lexicon": true, "allow": []}`).
