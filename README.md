# EasyToClip for Windows

Turn your recordings, streams and long videos into captioned vertical clips for TikTok and YouTube Shorts. The AI runs on your own PC, with no per-clip fees.

## Download

**[⬇ Download EasyToClip for Windows](https://github.com/moneyking600-sudo/easytoclip/releases/latest/download/EasyToClipSetup.exe)** (always the newest version)

1. Run **EasyToClipSetup.exe**. If Windows shows "Windows protected your PC", click **More info → Run anyway**. (The installer isn't code-signed yet, so Windows doesn't recognize it.)
2. Click **Install**. EasyToClip opens by itself.
3. Let the first-time setup finish. It downloads its free AI engine and models, one time only. See exactly what it does below.

EasyToClip updates itself: when a new version is out, it shows an **Update now** button.

**Needs:** Windows 10 or 11 (64-bit), 8 GB of memory (16 GB recommended), about 15 GB of free space. An NVIDIA graphics card makes it much faster.

## What the first-time setup does

Everything EasyToClip needs is set up automatically on the first launch. Nothing is hidden, and here is exactly what happens:

| Step | What it is | Size | Where it comes from | Where it goes |
|---|---|---|---|---|
| The installer | EasyToClip itself, with its own copy of Python, FFmpeg (video tool) and Deno (helps read YouTube links) | about 330 MB download, 1 GB installed | GitHub (this page) | `%LOCALAPPDATA%\Programs\EasyToClip` |
| Hardware check | Looks for an NVIDIA graphics card, measures memory and free space to pick the right AI size. Nothing is sent anywhere. | none | your PC | none |
| **Ollama**, the AI engine | A separate free, open-source program that runs AI models on your own PC. Installed silently, only if it isn't already there. | about 3 GB installed | ollama.com | `%LOCALAPPDATA%\Programs\Ollama` |
| The AI model (Qwen2.5) | Picks the funny moments. PCs with 12 GB+ of memory get the 7B model, others the smaller 3B one. | 4.7 GB (7B) or 1.9 GB (3B) | Ollama's model library | `%USERPROFILE%\.ollama\models` |
| The speech model (Whisper small) | Turns speech into captions with word timings | about 500 MB | Hugging Face | `%USERPROFILE%\.cache\huggingface` |
| Graphics-card support (NVIDIA PCs only) | NVIDIA's CUDA libraries, so captions are made on the graphics card (much faster) | about 1.3 GB | PyPI (NVIDIA's official packages) | `%LOCALAPPDATA%\EasyToClip\pyext` |

**In total** that's about 7 to 11 GB, depending on your PC, plus room for your videos and clips. On a typical home connection, setup takes 10 to 40 minutes. It only happens once; after that EasyToClip starts in seconds.

**Good to know:**
- **Ollama starts with Windows.** Its installer adds itself to your startup apps, and it waits quietly in the background (a llama icon in the system tray) using almost no resources when idle. If you'd rather it didn't, turn it off in **Task Manager → Startup apps**. EasyToClip starts it by itself when needed.
- **Your videos stay on your PC** unless you upload them yourself. Transcribing, picking moments and making clips all run locally. There are no EasyToClip servers, no account and no tracking.
- **What EasyToClip connects to after setup:** the video sites you paste links from (to download them) or track on the 📈 Performance tab (to read their public view counts), PyPI once a day (to keep link support up to date, since video sites change often), GitHub (to check for EasyToClip updates), and, only if you connect it, YouTube (to upload your clips and read your videos' stats).
- **Where your stuff is:** clips in `Videos\EasyToClip` (changeable in ⚙️ Settings); settings, YouTube sign-in, tracked stats and logs in `%LOCALAPPDATA%\EasyToClip`.
- **Uninstalling** (Windows Settings → Apps → EasyToClip) removes the program and asks whether to also remove your settings, YouTube sign-in and tracked stats. Your clips are always kept. **Ollama and the AI models stay**, since other programs can use them too. To remove them as well: uninstall **Ollama** in Windows Settings → Apps, then delete the `.ollama` and `.cache\huggingface` folders in your user folder.

Only clip videos you own or have the creator's permission to use. EasyToClip is independent software, not affiliated with YouTube, Twitch or TikTok.

This page hosts the installer and its updates. See all versions under [Releases](https://github.com/moneyking600-sudo/easytoclip/releases).
