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
- **Miss-you notes + phone notifications** — leave a note when your person is offline; it waits up to 7 days on the mailbox server and pings their phone (see `DEPLOY-MISS-YOU.md`)

## 🛠️ Tech

- Plain HTML / CSS / JavaScript frontend — **no build step**. Optional tiny Node mailbox backend (`backend/`) for miss-you notes + Web Push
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


## ☁️ Deploy on Render (Free Static Site)

Render is recommended if you want a permanent `onrender.com` link with free HTTPS.

1. Go to [render.com](https://render.com) → **Sign in with GitHub** (approve access to this repo).
2. Dashboard → **New → Static Site** (NOT Web Service — free web services sleep after ~15 min).
3. Connect the `vaanila-fm` repo and use these exact values:

   | Field | Value |
   |---|---|
   | Name | `vaanila-fm` |
   | Branch | `main` |
   | Root Directory | *(blank)* |
   | Build Command | `true` |
   | Publish Directory | `.` |
   | Region | Singapore |

4. Click **Deploy Static Site** and wait until it shows **Live**.
5. Open `https://vaanila-fm.onrender.com`, allow the microphone, and share the link + your private key with your person.

Or use the included **`render.yaml`** Blueprint (**New → Blueprint**) — choose one method, not both. Every push to `main` on GitHub then auto-deploys.


## 📬 Miss-you notes (optional backend)

If your person isn't online, you can leave a **miss-you note** (optional short
text) from the "Miss you, whenever" card. The note waits on the small mailbox
server (`backend/`, free Render Web Service) keyed by a one-way hash of your
private key — the key itself is never sent — and the next time your person
tunes in on the same frequency it appears in their **Missed notes** inbox.
Phones that tap **Notify my phone** also get a real Web Push notification,
even with the page closed (Android Chrome; iPhone via Home-Screen install).
See **[DEPLOY-MISS-YOU.md](DEPLOY-MISS-YOU.md)** for the 10-minute, one-time setup.

## 🎨 Updated UI (v5 — painted doodles)

The interface is a hand-painted sky with ink doodles (sun, moon, birds, hills,
music notes), taped-paper cards with sketchy borders and handwritten notes,
over the faceless painted figures from the film's painted-poster style.

The interface now follows the approved reference design: a hand-painted mint-green
sky header with a gold FM dial, serif display type, clean cream cards,
sky-one / sky-two voice panels, and a calm messages log.

```
index.html            — page structure
css/styles.css        — design system
js/app.js             — voice / chat / PeerJS logic
vendor/peerjs.min.js  — WebRTC library (vendored, no CDN needed)
img/painted-sky.jpg   — hand-painted sky artwork (faceless figures)
icons/                — PWA / home-screen icons
sw.js                 — service worker (phone notifications + shell cache)
manifest.webmanifest  — installable web-app manifest
backend/server.js     — mailbox server (miss-you notes + Web Push)
js/config.js          — mailbox server URL
render.yaml           — Render Blueprint (free static site)
```

> **Updating an existing GitHub repo in one step:** the single-file build
> (`vaanila-fm-single-file/index.html`, styles/scripts/photo inlined) can
> replace the root `index.html` on its own. Render publishes the repo
> root, so the new UI goes live with no other files changed.

## 💻 Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

> Note: browsers only allow microphone access on **HTTPS** pages
> (or `localhost`). That's why GitHub Pages is perfect for this app.

## 📱 Using it with your person

- Live voice/text needs both users **online at the same time** with the tab
  open — but **miss-you notes** (optional mailbox backend) can be left while
  your person is offline and delivered next time they tune in.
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
