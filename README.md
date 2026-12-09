# 🐍 Taipan VMM

**Run 60 GB+ full-precision LLMs & 57.7 GB image models 6× faster on 8 GB–16 GB NVIDIA GPUs & Apple Silicon M1–M5 Macs — 100% local, offline, and engine-agnostic.**

[![Release](https://img.shields.io/badge/release-v1.1.0-34d399?style=flat-square)](https://github.com/1picassoai/taipan-vmm/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Apple%20Silicon%20%7C%20Linux%20%7C%20WSL2-38bdf8?style=flat-square)](#download--install)
[![License](https://img.shields.io/badge/license-Free%20%2B8%20GiB%20%7C%20Offline%20PRO-fde68a?style=flat-square)](#licensing--pricing)
[![Live Demo](https://img.shields.io/badge/Live%2016%20GB%20GPU%20Demo-studio.juvina.ai-a78bfa?style=flat-square)](https://studio.juvina.ai)

> **Don't believe screenshots? Test our real physical 16 GB RTX 4080 live right now (zero signup, 2 free renders + 1-tap 4K upscale):**  
> 👉 **[https://studio.juvina.ai](https://studio.juvina.ai)**

<p align="center">
  <img src="assets/grimdark_space_paladin.png" width="31%" alt="Space Paladin — 57.7 GB Qwen-Image-2512 on 16 GB RTX 4080" />
  <img src="assets/samurai_sakura_rain.png" width="31%" alt="Samurai in Sakura Rain — 57.7 GB Qwen-Image-2512 on 16 GB RTX 4080" />
  <img src="assets/vice_neon_heist.png" width="31%" alt="Vice Neon — 57.7 GB Qwen-Image-2512 on 16 GB RTX 4080" />
</p>
<p align="center"><em>All images rendered in full unquantized 57.7 GB BF16 precision on a single 16 GB RTX 4080 via Taipan VMM (zero OOMs).</em></p>

---

## ⚡ Why Taipan VMM?

Modern frontier models (**60.2 GB Qwen4-35B-A3B-FP8**, **57.7 GB full-precision Qwen-Image-2512**, **70B+ LLMs**) either crash 8 GB–16 GB GPUs with `CUDA OutOfMemoryError` or crawl at **~3.5 tok/s** (or 4+ minutes per image) under naive CPU offloading.

**Taipan VMM** is a lightweight, closed-source GPU virtual memory layer (`~31–40 KB`) that sits transparently beneath your existing AI stack — **zero model changes, zero quantization loss, zero cloud telemetry**:

- **Works with any engine:** `vLLM`, `Ollama`, `llama.cpp`, `PyTorch`, `Diffusers`, `ComfyUI`
- **All 3 GPU APIs covered:** NVIDIA **CUDA 12/13**, **Vulkan 1.3**, and **Apple Silicon Metal (M1–M5)**
- **100% local & offline:** Prompts, code, and unreleased studio art never leave your machine

---

## 📊 Verified Hardware Benchmarks

| Hardware | Model & Full Weight Size | Without Taipan | With **Taipan VMM** |
|---|---|---|---|
| **16 GB RTX 4080** *(Linux / WSL2)* | `Qwen/Qwen-Image-2512` (**57.7 GB** BF16 + 4K upscale) | `CUDA OOM` / `~4 min` naive offload | **`~45s`** render + **`1.3–3.6s`** 4K upscale · `0` OOMs |
| **16 GB VRAM Budget** *(NVIDIA CUDA)* | `Qwen4-35B-A3B-FP8` (**60.2 GB** FP8, unmodified vLLM) | `CUDA OOM` / `~3.5 tok/s` offload | **`21–25 tok/s`** strictly under `16.0 GiB` VRAM · `0` OOMs |
| **16 GB Apple M5 Mac** *(Metal)* | 32.0 GiB Active GPU Compute Workload | Crashes past Apple's `11.8 GiB` Metal cap | **`32.0 GiB`** verified bit-exact in `5.95s` · `0` OOMs |

---

## 📦 Download & Install (`v1.1.0`)

Grab the prebuilt binaries from **[GitHub Releases](https://github.com/1picassoai/taipan-vmm/releases/latest)** *(all packages are stripped, zero-dependency binaries — verify integrity with `RELEASE_SHA256SUMS`)*:

| Platform | Package | Install |
|---|---|---|
| **🍎 macOS Apple Silicon (M1–M5)** | `Taipan-VMM-1.1.0-arm64.dmg` (`~32 KB`) | Open `.dmg` → run installer `.pkg` |
| **🪟 Windows WSL2 / Ubuntu / Debian** | `taipan-vmm_1.1.0_amd64.deb` (`~31 KB`) | `sudo dpkg -i taipan-vmm_1.1.0_amd64.deb` |
| **🐧 Universal Linux (x86_64)** | `taipan-vmm-v1.1.0-linux-x86_64.tar.gz` (`~40 KB`) | `tar -xzf taipan-vmm-v1.1.0-linux-x86_64.tar.gz && cd taipan-vmm-v1.1.0 && sudo ./install.sh` |

---

## 🚀 Quickstart (1 Line — Zero Code Changes)

Prefix any GPU command with `taipan-run`:

```bash
# Unmodified vLLM — 60.2 GB Qwen4-35B-A3B-FP8 on a 16 GB GPU
taipan-run vllm serve Qwen/Qwen4-35B-A3B-FP8

# Ollama / llama.cpp
taipan-run ollama run qwen4:35b

# PyTorch / Diffusers / ComfyUI
taipan-run python main.py
```

Activating an offline PRO / Studio license key (zero internet required):
```bash
export TAIPAN_LICENSE_KEY="TPV1-PRO-..."
taipan-run vllm serve Qwen/Qwen4-35B-A3B-FP8
```

---

## 💳 Licensing & Pricing

Taipan VMM is **100% local, offline software** with signed offline license keys (no cloud lock-in, no prompt telemetry):

| Tier | Price | What's Included |
|---|---|---|
| **Free Tier** | **£0 forever** | **+8 GiB permanent free GPU overflow forever** *(doubles an 8 GB GPU to 16 GB!)* + **3 full-speed 64 GiB trial sessions** (10 min each) on Mac & NVIDIA PC |
| **Creator (PRO)** | **£6 / month** | Unlimited **64 GiB+** acceleration across 16 GB–24 GB+ GPUs, unlimited 60 GB+ LLMs & 57.7 GB 4K image models, 100% offline key, commercial rights → **[Subscribe via Stripe](https://buy.stripe.com/aFa00k6Zi4s480ObLq3oA03)** |
| **Studio & Team (MAX)** | **£49 / month** | **5 air-gapped offline workstation keys** (up to 512 GiB pool) — built for indie game studios, cybersecurity / red-team labs, and NDA environments |
| **Enterprise / Cloud Fleet** | **Custom** | Run 60 GB+ models on `$0.25/hr` 16 GB cloud nodes instead of `$2.50/hr` 80 GB H100s — slash GPU bills by 80%+ |

- **Purchase Creator (`£6/mo`):** [https://buy.stripe.com/aFa00k6Zi4s480ObLq3oA03](https://buy.stripe.com/aFa00k6Zi4s480ObLq3oA03)
- **Studio, Enterprise, or Bigger Models (`70B–405B`):** Email **`vinn.joseph@Juvina.onmicrosoft.com`**

---

## 🏢 About

Built by **Dataverse Consulting Ltd** *(Registered in UK · Company #15742967)*.  
This repository hosts official binary releases, documentation, checksums, and community issue tracking for Taipan VMM.

- Live 16 GB Image Studio: **[https://studio.juvina.ai](https://studio.juvina.ai)**
- Contact & Licensing: **`vinn.joseph@Juvina.onmicrosoft.com`**
