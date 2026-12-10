# 🐍 Taipan VMM

**Run 60 GB+ full-precision LLMs 6× faster on 8 GB–16 GB NVIDIA GPUs & Apple Silicon M1–M5 Macs — 100% local, offline, and engine-agnostic.**

[![Release](https://img.shields.io/badge/release-v1.1.0-34d399?style=flat-square)](https://github.com/1picassoai/taipan-vmm/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-Apple%20Silicon%20%7C%20Linux%20%7C%20WSL2-38bdf8?style=flat-square)](#download--install)
[![Free Tier](https://img.shields.io/badge/free%20forever-anything%20%E2%89%A4%2024%20GB-fde68a?style=flat-square)](#free-tier--licensing)
[![Live Speed Race](https://img.shields.io/badge/Live%2016%20GB%20GPU%20Demo-taipan--vmm.juvina.ai-a78bfa?style=flat-square)](https://taipan-vmm.juvina.ai)

> **Don't believe benchmarks? Race our live 16 GB GPU running a full 60.2 GB LLM right in your browser (zero signup):**  
> 👉 **[https://taipan-vmm.juvina.ai](https://taipan-vmm.juvina.ai)**

---

## ⚡ What Is Taipan VMM?

Large frontier models (**60.2 GB Qwen4-35B-A3B-FP8**, **70B+ LLMs**, full-precision MoE & dense weights) either crash 8 GB–16 GB GPUs with `CUDA OutOfMemoryError` or crawl at **~3.5 tok/s** under standard CPU offloading — forcing users to crush models down to low-IQ `Q2/Q3` quantizations or rent expensive 80 GB GPUs.

**Taipan VMM** is a lightweight, closed-source GPU virtual memory layer (`~29–38 KB`) that runs transparently beneath your existing inference stack — **zero model edits, zero code changes, zero cloud telemetry**:

- **Engine-agnostic:** Works natively with `vLLM`, `Ollama`, `llama.cpp`, `SGLang`, and `PyTorch`
- **All 3 GPU APIs:** NVIDIA **CUDA 12/13**, **Vulkan 1.3**, and **Apple Silicon Metal (M1–M5)**
- **100% local & offline:** Prompts, weights, and code never leave your machine

---

## 📊 Verified Hardware Benchmarks

| Hardware | Workload & Footprint | Without Taipan | With **Taipan VMM** |
|---|---|---|---|
| **16 GB VRAM Cap** *(NVIDIA CUDA, unmodified vLLM)* | `Qwen4-35B-A3B-FP8` (**60.2 GB** full FP8) | `CUDA OOM` / `~3.5 tok/s` naive offload | **`21–25 tok/s`** strictly under `16.0 GiB` VRAM · `0` OOMs |
| **16 GB Apple M5 Mac** *(macOS Metal)* | `32.0 GiB` Active GPU Compute Workload | Crashes past Apple's `11.8 GiB` Metal cap | **`32.0 GiB`** verified bit-exact in `5.95s` · `0` OOMs |

---

## 📦 Download & Install (`v1.1.0`)

Grab the prebuilt, stripped, zero-dependency binaries from **[GitHub Releases](https://github.com/1picassoai/taipan-vmm/releases/latest)** *(verify integrity with `RELEASE_SHA256SUMS`)*:

| Platform | Package | Install |
|---|---|---|
| **🍎 macOS Apple Silicon (M1–M5)** | `Taipan-VMM-1.1.0-arm64.dmg` (`32 KB`) | Open `.dmg` → run installer `.pkg` |
| **🪟 Windows WSL2 / Ubuntu / Debian** | `taipan-vmm_1.1.0_amd64.deb` (`29 KB`) | `sudo dpkg -i taipan-vmm_1.1.0_amd64.deb` |
| **🐧 Universal Linux (x86_64)** | `taipan-vmm-v1.1.0-linux-x86_64.tar.gz` (`38 KB`) | `tar -xzf taipan-vmm-v1.1.0-linux-x86_64.tar.gz && cd taipan-vmm-v1.1.0 && sudo ./install.sh` |

---

## 🚀 Quickstart (1 Line — Zero Code Changes)

Prefix any GPU server or Python command with `taipan-run`:

```bash
# Unmodified vLLM — 60.2 GB Qwen4-35B-A3B-FP8 inside a 16 GB VRAM cap
taipan-run --vram-cap 16G --ram-cap 64G vllm serve Qwen/Qwen4-35B-A3B-FP8

# Ollama / llama.cpp
taipan-run ollama run <model>

# Any PyTorch GPU script
taipan-run python infer.py
```

Activating an offline workstation or team license key (zero internet required):
```bash
export TAIPAN_LICENSE_KEY="TPV1-PRO-..."
taipan-run vllm serve Qwen/Qwen4-35B-A3B-FP8
```

---

## 🆓 Free Tier & Licensing

- **Free Forever:** Anything up to **24 GB** runs **100% free forever** on 8 GB–16 GB GPUs & Apple Silicon Macs — zero timers, zero signup, zero telemetry.
- **Bigger Models (`> 24 GB` up to `64 GB`):** Includes **3 full-speed evaluation sessions** (10 min each) out of the box so you can benchmark large frontier models on your own hardware. After the 3 evaluation sessions, an offline license key must be purchased to continue running models over 24 GB.
- **Solo License:** **£10/month (incl. VAT)** for 1 personal workstation (100% offline key — email **`vinn.joseph@Juvina.onmicrosoft.com`** to purchase).
- **Teams & Enterprise (`30 GB–512 GB`):** Per-seat licensing for developer workstations, or per-GPU / per-node volume licensing for server clusters & fleets — email **`vinn.joseph@Juvina.onmicrosoft.com`**.

---

## 🏢 About

Built by **Dataverse Consulting Ltd** *(Registered in UK · Company #15742967)*.  
This repository hosts official binary releases, documentation, checksums, and community issue tracking for Taipan VMM.

- Contact & Licensing: **`vinn.joseph@Juvina.onmicrosoft.com`**
