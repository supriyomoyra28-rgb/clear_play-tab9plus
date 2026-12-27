# ClearPlay Ultra (Galaxy Tab A9+ Edition — SM-X210)

Offline-first Android video player and real-time restoration project built specifically for **Samsung Galaxy Tab A9+ (`SM-X210`, Snapdragon 695, Adreno 619, 6 GB RAM)** using **Kotlin**, **AndroidX Media3 (`1.11.2`)**, and **AGP `9.5.0`** (built-in Kotlin).

## Core Principles
- **100% Offline:** Zero `INTERNET` permission.
- **Zero-Loss Safety:** Original video files are strictly read-only.
- **Native Cadence:** Plays at the source video's native FPS with zero artificial 60 fps interpolation.
- **Gate-by-Gate Engineering:** Every restoration filter must pass visual A/B verification and frame-budget testing on Tab A9+ before moving to the next milestone.

## Current Build — Milestone M0 (Bare Player Foundation)
- Self-bootstrapping GitHub Actions build (`.github/workflows/build.yml`)
- Hardware-accelerated Media3 ExoPlayer playback
- Android SAF (`ACTION_OPEN_DOCUMENT`) file picker with persistent URI permission
- Automatic playback position resume (`SharedPreferences`)
- Immersive fullscreen mode + `FLAG_KEEP_SCREEN_ON` + subtitle button

## Build & Install (GitHub Actions)
1. Push or trigger **Actions → Build ClearPlay APK** (`workflow_dispatch`).
2. Wait for the build to turn green (~2–3 minutes).
3. Download the **`ClearPlay-apk`** artifact, extract `app-debug.apk`, and install on Galaxy Tab A9+.

## Planned Milestones
- **M0 (Current):** Bare Media3 player APK builds and plays smoothly on Tab A9+.
- **M1:** 2-Pass GPU shaders (`16×16`/`8×8` deblock, smooth `0.18–0.35` luma-ramped denoise, YCbCr chroma clean, CAS `0.35`) + Live A/B Split-Screen + Feature Flag Lab.
- **M2:** Auto Dark Mode (`16×16` FBO median luma `< 40/255`, `40/46` hysteresis) + Music-Safe Audio DSP + Audio Sync slider.
- **M3 (Stable 1.0):** Thermal & dropped-frame watchdog (auto Light Mode), 2-strike Safe Mode, Perfetto profiling.
- **M4:** Isolated `:export` process (`Media3 Transformer`) + 1-min clip benchmark + `StatFs` storage guard.
- **M5:** Optional PC/Colab Cinema Lab (`FFmpeg` baseline, `Bandit v2` 3-stem audio, 30s AI trials, VMAF/DOVER/Blind A/B).
