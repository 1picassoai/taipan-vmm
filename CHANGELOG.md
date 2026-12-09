# Changelog

## v1.1.0 — 2026-12-09
- **Simple Free Forever Tier (`≤ 24 GB`):** Anything up to `24 GB` now runs **100% free forever** with zero timers or session caps across Apple Silicon Metal, NVIDIA CUDA 12/13, and Vulkan 1.3. Larger `> 24 GB` frontier models include 3 full-speed `64 GiB` evaluation sessions out of the box.
- **Unified Support Contact:** Updated runtime banners and package metadata to `vinn.joseph@Juvina.onmicrosoft.com`.
- **All 3 GPU APIs Included:** Native Apple Silicon Metal (`.dmg` / `.pkg`), NVIDIA CUDA 12/13 + Vulkan 1.3 (`.deb` / `.tar.gz`).

## v1.0.0 — 2026-12-08
- Initial production release across Linux x86_64, Windows WSL2 (CUDA 12/13 & Vulkan 1.3), and macOS Apple Silicon (M1–M5 Metal).
- Verified running unmodified `60.2 GB` `Qwen4-35B-A3B-FP8` at `21–25 tok/s` strictly under `16 GiB` VRAM on NVIDIA CUDA, and `32.0 GiB` compute on a `16 GB` Apple M5 Mac.
