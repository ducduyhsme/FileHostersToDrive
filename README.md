<div align="center">

# FileHostersToDrive

<p align="center">
  <b>Download and convert all file-hosting sites to Google Drive, using Google Colab as an intermediary to maximize download speed.</b>
</p>

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ducduyhsme/FileHostersToDrive/blob/main/Colab_Downloader.ipynb)
[![English](https://img.shields.io/badge/Language-English-blue?style=for-the-badge)](README.md)
[![Tiếng Việt](https://img.shields.io/badge/Language-Ti%E1%BA%BFng_Vi%E1%BB%87t-lightgrey?style=for-the-badge)](docs/README_VI.md)

</div>

---

Many file-hosting sites limit download speeds or drop connections on home networks. FileHostersToDrive runs [JDownloader 2](https://jdownloader.org/) on Google Colab's high-speed servers to fetch your links first, then automatically transfers each finished file straight into your Google Drive folder.

## How to use

1. Click **Open In Colab** above (or upload [`Colab_Downloader.ipynb`](Colab_Downloader.ipynb) to [Google Colab](https://colab.research.google.com/)).
2. Run **Cell 1** and approve access to your Google Drive. Wait about 1 minute on the first run for JDownloader 2 to finish setting up.
3. Run **Cell 2**, click **Settings**, and choose the Google Drive folder where you want your files saved.
4. Paste your links (one per line) and click **Add Links**.

## Inside Cell 2

| Section | What it does |
| --- | --- |
| **Add Links & Settings** | Paste multiple URLs at once and pick or create your destination folder on Google Drive. |
| **JDownloader Panel (TUI)** | Interactive download view right inside the cell to start, pause, and monitor downloads. |
| **Overall Progress Bar** | Shows total transfer progress (0-100%) for all files moving into Google Drive. |
| **Per-File Progress** | Compact by default (shows only the latest file). Click **Expand** to view the full list. |

## Notes

- No JDownloader account is required.
- Each file is removed from Colab right after it finishes copying to Google Drive, keeping temporary disk space free for the remaining files.
- If a file with the same name already exists in your Drive folder, a timestamp is added to the filename instead of overwriting it.

## Credits & License

Built with [JDownloader 2](https://jdownloader.org/), [al00x/jdsh](https://github.com/al00x/jdsh), and [colab-xterm](https://github.com/InfuseAI/colab-xterm). Licensed under the [MIT License](LICENSE).
