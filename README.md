<div align="center">

<img src="assets/act-ai-hero.svg" width="100%" alt="ACT-AI — Local-First AI Model Security, Native MCP & Global AI Intelligence" />

<br/>

**Audit local models before download · Connect coding agents via native MCP · Zero ads · Zero cloud account**

[![Release](https://img.shields.io/badge/30--Day_Evaluation_Preview-v3.0.0--preview-eab308?style=for-the-badge&logo=github&labelColor=091021)](https://github.com/MlkBlk-IT/ACT-AI/releases)
[![Expires](https://img.shields.io/badge/Build_Valid_Until-2027--01--01_UTC-64748b?style=for-the-badge&labelColor=091021)](LICENSE)
[![Platform](https://img.shields.io/badge/Windows_10%2F11_x64-0ea5e9?style=for-the-badge&labelColor=091021)](#system-requirements)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-1%2F43_(Bkav_FP)-22c55e?style=for-the-badge&logo=virustotal&logoColor=white&labelColor=091021)](https://www.virustotal.com/gui/file/7059fe2b6ddab5d327b330ef8ad0097343a92b4b5bdde51a2b6fd2eb8fc13d3d)
[![Verify](https://img.shields.io/badge/Network_Audit-Explicitly_Permitted-22c55e?style=for-the-badge&labelColor=091021)](SECURITY.md)

<br/>

<img src="assets/act-ai-preview.gif" width="92%" alt="ACT-AI v3.0.0 Launch Preview Demo" />

</div>

---

> ### Transparent Scope — Read Before Downloading
>
> - **Time-Limited Evaluation Preview (Not Permanent Freemium):** `ACT-AI.exe` in GitHub Releases is a **30-day time-limited evaluation trial** built on `2026-12-02` (**expires `2027-01-01` UTC** — anyone downloading later gets the remaining window until `2027-01-01` UTC).
> - **Verify, Don't Trust Blindly:** This preview is a proprietary, unsigned Windows x64 binary. To resolve the trust paradox honestly, [LICENSE (Section 3)](LICENSE) **explicitly permits network monitoring (Wireshark, Procmon, firewall logs) and VirusTotal scanning**, and [SECURITY.md](SECURITY.md) publishes the **complete list of all outbound domains** and the exact **Grade A–F scoring rubric**.
> - **This repository is Releases & Documentation Only** (no source code published here).

---

## Core Differentiators

Most local AI tools either chat with a model or aggregate news. **ACT-AI** focuses on two high-leverage local workflows inside one Windows desktop app:

1. **Pre-Download AI Supply-Chain Firewall (`Grade A–F`)** — Before pulling Hugging Face weights onto your machine, ACT-AI deterministically flags unsafe legacy pickle files (`.bin`/`.pt`/`.ckpt`), executables, custom `.py` (`trust_remote_code`), missing SHA-256 LFS digests, and suspicious Jinja `chat_template` SSTI payloads (including bounded GGUF header inspection). Full transparent rubric in [SECURITY.md](SECURITY.md#3-supply-chain-security-grade-af-scoring-rubric).
2. **Standalone Local MCP Server (`ACT-AI.exe --mcp`)** — Expose your local verified SQLite AI database directly to **Claude Code, Cursor, Antigravity, or Codex** over JSON-RPC `stdio` (zero external Python required) so your coding agents get fresh AI releases and model specs without burning web-search credits.

**Plus the daily local workflow built around them:**
- **Unified Model Hub & Real Hardware Fit (`5,890+` open-weights + cloud APIs):** Hugging Face, Ollama, LM Studio, and OpenRouter matched against your actual RAM, dedicated VRAM vs shared iGPU, and MoE parameter sizing (`Q4_K_M`, `IQ4_XS`, `Q8_0`, etc.), with resumable SHA-256 downloads for LM Studio, Ollama, Jan, and `llama.cpp`.
- **5-Point Daily AI Brief & Global Wire (`140+` primary sources, 6 continents):** US, Europe, China/Asia, Africa, MENA, LatAm + arXiv + hardware/inference releases (`llama.cpp`, `vLLM`, `SGLang`, `Ollama`, `MLX`, `Unsloth`), 100% local SQLite FTS5 (web translation OFF by default).

---

## What You Get Today — 30-Day Evaluation Preview (`ACT-AI.exe`)

These screenshots were captured directly from the compiled **`v3.0.0-preview`** binary available in Releases:

### 1. Daily Brief & 5-Point Summary (Evaluation Preview)
![ACT-AI Preview Daily Brief](screenshots/preview-01-brief.png)

### 2. Visual Command Dashboard (Evaluation Preview — locked modules clearly marked)
![ACT-AI Preview Dashboard](screenshots/preview-02-dashboard.png)

### 3. Open-Weights Model Hub & Multi-Runtime Quantizations (Evaluation Preview)
![ACT-AI Preview Open-Weights Model Hub](screenshots/preview-03-models.png)

---

## Evaluation Preview vs. Upcoming Full & Pro Editions

| Capability | **Evaluation Preview (`v3.0.0-preview`)** | **Full Edition *(Roadmap)*** | **Pro / Enterprise *(Roadmap)*** |
|---|:---:|:---:|:---:|
| **Access Model** | **30-day trial (expires `2027-01-01` UTC)** | Permanent license / Free core | Subscription / Seat |
| **Supply-Chain Security Audit (`Grade A–F`)** | Included (static audit + guardrails) | Full Guardrails + Audit Log | + Personal / Enterprise AI-DLP Proxy |
| **Native Local MCP Server (`ACT-AI.exe --mcp`)** | Read-Only Preview (3 tools) | Full Local MCP (6 tools) | + MCP Governance & SIEM / OTLP |
| **Open-Weights & Cloud Hub + Real Hardware Fit** | Included (`5,890+` models) | Included | + Stack Impact Engine |
| **Multi-Runtime Downloader (LM Studio, Ollama, Jan, llama.cpp)** | Included | Included | + Signed Fleet Allowlists (Intune/GPO) |
| **5-Point Daily Brief & 140+ Global Sources** | Included | Included | + Real-Time Threat & Policy Radar |
| **Hardware & Local Inference Lab** | Included | Included | Included |
| **Universal AI Stack Auto-Pilot & Virtual Rig Switcher** | Locked *(Roadmap)* | Included | Included |
| **1-Click Local `tok/s` Benchmarker & Model Arena (A/B)** | Locked *(Roadmap)* | Included | + 1-Year History & Encrypted Sync |
| **CycloneDX 1.6 ML-BOM, Smart Watchlists & Webhooks** | Locked *(Roadmap)* | Included | + Multi-Tenant MSP Governance |

---

## Download, Verify & Run

1. Download `ACT-AI-v3.0.0-preview-win64.zip` from **[Releases](https://github.com/MlkBlk-IT/ACT-AI/releases/tag/v3.0.0-preview)**.
2. Verify the SHA-256 hash against `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\ACT-AI-v3.0.0-preview-win64.zip -Algorithm SHA256
   ```
   Expected (`v3.0.0-preview`): `7059fe2b6ddab5d327b330ef8ad0097343a92b4b5bdde51a2b6fd2eb8fc13d3d`
3. Extract and launch **`ACT-AI.exe`**.

### Windows SmartScreen & Independent Auditing
- **Unsigned Preview Binary:** This preview is **not Authenticode code-signed yet** (Azure Artifact Signing is planned for the v1 public release), so Windows SmartScreen will show *"Windows protected your PC"*.
- **Verify Independently:**
  - **VirusTotal Report (`1/43` for `7059fe2b...`):** [View live VirusTotal scan](https://www.virustotal.com/gui/file/7059fe2b6ddab5d327b330ef8ad0097343a92b4b5bdde51a2b6fd2eb8fc13d3d) — `0` detections from **Microsoft Defender, CrowdStrike Falcon, SentinelOne (Static ML), and Malwarebytes**; single generic `Bkav Pro` false positive (`W32.Malware.2628120B`) on the unsigned zip archive.
  - **Network Auditing:** Feel free to inspect all outbound traffic with **Wireshark / Process Monitor** against our complete [Outbound Domain Manifest](SECURITY.md#2-complete-outbound-network-domain-manifest) — explicitly permitted by [LICENSE Section 3](LICENSE).

---

## System Requirements & Measured Footprint

- **OS:** Windows 10 / Windows 11 (64-bit) with WebView2 Runtime (pre-installed on Windows 11)
- **Measured RAM Footprint (Windows 11 x64):**
  - `ACT-AI.exe` engine process: **`~153 MB` working set** (measured after startup)
  - Full desktop footprint including Windows WebView2 UI child processes (`msedgewebview2.exe`): **typically `250–400 MB`** depending on OS/WebView2 session. *(Local LLM inference RAM/VRAM depends on your own external runtimes such as Ollama, LM Studio, Jan, or `llama.cpp`.)*
- **Accounts / API Keys:** None required

---

## Roadmap — Upcoming Full Edition *(Not Publicly Released Yet)*

The screens below show additional modules already built in the private **Full Edition** branch (excluded from the 30-day Evaluation Preview binary):

<details>
<summary><b>Preview screenshots of the upcoming Full Edition (Auto-Pilot, CycloneDX ML-BOM, Watchlists, Hardware Lab)</b></summary>

<br/>

#### Full Edition — Visual Command Dashboard + Universal AI Stack Auto-Pilot
![Full Edition Dashboard](screenshots/02-command-dashboard.png)

#### Full Edition — Security, Governance, CycloneDX 1.6 ML-BOM & Smart Watchlists
![Full Edition Security & Governance](screenshots/05-security-governance.png)

#### Hardware & Local Inference Lab
![Hardware & Local Inference Lab](screenshots/04-hardware-lab.png)

</details>

---

## Feedback & Bug Reports

This 30-day Evaluation Preview exists to gather blunt real-world feedback before v1:
- Join the pinned feedback thread: **[Issue #1 — Welcome & Feedback](https://github.com/MlkBlk-IT/ACT-AI/issues/1)**
- Report a bug: **[Bug Report](https://github.com/MlkBlk-IT/ACT-AI/issues/new?template=bug_report.md)**
- Request macOS/Linux or a feature: **[Feature Request](https://github.com/MlkBlk-IT/ACT-AI/issues/new?template=feature_request.md)**

---

## License

Copyright © 2026 Malik Belkacemi (`MLKBLK-IT`). **All Rights Reserved.**  
Distributed under the [ACT-AI 30-Day Evaluation Preview Binary License](LICENSE) (network/security auditing explicitly permitted; reverse engineering, patching, and redistribution prohibited).

---

<sub>Designed & orchestrated by **Malik Belkacemi ([MlkBlk-IT](https://github.com/MlkBlk-IT))** — IT student & hybrid AI systems/product builder in Montréal (CPU-only, `$0` budget, AI-assisted & runtime-verified).</sub>
