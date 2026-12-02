# ACT-AI `v3.0.0-preview` (Windows x64 — 30-Day Evaluation Preview)

> **Important Scope Notes:**
> - This is a **time-limited 30-day Evaluation Preview trial** built on `2026-12-02` (**expires `2027-01-01` UTC** — not a permanent freemium tier).
> - **Independent Verification Permitted:** Under `LICENSE` Section 3, you are explicitly permitted to audit outbound traffic (Wireshark, Procmon, firewall logs) and scan this archive on VirusTotal. See [SECURITY.md](https://github.com/MlkBlk-IT/ACT-AI/blob/main/SECURITY.md) for the exact outbound domain manifest and `Grade A–F` scoring rubric.

## Included in `v3.0.0-preview`
- **Pre-Download Supply-Chain Security Audit (`Grade A–F`)** — deterministic static checks for legacy pickle weights (`.bin`/`.pt`/`.ckpt`), executables, `.py` files, SHA-256 LFS digests, and Jinja `chat_template` SSTI payloads
- **Standalone Local MCP Server Preview (`ACT-AI.exe --mcp`)** — read-only JSON-RPC `stdio` server (`get_daily_brief`, `search_ai_news`, `search_models`)
- **Open-Weights & Cloud/API Model Hub (`5,890+` models)** — real RAM/VRAM/iGPU/MoE Hardware Fit + multi-runtime downloader (`LM Studio`, `Ollama`, `Jan`, `llama.cpp`)
- **5-Point Daily Brief & Global AI Wire (`140+` primary sources, 6 continents)** — 100% local SQLite FTS5, web translation OFF by default
- **Hardware & Local Inference Lab**, **Model Side-by-Side Comparator**, and **Local Model Inventory**

## Reserved for Upcoming Full / Pro Editions (Excluded from Preview)
- Universal AI Stack Auto-Pilot & Virtual Rig Simulator
- 1-Click Local `tok/s` Benchmarker & Model Arena (A/B)
- Pareto Intelligence vs. Cost Frontier
- CycloneDX 1.6 ML-BOM & Compliance HTML Report Export
- Smart AI Watchlists & Team Webhooks (Discord / Slack / Teams / n8n)
- Research Bridge (`arXiv → GitHub → Weights`) & CTO Weekly Diff

## Verification & Footprint
- **SHA-256 (`ACT-AI-v3.0.0-preview-win64.zip`):** `7059fe2b6ddab5d327b330ef8ad0097343a92b4b5bdde51a2b6fd2eb8fc13d3d`
- **VirusTotal Scan (`1/43`):** [Live VirusTotal Report](https://www.virustotal.com/gui/file/7059fe2b6ddab5d327b330ef8ad0097343a92b4b5bdde51a2b6fd2eb8fc13d3d) — `0` detections from Microsoft Defender, CrowdStrike Falcon, SentinelOne (Static ML), and Malwarebytes (single generic `Bkav Pro` false positive on the unsigned archive).
- **Hotfix included (`7059fe2b`):** Thread-safe atomic evaluation state writes (eliminates concurrent boot race conditions & cross-build `.vstate` collisions, adds 2h DST/NTP clock tolerance), fixed `ACT-AI.exe --mcp` `get_daily_brief` on empty & cached DBs, forced UTF-8 stdio encoding on Windows, and bundled updated `LICENSE` Section 3 (explicit network-audit permission).
- **Measured Footprint (Windows 11 x64):** `ACT-AI.exe` process `~153 MB` RAM measured; total working set including Windows WebView2 UI child processes typically `250–400 MB`.
- **Unsigned Preview Binary:** Windows SmartScreen will prompt until Azure Artifact Signing is added for v1. Verify the SHA-256 hash above before running.
