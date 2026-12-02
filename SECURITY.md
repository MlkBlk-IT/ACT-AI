# Security Policy — ACT-AI

## Supported Versions

| Version | Status |
|---|---|
| `3.0.0-preview` (30-Day Free Preview) | Active Evaluation |

## Binary Verification

Every official release published on GitHub Releases includes a `SHA256SUMS.txt` file. Always verify the downloaded archive before running `ACT-AI.exe`:

```powershell
Get-FileHash .\ACT-AI-v3.0.0-preview-win64.zip -Algorithm SHA256
```

## Local-First Privacy Guarantees

- All databases and preferences are stored strictly locally under `%LOCALAPPDATA%\ACT-AI\data\`.
- No analytics, telemetry, ads, or account logins are embedded in `ACT-AI.exe`.
- Outbound network requests are limited to the public RSS/GitHub/Hugging Face/OpenRouter feeds you sync and any model downloads you explicitly start.
- Optional API tokens are protected on disk using Windows DPAPI (`CRYPTPROTECT_UI_FORBIDDEN`).

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities publicly in GitHub Issues.  
Report suspected vulnerabilities privately via GitHub Security Advisories on this repository with reproduction steps and impact details.
