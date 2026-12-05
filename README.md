# gehihi-release

Public Windows standalone releases for **gehihi** (Rust + Tauri v2 + WebView2 desktop host for Antigravity Hub).

## Download

Download the latest release from [GitHub Releases](https://github.com/nhathaofn/gehihi-release/releases/latest):

- **`gehihi_<version>_x64-setup.exe`** — Standalone Windows x64 NSIS installer (installs per-user to `%LOCALAPPDATA%\gehihi`, auto-bootstraps WebView2 when missing, and bundles the complete runtime).
- **`gehihi_<version>_x64-portable.zip`** — Self-contained portable archive. Extract anywhere and run `gehihi.exe` directly.
- **`SHA256SUMS.txt`** — SHA-256 checksums for verifying downloaded files.

## Verify Checksums (PowerShell)

```powershell
Get-FileHash .\gehihi_0.1.0_x64-setup.exe -Algorithm SHA256
Get-FileHash .\gehihi_0.1.0_x64-portable.zip -Algorithm SHA256
```

Compare the resulting hashes against `SHA256SUMS.txt` from the same release.
