# Uni-Hub — v0.1.0 (Windows x86_64)

**Uni-Hub** is a cross-platform desktop plugin hub built with Tauri + Rust: a home canvas for live
plugin panels, a full theme system (20 presets), 8 icon packs, custom fonts/icons, a working
background editor, and fully customizable Mac-style window chrome. This repository is the **public
binary distribution** — the source lives privately in [`clashssd/uni-hub`](https://github.com/clashssd/uni-hub).

## Download

| | |
|---|---|
| **Latest release** | [v0.1.0](https://github.com/clashssd/uni-hub-dist/releases/tag/v0.1.0) — `uni-hub.exe` |
| **Direct download** | [uni-hub.exe](https://github.com/clashssd/uni-hub-dist/releases/download/v0.1.0/uni-hub.exe) |
| **Project site** | [clashssd.github.io/uni-hub.github.io](https://clashssd.github.io/uni-hub.github.io/) |
| **Marketplace catalog** | [uni-hub-catalog](https://github.com/clashssd/uni-hub-catalog) |

> The `.exe` is a self-contained Tauri binary — **no installer, no runtime to install**. Just run it.

## Verify the download (SHA-256)

Before running, confirm the file is exactly the published build. The expected hash is below and
matches `SHA256SUMS.txt` in this repo:

```
E7015416AFE8953B1D5A1B901AD6F5366548CCBB29585FED7F1B461A7D3DDCAD  uni-hub.exe
```

**PowerShell (Windows):**

```powershell
Get-FileHash .\uni-hub.exe -Algorithm SHA256
```

The hash it prints must equal `E7015416...D3DDCAD` (case-insensitive). If it doesn't match, the
download was corrupted or tampered with — re-download.

**Linux / macOS:**

```bash
sha256sum uni-hub.exe
```

## VirusTotal scan

Independent malware scan (by hash — no upload needed):

- **[virustotal.com/gui/file/E7015416…DDCAD](https://www.virustotal.com/gui/file/E7015416AFE8953B1D5A1B901AD6F5366548CCBB29585FED7F1B461A7D3DDCAD)**

Open the link and confirm **0 detections** before running. The binary is a standard Tauri build;
a clean scan should be the result.

## Install / run

1. Download `uni-hub.exe` from the release above.
2. Verify the SHA-256 (step above).
3. Scan on VirusTotal (optional but recommended).
4. Run `uni-hub.exe`. The first launch creates the data dir under `%LOCALAPPDATA%\Uni-Hub`.

## System requirements

- Windows 10 / 11, x86_64
- WebView2 runtime (bundled with Windows 11; on Windows 10 install the Evergreen WebView2 Runtime if missing)

## License / source

This repo ships the **compiled binary only**. The source is not included and is not public — it
lives in the private [`clashssd/uni-hub`](https://github.com/clashssd/uni-hub) repository. The
plugin catalog is public at [`clashssd/uni-hub-catalog`](https://github.com/clashssd/uni-hub-catalog).

## Contact

Discord: `clushssd` · GitHub: [clashssd](https://github.com/clashssd)
