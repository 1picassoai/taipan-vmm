# Changelog

## v1.1.0 — 2026-12-09
- **Expanded Permanent Free Tier:** Increased permanent free GPU overflow cap from `2 GiB` to **`+8 GiB` forever** (doubles an 8 GB GPU to 16 GB permanently at £0!), while retaining 3 full-speed `64 GiB` evaluation sessions (10 minutes each) for 60 GB+ models.
- **Unified Support Contact:** Updated runtime banners and package metadata to `vinn.joseph@Juvina.onmicrosoft.com`.
- **All 3 GPU APIs Included:** Native Apple Silicon Metal (`.dmg` / `.pkg`), NVIDIA CUDA 12/13 + Vulkan 1.3 (`.deb` / `.tar.gz`).

## v1.0.0 — 2026-12-08
- Initial production release across Linux x86_64, Windows WSL2 (CUDA 12/13 & Vulkan 1.3), and macOS Apple Silicon (M1–M5 Metal).
- Verified live running unmodified `57.7 GB` BF16 `Qwen/Qwen-Image-2512` + 4K upscaling on a single `16 GB` RTX 4080 (`studio.juvina.ai`), `60.2 GB` `Qwen4-35B-A3B-FP8` under `16 GiB` VRAM, and `32.0 GiB` compute on a `16 GB` Apple M5 Mac.
