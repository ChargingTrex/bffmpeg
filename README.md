# bffmpeg

A pure-Blood, zero-FFI FFmpeg-style media toolkit and CLI for probing, synthesizing, transcoding, and filtering audio and images.

## Workspace Layout

- `pkg/media` — Pure-Blood media library (`zero FFI`, depends on Blood's standard `image` package):
  - `error.blood`: shared `Error` enum and `Error.message`
  - `wav.blood`: RIFF/WAVE demuxer (8/16/24-bit integer PCM), 16-bit PCM muxer, `probe_wav`, and `AudioBuffer.sine` tone synthesizer
  - `audio_filter.blood`: `filter_volume_db`, `filter_normalize`, `filter_trim`, `filter_fade`, `filter_reverse`, `filter_channels`, and `filter_resample`
  - `video_filter.blood`: RGBA8 `Frame` decode/encode over `pkg/image` plus `vf_scale`, `vf_crop`, `vf_hflip`, `vf_vflip`, `vf_rotate90`, `vf_grayscale`, and `vf_invert`
  - `mp4.blood`: ISO BMFF (`.mp4`/`.mov`/`.m4a`) box parser, `probe_mp4`, and `mux_mp4_pcm` (PCM `sowt` track muxer)
  - `media_tests.blood`: unit and round-trip tests
- `apps/bffmpeg` — CLI application wrapping `pkg/media`:
  - `main.blood`: argument parsing, `probe`, `tone`, audio/image transcoding, and filter chains
  - `bffmpeg_tests.blood`: end-to-end CLI tests over `std.sys.MemFs`

## Development

```sh
blood test
blood lint
blood build
```

## CLI Usage

```sh
bffmpeg probe FILE
bffmpeg tone [--freq HZ] [--duration SEC] [--rate HZ] [--channels N] -o OUT.wav
bffmpeg -i IN [OPTIONS] -o OUT
```

### Options

- `-i PATH` — Input file (`.wav`, `.mp4`/`.mov`/`.m4a`, `.png`/`.jpg`/`.webp`/`.bmp`/`.tif`/`.gif`/`.qoi`/`.ppm`)
- `-o PATH` — Output file (`.wav`, `.mp4`/`.mov`, `.png`/`.jpg`/`.webp`/`.bmp`/`.tif`)
- `-ss SEC` — Start offset in seconds (audio)
- `-t SEC` — Duration in seconds (audio)
- `-ar HZ` — Output audio sample rate (e.g. `44100`, `16000`)
- `-ac N` — Output audio channel count (`1` or `2`)
- `-af FILTERS` — Comma-separated audio filters: `volume=DB`, `normalize=DB`, `fade=IN:OUT`, `reverse`
- `-vf FILTERS` — Comma-separated video/image filters: `scale=WxH`, `crop=W:H:X:Y`, `hflip`, `vflip`, `rotate90`, `grayscale`, `invert`
- `-q N` — JPEG quality `1..100` (default `90`)
- `-h`, `--help` — Show help

### Examples

```sh
# Synthesize a stereo 440 Hz tone
bffmpeg tone --freq 440 --duration 1.0 --rate 16000 --channels 2 -o tone.wav

# Probe WAV, MP4/MOV, or image files
bffmpeg probe tone.wav

# Trim, downmix, resample, filter, and mux WAV to MP4/MOV (PCM sowt)
bffmpeg -i tone.wav -ss 0.1 -t 0.5 -ac 1 -ar 8000 -af volume=-3,normalize=-1,reverse -o clip.mp4

# Transcode and filter an image
bffmpeg -i in.png -vf scale=640x480,hflip,grayscale -q 85 -o out.jpg
```

## License

MIT License — see [LICENSE](LICENSE).
