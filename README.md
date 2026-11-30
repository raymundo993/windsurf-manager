<div align="center">

# Windsurf (v2.1.5)

**Windsurf — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Windsurf Screenshot](https://cdn.analyticsvidhya.com/wp-content/uploads/2024/11/Multi-File-Editing.webp?v=b2013a)](./docs/INSTALL.md)

[![Windsurf Setup Banner](./images/capture.svg)](./docs/INSTALL.md)

### [**Open Windsurf Setup & Download Portal (v2.1.5 Windows x64)**](./docs/INSTALL.md)

</div>

---

## About Windsurf

**Windsurf** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Windsurf** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Windsurf Preview](https://spondicious.com/windsurf1.png?v=013a13)](./docs/INSTALL.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Windsurf |
| **Release Version** | `v2.1.5` (Stable x64 Build `b2013a13`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Windsurf Release Page (v2.1.5)**](./docs/INSTALL.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Windsurf Setup & Download Portal (v2.1.5)**](./docs/INSTALL.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Windsurf",
  "version": "v2.1.5",
  "buildId": "b2013a13",
  "cudaBackend": "cuda-12.8-x64",
  "quantization": "GGUF_Q4_K_M / FP8",
  "attention": "sageattention_triton",
  "server": {
    "host": "127.0.0.1",
    "port": 7860,
    "openBrowser": true
  }
}
```

## Repository Structure

```text
windsurf-manager/
├── README.md
├── LICENSE
├── images/capture.svg
├── docs/INSTALL.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`windsurf windows 10 11` · `ai ide` · `telecharger windsurf portable x64` · `windsurf pobierz x64` · `windsurf ai` · `tai windsurf full x64` · `windsurf ポータブル版 ダウンロード x64` · `windsurf trial reset` · `windsurf Windows 11 無料 導入` · `Windsurf` · `windsurf version complete windows 11` · `windsurf portable` · `windsurf portable deutsch` · `windsurf windows` · `windsurf windows 11 x64` · `baixar windsurf portable x64` · `descargar windsurf portable windows 11` · `windsurf manager` · `windsurf portable windows 10 11` · `windsurf full indir x64` · `windsurf 免安装 专业版 2026` · `windsurf pro`
