# Uni-Hub — v0.1.2 (Windows x86_64 release · Linux / macOS from source)

**Uni-Hub** is a cross-platform desktop plugin hub built with Tauri + Rust: a home canvas for live
plugin panels, a full theme system (20 presets), 8 icon packs, custom fonts/icons, a working
background editor, and fully customizable Mac-style window chrome. This repository is the **public
binary distribution** — the source lives privately in [`clashssd/uni-hub`](https://github.com/clashssd/uni-hub).

## Download

| | |
|---|---|
| **Latest release** | [v0.1.2](https://github.com/clashssd/uni-hub-dist/releases/tag/v0.1.2) — `uni-hub.exe` |
| **Direct download** | [uni-hub.exe](https://github.com/clashssd/uni-hub-dist/releases/download/v0.1.2/uni-hub.exe) |
| **Project site** | [clashssd.github.io/uni-hub.github.io](https://clashssd.github.io/uni-hub.github.io/) |
| **Marketplace catalog** | [uni-hub-catalog](https://github.com/clashssd/uni-hub-catalog) |

> The `.exe` is a self-contained Tauri binary — **no installer, no runtime to install**. Just run it.

**What's in this build:** in-app plugin rendering now works — plugin UIs load directly from each plugin's own live backend over `http://127.0.0.1` (with a `plugin://` scheme fallback), so the full plugin view and home mini-panels show the plugin interface instead of a black box; plugin backends keep running in the background after the hub is closed (with a notice in the UI); right-click on a plugin to enable/disable/uninstall; named user theme presets, theme action buttons in Settings, and the full plugin system — install local/marketplace plugins, open them in-app or in a separate window.

## Verify the download (SHA-256)

Before running, confirm the file is exactly the published build. The expected hash is below and
matches `SHA256SUMS.txt` in this repo:

```
7BE6F1A83526E3C99D44256FBA5F61F1140517A30DD93AED09D28C7F6B1E4227  uni-hub.exe
```

**PowerShell (Windows):**

```powershell
Get-FileHash .\uni-hub.exe -Algorithm SHA256
```

The hash it prints must equal `7BE6F1A8...6B1E4227` (case-insensitive). If it doesn't match, the
download was corrupted or tampered with — re-download.

**Linux / macOS:**

```bash
sha256sum uni-hub.exe
```

## VirusTotal scan

Independent malware scan (by hash — no upload needed):

- **[virustotal.com/gui/file/7BE6F1A8…6B1E4227](https://www.virustotal.com/gui/file/7BE6F1A83526E3C99D44256FBA5F61F1140517A30DD93AED09D28C7F6B1E4227)**

Open the link and confirm **0 detections** before running. The binary is a standard Tauri build;
a clean scan should be the result.

## Install / run

The public release today is the **Windows x86_64** `.exe`. Linux and macOS builds are in the
private source repo and not yet published here — the instructions below cover both "installing /
running the app" and "making a plugin render inside its window" for each OS.

### Windows (the shipped binary)

1. Download `uni-hub.exe` from the release above.
2. Verify the SHA-256 (step above).
3. Scan on VirusTotal (optional but recommended).
4. Run `uni-hub.exe`. No installer, no runtime to install — the first launch creates the data dir
   under `%LOCALAPPDATA%\Uni-Hub` (plugins land in `%LOCALAPPDATA%\Uni-Hub\plugins\<id>`).

> **WebView2:** bundled with Windows 11. On Windows 10, install the
> [Evergreen WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) if
> the window is blank.

### Linux

The Tauri build is cross-platform (Rust + vanilla JS, no front-end build step). No prebuilt Linux
binary is published in this repo yet — build from source:

```bash
# 1. Toolchain (Tauri v2 prerequisites)
sudo apt install libwebkit2gtk-4.0-dev build-essential curl wget file \
     libssl-dev libayatana-appindicator3-dev librsvg2-dev   # Debian/Ubuntu
# macOS: brew install webkit2gtk   (or just `cargo build`; see below)

# 2. Clone the private source (binary-only repo above has no source)
git clone git@github.com:clashssd/uni-hub.git && cd uni-hub

# 3. Build a release binary for your arch
cd src-tauri && cargo build --release
# binary: target/release/uni-hub
```

- **Data dir:** `~/.local/share/uni-hub` (plugins under `~/.local/share/uni-hub/plugins/<id>`).
- **Plugin runtimes:** a Python plugin backend is spawned with `python3` on PATH — install
  `python3` + `pip` (and the plugin's deps, e.g. `fastapi`, `uvicorn`).
- **Sandbox / AppArmor:** a Tauri webview may be blocked by a restrictive AppArmor profile; if the
  window stays blank on a locked-down desktop, allow `unconfined` webview access.
- **macOS:** same source; `cargo build --release` → `target/release/uni-hub`. First launch is
  unsigned — Gatekeeper will prompt; approve it (or `xattr -d com.apple.quarantine target/release/uni-hub`).
  Data dir on macOS is also `~/.local/share/uni-hub`.

## How a plugin renders inside the hub window

Every plugin = a directory with `manifest.json` + a backend process + a `ui/` folder. The hub
never embeds the plugin UI as a static asset — it loads it from the plugin's **own live backend**,
which is the part that makes the interface actually show up instead of a black box:

1. **Enable** a plugin (right-click → *Enable*, or the toggle). The hub spawns the backend with the
   runtime from `manifest.json` (`python3 backend/main.py` for a Python plugin), working dir = the
   plugin's install dir.
2. The backend binds **`127.0.0.1:<random-port>`** and writes two handshake files into its install
   dir: `port` (the port) and `token` (a UI access secret). It also serves its own `ui/` folder at
   `/` with CORS enabled.
3. The hub's in-app iframe points at
   **`http://127.0.0.1:<port>/?port=<port>&token=<token>`** — the plugin UI's JS reads those query
   params and talks to its backend same-origin, so all API calls just work.
4. **Fallback:** if a plugin hasn't published a port/token (no live backend), the hub serves the
   `ui/` files through its own `plugin://` URI scheme
   (`plugin://localhost/<b64-plugin-id>/<b64-asset-path>`) so the markup still renders.

You can open a plugin **in-app** (home mini-panel + full view, via the iframe above) **or in a
separate native window** (`open_plugin_window`, loads the same UI `file://` + query params).
Backends **keep running in the background after the hub is closed** — that is intentional; a notice
in the UI tells you a plugin left running will keep working.

| Runtime | Entry (`manifest.json`) | Spawns |
|---|---|---|
| `python` | `python3 backend/main.py` | `python3` on PATH |
| `js` | `node src/main.js` | `node` on PATH |
| `go` | `go main.go` | `go` on PATH |
| custom | `sh -c "<entry>"` / `cmd /C` | shell |

> Cross-OS note: the in-app `http://127.0.0.1` render path is identical on Windows / Linux /
> macOS. Only the **data dir** and **plugin runtime availability** (`python3`, `node`, `go`)
> differ — see the platform bullets above.

## System requirements

- Windows 10 / 11, x86_64
- WebView2 runtime (bundled with Windows 11; on Windows 10 install the Evergreen WebView2 Runtime if missing)

## License / source

This repo ships the **compiled binary only**. The source is not included and is not public — it
lives in the private [`clashssd/uni-hub`](https://github.com/clashssd/uni-hub) repository. The
plugin catalog is public at [`clashssd/uni-hub-catalog`](https://github.com/clashssd/uni-hub-catalog).

## Contact

Discord: `clushssd` · GitHub: [clashssd](https://github.com/clashssd)
