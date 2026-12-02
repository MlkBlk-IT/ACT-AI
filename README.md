<div align="center">

<img src="assets/act-ai-hero.svg" width="100%" alt="ACT-AI — Local-First AI Model Manager & Global AI Intelligence" />

<br/>

**Zero ads · Zero cloud account · Zero mandatory API keys · 100% local SQLite**

[![Release](https://img.shields.io/badge/Release-v3.0.0--preview%20(30--Day)-eab308?style=for-the-badge&logo=github&labelColor=091021)](https://github.com/MlkBlk-IT/ACT-AI/releases)
[![Platform](https://img.shields.io/badge/Windows_10%2F11_x64-0ea5e9?style=for-the-badge&labelColor=091021)](#system-requirements)
[![License](https://img.shields.io/badge/Proprietary_Evaluation-64748b?style=for-the-badge&labelColor=091021)](LICENSE)
[![Telemetry](https://img.shields.io/badge/Zero_Telemetry-22c55e?style=for-the-badge&labelColor=091021)](#privacy--security)

</div>

---

> ### IMPORTANT NOTICE — Preview vs. Full Edition
>
> - The screenshots below showcase the **ACT-AI Full Edition** *(currently in private development and **not publicly released yet**)*.
> - The binary available in **GitHub Releases** (`ACT-AI.exe`) is the **Free Preview (Freemium — 30-day maximum evaluation build)** designed so you can test the core local experience and share feedback.
> - This repository is **Releases & Documentation Only** (proprietary compiled native binary — no source code is published here).

---

## Why ACT-AI?

Keeping up with AI while running models locally usually means juggling 15 browser tabs, multiple runtime folders, manual VRAM math, and unverified Hugging Face repositories.

**ACT-AI** unifies everything into a single lightweight Windows desktop app (`< 100 MB RAM`, native WebView2 + SQLite WAL/FTS5):

1. **Daily Intelligence Brief (5 Simple Points + 27 Languages)** — Cuts through hype across 140+ primary sources on 6 continents (US, Europe, China & Asia, Africa, MENA, LatAm) with offline EN/FR summaries and opt-in translation (including Tamazight `ber` / `ber-Latn`).
2. **Unified Open-Weights & Cloud Model Hub** — Browse thousands of Hugging Face, Ollama, LM Studio, and OpenRouter models, check exact local **Hardware Fit (RAM / GPU VRAM / MoE)**, pick quantizations (`Q4_K_M`, `IQ4_XS`, `Q8_0`, etc.), and download directly to your local runtimes.
3. **Supply-Chain Security Audit (`Grade A–F`)** — Flags risky legacy pickle formats (`.bin`, `.pt`, `.ckpt`), suspicious Jinja `chat_template` payloads, and SHA-256 verification before downloading weights.
4. **Hardware & Local Inference Lab** — Live GPU/CPU/RAM & inference-engine wire (`llama.cpp`, `Ollama`, `LM Studio`, `vLLM`, `SGLang`, `Unsloth`, `MLX`).
5. **Native Local MCP Server (`ACT-AI.exe --mcp`)** — Connect Claude Code, Cursor, Antigravity, or Codex straight to your local verified AI database without burning web-search credits.

---

## Screenshots *(ACT-AI Full Edition — Coming Soon)*

> **Note:** These screenshots were captured from the **Full Edition** of ACT-AI (`v3.0.0`). Some modules visible below (such as Universal AI Stack Auto-Pilot, 1-Click `tok/s` Benchmarker, CycloneDX 1.6 ML-BOM export, Smart Watchlists/Webhooks, and Model Arena) are **reserved for the upcoming Full / Pro Editions** and are not included in the 30-day Free Preview binary.

### 1. Daily Brief & 5-Point Human Summary
![ACT-AI Daily Brief — Full Edition](screenshots/01-daily-brief.png)

### 2. Visual Command Dashboard *(Full Edition)*
![ACT-AI Command Dashboard — Full Edition](screenshots/02-command-dashboard.png)

### 3. Open-Weights Model Hub & Multi-Runtime Quantizations
![ACT-AI Open-Weights Model Hub — Full Edition](screenshots/03-open-weights-hub.png)

### 4. Hardware & Local Inference Lab
![ACT-AI Hardware & Local Inference Lab — Full Edition](screenshots/04-hardware-lab.png)

### 5. Security, Governance & Supply-Chain Firewall *(Full Edition)*
![ACT-AI Security & Governance — Full Edition](screenshots/05-security-governance.png)

---

## What Is Included in the 30-Day Free Preview vs. Upcoming Full & Pro Editions

| Capability | **Free Preview (`v3.0.0-preview`)** | **Full Edition *(Not Yet Released)*** | **Pro / Enterprise *(Roadmap)*** |
|---|:---:|:---:|:---:|
| **Evaluation Window** | **30 days max** | Unlimited | Subscription / Seat |
| **5-Point Daily Brief & Global Live Wire (140+ Sources)** | Included | Included | + Real-Time Threat & Policy Radar |
| **Open-Weights & Cloud/API Model Hub + Hardware Fit** | Included | Included | + Stack Impact Engine |
| **Multi-Runtime Downloader (LM Studio, Ollama, Jan, llama.cpp)** | Included | Included | + Fleet Allowlists |
| **Hardware & Local Inference Lab** | Included | Included | Included |
| **Basic Supply-Chain Security Trust Grades (`A–F`)** | Included | Full Guardrails + Audit Log | + Personal/Enterprise AI-DLP Proxy |
| **Native MCP Server (`ACT-AI.exe --mcp`)** | Read-Only Preview (3 tools) | Full Local MCP (6 tools) | + MCP Governance & SIEM/OTLP |
| **Universal AI Stack Auto-Pilot & Virtual Rig Switcher** | Locked *(Full)* | Included | Included |
| **1-Click Local `tok/s` Benchmarker & Model Arena (A/B)** | Locked *(Full)* | Included | + 1-Year History & Sync |
| **CycloneDX 1.6 ML-BOM, Watchlists & Webhooks** | Locked *(Full)* | Included | + Signed Intune/GPO Policies & MSP |

---

## Download & Installation

1. Go to the **[Releases](https://github.com/MlkBlk-IT/ACT-AI/releases)** page and download `ACT-AI-v3.0.0-preview-win64.zip`.
2. Verify the SHA-256 checksum against `SHA256SUMS.txt` in PowerShell:
   ```powershell
   Get-FileHash .\ACT-AI-v3.0.0-preview-win64.zip -Algorithm SHA256
   ```
3. Extract the archive and launch **`ACT-AI.exe`**.

### Windows SmartScreen Note (Unsigned Preview Binary)
This early **Free Preview** binary is compiled natively to Windows x64 (`ACT-AI.exe`) and is **not yet Authenticode code-signed** (Azure Artifact Signing is planned for the public v1 release).
- Windows Defender SmartScreen may display *"Windows protected your PC"*.
- Click **More info → Run anyway** only after verifying the published `SHA256SUMS.txt` checksum.
- See [SECURITY.md](SECURITY.md) for our privacy and verification policy.

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit) with WebView2 Runtime (pre-installed on Windows 11)
- **RAM:** 8 GB+ (ACT-AI itself uses ~60–100 MB RAM; local model inference depends on your own runtimes such as LM Studio, Ollama, Jan, or `llama.cpp`)
- **Accounts / Keys:** None required

---

## Privacy & Security

- **100% Local-First:** News index, model catalog, and settings live locally in `%LOCALAPPDATA%\ACT-AI\data\`.
- **Zero Ads, Zero Sponsors, Zero Telemetry:** No analytics SDKs, no tracking beacons, no background cloud sync.
- **Opt-In External Translation:** Web translation is **OFF by default**; zero text leaves your machine unless you explicitly enable it or connect a cloud API.
- **DPAPI Secret Protection:** Optional Hugging Face / GitHub / LLM keys are encrypted on disk using Windows DPAPI.

---

## Feedback & Bug Reports

This 30-day Free Preview exists to collect real-world feedback before the Full Edition launch:
- Found a bug? Open a **[Bug Report](https://github.com/MlkBlk-IT/ACT-AI/issues/new?template=bug_report.md)**.
- Want a feature or macOS/Linux build? Open a **[Feature Request](https://github.com/MlkBlk-IT/ACT-AI/issues/new?template=feature_request.md)**.

---

## License

Copyright © 2026 Malik Belkacemi (`MLKBLK-IT`). **All Rights Reserved.**  
Distributed under the [ACT-AI Free Preview Binary Evaluation License](LICENSE) (30-day personal evaluation; reverse engineering, redistribution, and commercial resale prohibited).
