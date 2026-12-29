# 📻 Vaanila FM

> **Two skies. One frequency.**
> A private radio for two people — themed after the Tamil film *Irandu Vaanam* (2026).

Enter the **same private key** on both phones and talk live by voice + text.
Only people who know the key meet on that frequency. There is no public room,
no account, and no server that hears your conversation.

![Two skies, one frequency](https://img.shields.io/badge/Vaanila_FM-Private_Radio-38BDF8?style=for-the-badge)
![Hosted on GitHub Pages](https://img.shields.io/badge/Hosted-GitHub_Pages-F59E0B?style=for-the-badge)
![WebRTC](https://img.shields.io/badge/Voice-WebRTC-22C55E?style=for-the-badge)

---

## ✨ How it works

1. **Agree on a private key** — a word, a date, or a secret only you two know
   (the app can also generate one for you).
2. **Both of you** open the site, enter your name + the *exact same key*, and tap **Tune In**.
3. **Allow microphone permission** when asked.
4. You're connected — **speak live** and **send text messages** in real time.

The same key always maps to the same radio frequency (shown as `___ MHz` while you type).
The first person to join becomes the host sky; the second person joins them.

> இரண்டு வானம், ஒரே அலைவரிசை — *Two skies, one wave.*

## 🎙️ Features

- **Live voice** between the two devices (WebRTC, peer-to-peer)
- **Real-time text chat** with names and timestamps
- **Mic mute toggle**, partner volume slider, speaking indicator + live equalizer
- **Private by design** — the key is never saved on the device, nothing is recorded
- **Copy-key button** to share your frequency with your person
- Works on phone browsers — no app install, no sign-up

## 🛠️ Tech

- Plain HTML / CSS / JavaScript — **no build step, no backend**
- [PeerJS](https://peerjs.com/) (WebRTC) for the direct voice + data connection
- STUN servers for network traversal
- Hosted free on **GitHub Pages** (HTTPS — required for microphone access)

## 🚀 Deploy on GitHub Pages

### Option A — Upload in the browser (easiest, ~2 minutes)

1. Go to [github.com/new](https://github.com/new) and create a repository
   named **`vaanila-fm`**, set to **Public**.
2. On the new repo page, click **uploading an existing file**.
3. Drag in `index.html`, `README.md`, `.nojekyll` — and the `.github` folder
   (or unzip `vaanila-fm-github.zip` and upload everything inside).
4. Commit the upload.
5. In the repo, go to **Settings → Pages**:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` · **Folder:** `/ (root)`
   - Click **Save**.
6. Wait 1–2 minutes, then open your live site:
   **`https://YOUR-USERNAME.github.io/vaanila-fm/`**
7. Share that link with your person. Open it on **both** phones, enter the
   same key on both, and allow the microphone → you're on air. 🎧

### Option B — Git command line

```bash
git init -b main
git add .
git commit -m "Vaanila FM — private radio for two skies"
git remote add origin https://github.com/YOUR-USERNAME/vaanila-fm.git
git push -u origin main
```

Then enable Pages as in Option A, step 5.

### Option C — GitHub Actions (already included)

This repo includes `.github/workflows/pages.yml`. To use it, go to
**Settings → Pages → Source: GitHub Actions**. Every push to `main` then
redeploys automatically.

## 💻 Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

> Note: browsers only allow microphone access on **HTTPS** pages
> (or `localhost`). That's why GitHub Pages is perfect for this app.

## 📱 Using it with your person

- Both users must be **online at the same time** with the tab open.
- Use **Chrome / Edge / Safari**. Allow mic permission when prompted.
- Voice normally connects directly between the phones after a quick
  signalling handshake — conversations are not recorded anywhere.

## 🔧 Troubleshooting

| Problem | Fix |
|---|---|
| Mic doesn't work | Open the site via the `https://…github.io` link (not a downloaded file), tap the lock icon → allow Microphone, then reload |
| "Waiting for your sky…" forever | Make sure **both** devices entered the *exact same* key and both tapped **Tune In** |
| One-way / no audio | Unmute (mic button), turn Partner Volume up, check the ringing device isn't muted; try Chrome on both phones |
| Page shows raw text / 404 | In **Settings → Pages**, confirm Branch = `main`, Folder = `/ (root)`, and wait for the build banner to turn green |

## 📄 License

MIT — free to use, modify, and share. *Vaanila FM is a fan-made concept
inspired by the film Irandu Vaanam; no copyrighted audio/video is included.*
