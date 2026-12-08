<div align="center">

# FileHostersToDrive

<p align="center">
  <b>Download and convert all file-hosting sites to Google Drive, using Google Colab as an intermediary to maximize download speed.</b>
</p>

[English](README.md) - [Tiếng Việt](docs/README_VI.md)

</div>

---

Many file-hosting sites limit download speeds or drop connections on home networks. FileHostersToDrive runs [JDownloader 2](https://jdownloader.org/) on Google Colab's high-speed servers to fetch your links first, then automatically transfers each finished file straight into your Google Drive folder.

## How to use

1. Click [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ducduyhsme/FileHostersToDrive/blob/main/Colab_Downloader.ipynb) (or upload [`Colab_Downloader.ipynb`](Colab_Downloader.ipynb) to [Google Colab](https://colab.research.google.com/)).
2. Run **Cell 1** and approve access to your Google Drive. Wait about 1 minute on the first run for JDownloader 2 and the Zero-Disk FUSE Bridge to finish setting up.
3. Run **Cell 2**, click **Settings**, choose your Google Drive folder (**Folder Path**, **Browse** tree explorer, or **New Folder**), pick a **Transfer Mode**, and click **Save Settings**.
4. Paste your links (one per line) and click **Add Links**.

## Transfer Modes & Speed Tuning

Open **Settings → Transfer Mode** to choose how files move from JDownloader 2 to Google Drive:

| Mode | How it works | When to use |
| :--- | :--- | :--- |
| **Automatic** *(default)* | Checks Colab's free local disk (keeping a 2 GiB safety margin plus queued Disk-mode files). Uses **Standard** if the batch fits on Colab disk; silently switches to **Direct RAM Stream** if it exceeds Colab disk. | Recommended for everyday mixed downloads (small and huge files). |
| **Standard (`Colab Disk -> Google Drive`)** | JDownloader 2 downloads to Colab's local staging disk (`/content/downloads`) with up to 8 chunks per file, transfers completed files in chunks to Google Drive, verifies size match, and deletes the Colab staging copy right away. | Fastest option when every file fits within Colab's available temporary disk space (~30–100+ GiB depending on runtime). |
| **Direct RAM Stream (`Zero-Disk -> Google Drive`)** | Streams bytes straight from RAM through the built-in FUSE bridge (`/mnt/gdrive_stream`) into Google Drive API v3 Resumable Uploads without touching Colab disk, backed by a multi-connection HTTP Range prefetcher (`Stream Conns`) for direct range-capable URLs. | Essential for single files larger than Colab's free disk (e.g., 80–200+ GiB archives). Works best with your own **Custom Google Drive API** below. |

### Speed Tuning Options (in Settings)

- **Chunk Size** (`32` / `64` / `128` / `256 MiB`, default `256 MiB`): Upload chunk size for Direct RAM Stream. Larger chunks reduce API round-trips and boost throughput while using slightly more RAM per active stream.
- **Transfers** (`1`–`8`, default `4`): Maximum parallel downloads and Drive uploads.
- **Checkers** (`4`–`32`, default `16`): Parallel Drive API folder/metadata checks.
- **Stream Conns** (`1x` / `4x` / `8x` / `12x` / `16x`, default `8x`): Multi-connection HTTP Range acceleration per file in Direct RAM Stream mode when the host supports range requests.

## How to Get Your Own Google Drive API (Google Cloud OAuth Setup)

By default, Colab uses Google's shared Colab OAuth client, which can be throttled during large **Direct RAM Stream** uploads (~33–35 MB/s). Creating your own free **Desktop App OAuth** client on Google Cloud gives your session dedicated Google Drive API quota.

### Step 1 — Create a Google Cloud Project
1. Open [Google Cloud Console](https://console.cloud.google.com/) and sign in with your Google account.
2. Click the project dropdown at the top bar → **New Project** → enter a name (e.g., `FileHostersToDrive`) → **Create**, then switch to that project.

### Step 2 — Enable Google Drive API
1. Open the [Google Drive API Library page](https://console.cloud.google.com/apis/library/drive.googleapis.com) (confirm your new project is selected at the top).
2. Click **Enable** and wait until it shows **API Enabled**. *(Skipping this step causes `HTTP 403 accessNotConfigured` when activating or saving settings.)*

### Step 3 — Configure the OAuth Consent Screen & Test Users
1. In the left sidebar, go to **APIs & Services → OAuth consent screen** (or **Google Auth Platform → Overview / Get Started** in the newer layout).
2. Enter an **App name** (e.g., `Colab Downloader`) and select your Gmail for **User support email**.
3. For **Audience / User type**, choose **External** (required for personal `@gmail.com` accounts).
4. Enter your email under **Developer contact information** and save/create.
5. Open the **Audience** (or **Test users**) section → click **+ Add users** → add the **exact Gmail address** of the Google Drive you want to upload to → click **Save**.
   - *Leave the app in **Testing** status — you do not need to publish or submit it for verification.*

### Step 4 — Create Desktop OAuth Client ID & Secret
1. Go to **APIs & Services → Credentials** (or **Google Auth Platform → Clients**).
2. Click **+ Create Credentials → OAuth client ID** (or **+ Create Client**).
3. Choose **Application type: Desktop app**, give it a name (e.g., `Colab Desktop Client`), and click **Create**.
4. Copy both the **Client ID** (ends with `.apps.googleusercontent.com`) and the **Client Secret**.

### Step 5 — Activate in FileHostersToDrive
1. In Colab **Cell 2**, open **Settings → 🔑 Custom Google Drive API**.
2. Paste your **Client ID** and **Client Secret**, then click **1. Generate Auth Link**.
3. Open the generated **Open Google OAuth Consent Page** link:
   - Sign in with the Gmail added in Step 3 (**Test users**).
   - If you see *"Google hasn't verified this app"*, click **Continue** (or **Advanced → Go to [your app name] (unsafe)**) — this is expected for private Testing apps.
   - Check the permission box allowing Google Drive access, then click **Continue**.
4. Your browser redirects to `http://localhost/?code=...` and shows *"This site can't be reached"* (because nothing runs on your PC's localhost). **This is normal!** Copy the **entire URL** from the browser address bar.
5. Back in Colab, paste the full `http://localhost/?code=...` URL into **Auth Code / URL** and click **2. Activate Custom API**.
6. The status badge turns green (`🟢 Active: Personal API (...)`). You can use **Re-verify Saved API** anytime to verify Drive API connectivity, or **Reset to Colab Default** to revert.

### Credential Security (Drive `.env` & Colab Secrets)
- Once activated, credentials (`GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKEN`, optional `GDRIVE_OAUTH_EMAIL`) are written with `chmod 600` to `/content/drive/MyDrive/JDownloader/.env`, and all notebook input fields are automatically cleared so **Save a copy in GitHub** never triggers Secret Scanning or leaks keys.
- You can also store those same keys (`GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKEN`, and optionally `GDRIVE_OAUTH_EMAIL`) inside **Colab Secrets (🔑 sidebar icon)** — **Colab Secrets take priority over `.env`**.


## Notes

- No JDownloader account is required.
- In **Standard** mode, each file is removed from Colab staging right after its size is verified on Google Drive; `/content/downloads` is also cleaned automatically once all Disk-mode queue items reach 100%.
- Blocked/un-downloadable links (e.g., captcha required or hoster errors) stay in the **Pending Queue** in JDSH TUI and are excluded from the Drive Transfer Progress tracker. Use **Clear History** to remove finished/pending entries or **Remove Active Queue** to stop active downloads.
- If a file with the same name already exists in your Drive folder (Standard mode), a timestamp is added to the filename instead of overwriting it.

## Credits & License

Built with [JDownloader 2](https://jdownloader.org/), [al00x/jdsh](https://github.com/al00x/jdsh), and [colab-xterm](https://github.com/InfuseAI/colab-xterm). Licensed under the [MIT License](LICENSE).
