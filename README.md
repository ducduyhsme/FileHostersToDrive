<div align="center">

# 🚀 FileHostersToDrive

<p align="center">
  <b>Google Colab multi-hoster downloader powered by JDownloader 2 Headless, interactive JDSH TUI, and automated Google Drive sync</b>
</p>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ducduyhsme/FileHostersToDrive/blob/main/Colab_Downloader.ipynb)
[![English](https://img.shields.io/badge/Language-English-blue?style=for-the-badge)](README.md)
[![Tiếng Việt](https://img.shields.io/badge/Language-Ti%E1%BA%BFng_Vi%E1%BB%87t-lightgrey?style=for-the-badge)](docs/README_VI.md)

</div>

---

## 📖 Overview

**FileHostersToDrive** is a self-contained Google Colab notebook ([`Colab_Downloader.ipynb`](Colab_Downloader.ipynb)) that combines the official **JDownloader 2 (JD2) Headless** engine, the **[al00x/jdsh](https://github.com/al00x/jdsh)** interactive terminal UI inside a real PTY (`colab-xterm`), an `ipywidgets` Link Adder & Settings toolbar, and a live Google Drive transfer dashboard.

Instead of writing directly over Google Drive's FUSE filesystem (which often suffers from slow random writes or pre-allocation errors), JDownloader 2 downloads files at full speed into Colab's local staging directory (`/content/downloads`) and a background sync engine automatically transfers each completed file into your chosen Google Drive folder, verifies its exact byte size, and deletes the local staging copy immediately to reclaim Colab disk space.

---

## ✨ Key Features

- **All-in-One 2-Cell Colab Notebook**: Everything lives inside [`Colab_Downloader.ipynb`](Colab_Downloader.ipynb) — no external helper scripts required.
- **No Account Required**: Uses JDownloader 2's **Local RemoteAPI (`127.0.0.1:3128`)** directly — no MyJDownloader login needed.
- **Multi-Link Adder GUI**: Paste one or multiple URLs (one link per line), optionally auto-confirm links from LinkGrabber straight into the Download Queue, and monitor link resolution feedback directly above the TUI.
- **Configurable Google Drive Destination (`Settings`)**:
  - Scans and lists folders in your mounted Google Drive (`/content/drive/MyDrive`).
  - Pick an existing folder from the dropdown or enter a custom path (created automatically).
  - Persists your destination choice in `/content/drive/MyDrive/JDownloader/jdsh_settings.json` (with local fallback `/content/jdownloader/jdsh_settings.json`).
- **Interactive JDSH TUI Embedded in Colab**: Runs `jd` inside a real PTY via `colab-xterm` directly in Cell 2 with custom scrollbar-free rendering and automatic terminal resizing. If you exit the TUI, an interactive `bash` shell remains ready with `jd add`, `jd grabber`, `jd confirm`, `jd ls`, and `jd`.
- **Automated Staging-to-Drive Sync**:
  - Watches JDownloader 2 for completed downloads (skipping `.part` files and active extractions).
  - Copies each finished file to your Google Drive folder in 4 MB buffered chunks, verifies exact file size, avoids overwriting existing files by appending a timestamp suffix on collision, and removes the local staging file immediately after verification.
  - Preserves active transfer state and locks across Cell 2 re-runs so ongoing transfers are never duplicated or interrupted.
- **Overall (`0–100%`) & Collapsible Per-File Transfer Dashboard**:
  - **Overall Progress Bar**: Displayed directly underneath the `Destination:` path, showing aggregate transfer progress (`0–100%`), completed/total file count, copied/total bytes, live speed, and ETA across the entire JDownloader 2 download queue.
  - **Collapsed Mode (Default)**: Keeps the output compact by showing only the latest file currently transferring to Google Drive (or the latest transferred file once all files in the list are done).
  - **Expanded Mode**: Click **Expand** to show every file in the download list with individual status (`Downloading in JD2`, `Queued`, `Transferring` with %, speed, and ETA, `Done 100%`, or `Error`), plus a **Clear Completed** button.
- **Scrollbar-Free Full-Height Output**: Dynamically resizes both the dashboard iframe and outer Colab output cell (`ResizeObserver` + `setIframeHeight`) as files update or when toggling Expand/Collapse.

---

## ⚡ Quick Start

1. Click the **Open In Colab** badge above (or open [Google Colab](https://colab.research.google.com/) and upload [`Colab_Downloader.ipynb`](Colab_Downloader.ipynb)).
2. Run **Cell 1** (`[1] Mount Google Drive, Install JDSH + TUI Environment & Start JDownloader 2 Local API`) and approve Google Drive access when prompted.
   - Wait for JDownloader 2's first-time core update to finish (~30–70 seconds) until `✅ Connected to jdsh successfully` appears.
3. Run **Cell 2** (`[2] Link Adder GUI, Google Drive Folder Settings, JDSH Interactive TUI & Drive Sync Dashboard`).
4. Click **Settings** to select or create your destination folder on Google Drive, then click **Save Settings**.
5. Paste one or more download URLs (one per line) and click **Add Links**.
6. Control downloads interactively inside the **JDSH TUI** (`jd`) and watch files automatically sync to Google Drive in the progress dashboard below.

---

## ⚙️ How It Works

1. **Cell 1 — Bootstrap & Daemon Startup**:
   - Mounts Google Drive at `/content/drive`.
   - Installs/upgrades `git+https://github.com/al00x/jdsh`, `colab-xterm`, and `requests==2.32.4`, and ensures Java JRE (`default-jre`) is present.
   - Downloads official `JDownloader.jar` into `/content/jdownloader/`, enables Local RemoteAPI on `127.0.0.1:3128`, sets default staging download path to `/content/downloads` (`autoextractenabled: false`), and launches JDownloader 2 Headless idempotently.
2. **Cell 2 — GUI, Embedded TUI & Auto-Sync Engine**:
   - Launches `jd` inside a patched `colab-xterm` Tornado server (`NoScrollMainHandler`) with scrollback disabled and automatic PTY resize.
   - Starts a local HTTP dashboard server (`ThreadingHTTPServer`) backed by a thread-safe `TransferStateStore` that syncs the full JDownloader 2 download queue.
   - Runs a background watcher thread that detects completed files in `/content/downloads`, moves them to the configured Google Drive folder in 4 MB chunks with live per-file and overall progress updates, verifies byte-exact copy integrity, and cleans up `/content/downloads`.

---

## 📁 Repository Structure

- [`Colab_Downloader.ipynb`](Colab_Downloader.ipynb): Complete 2-cell English Google Colab notebook (Cell 1: Setup & JD2 Local API; Cell 2: GUI, Settings, JDSH TUI & Google Drive Transfer Dashboard).
- [`README.md`](README.md): English documentation.
- [`docs/README_VI.md`](docs/README_VI.md): Vietnamese documentation.
- [`test_downloader.py`](test_downloader.py): Legacy unit test file from the earlier single-cell downloader architecture (does not target the current JDSH TUI notebook).
- [`LICENSE`](LICENSE): MIT License.

---

## 📝 Credits & License

- Powered by [JDownloader 2](https://jdownloader.org/), [al00x/jdsh](https://github.com/al00x/jdsh), and [colab-xterm](https://github.com/InfuseAI/colab-xterm).
- Licensed under the [MIT License](LICENSE).
