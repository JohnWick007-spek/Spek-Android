# Spek for Android

A fast, constant-memory acoustic spectrogram analyzer for Android inspired by desktop Spek. Powered by a native C++20 FFT engine, Android `MediaCodec`, and bundled **FFmpegKit** for broad codec support—including devices without built-in AC-3, E-AC-3, DTS, or TrueHD decoders.

## Features

- **Constant-Memory Streaming Analysis** — Processes long Hi-Res audio and multi-GB MKV/MP4/WebM video containers without loading entire decoded tracks into RAM.
- **Universal Codec Support** — Uses hardware/software `MediaCodec` first and automatically falls back to bundled FFmpegKit (`ffmpeg-kit-audio`) for AC-3, E-AC-3, DTS/DTS-HD, TrueHD/MLP, WavPack, APE, TTA, TAK, Shorten, DSD, WMA, Musepack, ATRAC3, RealAudio, and tracks skipped by Android's extractor.
- **Multi-Track Container Support** — Pick any audio track inside MKV, MKA, WebM, MP4, MOV, M4V, TS, and M2TS files with language, title, codec, sample rate, and bitrate labels.
- **Accurate HE-AAC & Container Metadata** — Parses ISO/IEC 14496-3 `AudioSpecificConfig` and Matroska `OutputSamplingFrequency` for true SBR sample rates, plus MP4 `stsz`/`mdhd` and Matroska `BPS` / `NUMBER_OF_BYTES` + `DURATION` tags (with packet-based sampling and live refinement fallback) for accurate bitrates.
- **Interactive Spectrogram Inspector**
  - **7 Color Palettes** with instant zero-decode re-coloring: `Spek (SoX)`, `Spek (0.8.2)`, `Viridis`, `Inferno`, `Magma`, `Plasma`, `Monochrome`
  - **5 FFT Sizes**: `512`, `1024`, `2048`, `4096`, `8192`
  - **5 Window Functions**: `Hann`, `Hamming`, `Blackman`, `Bartlett`, `Flat Top`
  - Adjustable dynamic range (`-140` to `0 dBFS`), Linear/Log frequency scale, channel/mono selector, zoom, and crosshair readout
- **Reference Signals** — Built-in `Log Chirp Sweep`, `Harmonic Studio Tone`, and `Dual-Tone IMD` test generators.
- **Export, Share & History** — Save annotated PNG spectrograms to `Pictures/Spek`, share directly, and browse recent analyses with cached thumbnails.
- **Themes & Codec Viewer** — `OLED Studio`, `Dark Slate`, and `Light` themes, plus an in-app list of detected device and FFmpeg audio decoders.

## Compatibility

- **Android**: 8.0 Oreo (API 26) or newer
- **Architecture**: `arm64-v8a` (64-bit ARM)
- **Note on Playback**: In-app play/pause preview uses Android's `MediaPlayer`, so devices without system AC-3/E-AC-3 codecs will show `"Playback unavailable for this format"` while spectrogram analysis still works via FFmpeg.

## Building

### Requirements
- JDK 17
- Android SDK 35 & Build Tools `35.0.0`
- Android NDK `27.2.12479018`
- CMake `3.22.1`
- Gradle `8.10.2`

### Command Line
```bash
cd android
gradle assembleDebug
