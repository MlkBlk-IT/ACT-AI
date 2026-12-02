# Security, Verification & Transparency Policy — ACT-AI

## Supported Versions

| Version | Status | Build Expiration (UTC) |
|---|---|---|
| `v3.0.0-preview` (30-Day Evaluation Preview) | Active Evaluation | `2027-01-01` |

---

## 1. Independent Verification (Encouraged & Permitted)

Because **ACT-AI** audits AI model supply chains while distributing a closed-source preview binary, you should **verify, not blindly trust**:

- **SHA-256 Checksum (`v3.0.0-preview`):** `7059fe2b6ddab5d327b330ef8ad0097343a92b4b5bdde51a2b6fd2eb8fc13d3d` (published in `SHA256SUMS.txt`). Verify before launching:
  ```powershell
  Get-FileHash .\ACT-AI-v3.0.0-preview-win64.zip -Algorithm SHA256
  ```
- **VirusTotal Reference:** Initial `v3.0.0-preview` build (`bfc27822...`) scored [1/65 on VirusTotal](https://www.virustotal.com/gui/file/bfc27822bc967ff5824648b6c90724461ecc8fc9b22d17e87e01921969c2f047) (`0` detections from Microsoft Defender, CrowdStrike Falcon, SentinelOne, BitDefender, ESET-NOD32, and Malwarebytes; single generic `Bkav Pro` false positive on unsigned PyInstaller archive). Current hotfix build (`7059fe2b...`) is pending fresh re-upload to VirusTotal — feel free to scan independently.
- **Network & Process Auditing Explicitly Allowed:** Under Section 3 of [LICENSE](LICENSE), you are explicitly allowed to run **Wireshark, Process Monitor (Procmon), Sysmon, firewall logs, or VirusTotal** against `ACT-AI.exe` to confirm zero telemetry and inspect every outbound connection.
- **Code Signing Roadmap:** This early preview binary is **not Authenticode-signed yet** (`Windows SmartScreen` will prompt). Microsoft Azure Artifact Signing is planned prior to the public v1 release.

---

## 2. Complete Outbound Network Domain Manifest

`ACT-AI.exe` contains **zero analytics SDKs, zero telemetry beacons, zero crash-reporting endpoints, and zero ad networks**. Outbound connections occur **only** to the domains below when you sync feeds, query model hubs, download models, or explicitly opt in to translation/LLM APIs.

### A. Model Hubs & Weight Downloads (when syncing models or downloading weights)
- `huggingface.co` *(plus Hugging Face LFS CDN redirects when downloading weights)*
- `ollama.com`
- `lmstudio.ai`
- `openrouter.ai`
- `api.github.com`, `github.com`, `raw.githubusercontent.com` *(release trackers & pinned feed list)*

### B. Primary News, Research & Hardware Feeds (when syncing news)
- **Research & Labs:** `rss.arxiv.org`, `openai.com`, `blog.google`, `deepmind.google`, `research.google`, `blogs.microsoft.com`, `www.microsoft.com`, `engineering.fb.com`, `machinelearning.apple.com`, `aws.amazon.com`, `developer.nvidia.com`, `cohere.com`, `qwenlm.github.io`, `sakana.ai`, `www.together.ai`, `www.langchain.com`
- **Global AI & Tech Press:** `news.ycombinator.com`, `hn.algolia.com`, `simonwillison.net`, `importai.substack.com`, `www.latent.space`, `arstechnica.com`, `techcrunch.com`, `www.theverge.com`, `www.wired.com`, `www.technologyreview.com`, `venturebeat.com`, `www.marktechpost.com`, `the-decoder.com`, `www.actuia.com`, `sifted.eu`, `tech.eu`, `www.siliconrepublic.com`, `thenextweb.com`, `syncedreview.com`, `pandaily.com`, `www.scmp.com`, `www.japantimes.co.jp`, `www.techinasia.com`, `analyticsindiamag.com`, `techcabal.com`, `disruptafrica.com`, `www.wamda.com`, `latamlist.com`, `startups.com.br`, `restofworld.org`
- **Hardware & Inference:** `www.servethehome.com`, `www.techpowerup.com`, `wccftech.com`, `www.tomshardware.com`, `semiengineering.com`, `www.phoronix.com`, `www.nextplatform.com`, `www.hpcwire.com`
- **Optional Pack (OFF by default):** `www.teslarati.com`, `www.space.com`

### C. Opt-In Only (OFF by default — zero traffic unless enabled in Preferences)
- `clients5.google.com`, `translate.googleapis.com` — **OFF by default** (`web_translate: false`). Only contacted if you explicitly opt in to Web Translation for non-English briefs.
- `generativelanguage.googleapis.com` / user-configured OpenAI-compatible endpoints — **OFF by default**. Only contacted if you manually enter an LLM endpoint in Preferences.

---

## 3. Supply-Chain Security Grade (`A–F`) Scoring Rubric

ACT-AI's model trust score is **deterministic and static** (not an opaque LLM guess). Every Hugging Face repo starts as **`Unscanned`** until inspected. When audited:

- **Baseline score:** `88 / 100`
- **Publisher provenance:** `+10` for curated primary/community orgs (e.g., `unsloth`, `bartowski`, `ggml-org`, `lmstudio-community`, `qwen`, `deepseek-ai`, `meta-llama`, `google`, `mistralai`, `microsoft`, `nvidia`, `openai`, `allenai`, `coherelabs`, etc.) · `-6` for unverified third-party uploaders.
- **Executable / script payloads (`.exe`, `.dll`, `.bat`, `.cmd`, `.ps1`, `.sh`, `.vbs`, `.js`, `.msi`, `.lnk`):** `-55` (High severity).
- **Legacy pickle / binary weights (`.bin`, `.pt`, `.pth`, `.pkl`, `.pickle`, `.ckpt`, `.joblib`, `.h5`, `.keras`, `.npy`, `.npz`):** `-24` (trusted org) or `-36` (unverified org).
- **Custom Python code (`.py`, requires `trust_remote_code`):** `-10` (trusted org) or `-20` (unverified org).
- **Safe tensor formats (`.gguf`, `.safetensors`) & SHA-256 LFS OIDs:** `+4` when LFS SHA-256 digests are present · `-8` if missing · `-10` if no standard safe weight files exist.
- **Jinja `chat_template` SSTI inspection** (reads `tokenizer_config.json`, `chat_template.jinja`, `chat_template.json`, or bounded first `64 KB` of GGUF header):
  - Flags `__class__`, `__mro__`, `__subclasses__`, `__globals__`, `__builtins__`, `os.popen`, `subprocess`, `cycler`, `joiner`, `lipsum`, `import os`, `eval(`, `exec(`, `|attr(`, `request.application`, `namespace.__init__` → **`-65` (High severity, blocks download when guardrail is active)**.
  - **Hard cap:** if no non-empty chat template could be read/verified, score is capped at **`85`** (a repo can **never** earn Grade `A` without a verified template).
- **Live security wire cross-reference:** `-50` if a recent (<30d) malware/backdoor advisory in the local wire matches the repo name.
- **Grade thresholds:** `A` (`88–100`) · `B` (`74–87`) · `C` (`58–73`) · `D` (`40–57`) · `F` (`0–39`) · `Unscanned` (default before inspection).

---

## 4. Local Secret Storage & Data Boundaries

- Databases and settings live strictly under `%LOCALAPPDATA%\ACT-AI\data\`.
- Optional Hugging Face / GitHub / LLM keys are encrypted on disk via Windows **DPAPI** (`CRYPTPROTECT_UI_FORBIDDEN`, fail-closed). *(Note: Windows DPAPI protects secrets at rest from other OS users and casual file inspection; same-user malware running under your Windows account shares DPAPI decryption capability.)*

---

## 5. Reporting a Vulnerability

Please **do not** disclose security vulnerabilities publicly in GitHub Issues.  
Report suspected vulnerabilities privately via GitHub Security Advisories on this repository with reproduction steps and impact details.
