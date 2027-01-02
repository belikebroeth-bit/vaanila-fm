# 📻 Vaanila FM

> **Two skies. One frequency.**
> An immersive private radio for two people — themed after the Tamil film *Irandu Vaanam* (2026).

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

## 🌸 What's new — the "Pressed Flowers" rework (v19)

A softer, floral love-themed UI replacing the aurora look — deliberately
*slight*: warm paper, faded petals, ink-line botanicals and rose-gold accents
instead of neon. Built for **phone and desktop** alike.

- **Fresh floral UI** — ivory/blush paper with a faint botanical wallpaper,
  drifting watercolour blooms, a handful of slow falling petals, hand-drawn
  vine corners, warm gold FM dial, cream cards with hairline rose borders and
  pressed-flower doodles. Light, calm and readable.
- **Four shared gardens** — Blush, Peony, Wild sage and Lilac dusk. Pick one
  with the 🌸 button in the header; when you're tuned in together, the garden
  changes on **both** screens at once.
- **Sound effects everywhere** — a tiny procedural Web Audio engine (no audio
  files, no downloads): dial static while typing, tuning chime, tap, tab switch,
  message sent/received, connect/disconnect fanfare, mic toggle, reactions,
  gifts unwrapping, ring, notes and game moves. Toggle with 🔊 in the header;
  the choice is remembered.
- **Signal HUD** — a breathing flower orb with live signal bars that follow the
  real microphone equalizer, plus connection state at a glance.
- **Feelings & heartbeat (synced)** — send a 💗 Hug, 😘 Kiss, ✨ Sparkle or
  🌙 Good night, or a full-screen 💓 Heartbeat. Your person gets the animation,
  the sound and a haptic pulse through the existing private data channel —
  no new server involved.
- **No touch wave** — the ripple/wave that used to appear wherever you placed
  your finger is gone. Taps now only give gentle button feedback; no cursor
  glow, no water-ripple on pointer-down, on phone or desktop.
- **Genuinely responsive** — on phones: full-height Talk/Chat panels, a
  floating glass tab bar, compact composer and safe-area spacing. On tablets:
  a two-column card layout. On desktops (1024px+): a wider two-column lobby,
  **all sections visible at once** in a two-column room grid, a sticky top
  garden nav that jumps & spotlights a section, bigger type, hover states and
  more room for the whiteboard, games and gift shelves. Reduced-motion is
  respected everywhere.

Everything from before is still here:

- **Live voice** between the two devices (WebRTC, peer-to-peer)
- **Real-time text chat** with names, replies, reactions, edit/delete, stickers,
  GIFs, photos, videos and voice notes
- **Mic mute toggle**, partner volume, speaking indicator + live equalizer
- **Music together** — shared link player, synced soundscapes (rain / waves / night)
- **Play together** — live shared whiteboard, Hall of Frames, five games
  (Ludo, Chess, Tic-Tac-Toe, Memory Match, Connect Four)
- **Gifts** — daily love coins, 1,000+ item gift store, wrapped link gifts,
  unwrap ceremony and collection shelf
- **Miss-you notes + phone notifications** — leave a note when your person is
  offline; it waits up to 7 days on the optional mailbox server and pings their
  phone (see `DEPLOY-MISS-YOU.md`)
- **Sealed with love** — time-locked letters and a "Reasons I love you" jar
- **Together** — day counter, streak, daily question, memory poster
- **Invite & modes** — WhatsApp link, QR code, Tamil, simple mode, app-lock PIN
- **Private by design** — the key is never saved on the device, nothing is recorded
- Installable on the home screen (PWA) — no app store, no sign-up

## 🛠️ Tech

- **Single self-contained `index.html`** — plain HTML / CSS / JavaScript,
  **no build step**, no CDN for the app logic (PeerJS and the QR generator are
  inlined). Google Fonts are the only optional network request.
- Art, sound effects, animations and the whole design system are generated in
  the page: Web Audio synthesis, canvas pollen specks, CSS petals and blooms.
- [PeerJS](https://peerjs.com/) (WebRTC) for the direct voice + data connection,
  with STUN servers for network traversal.
- Optional tiny Node mailbox backend for miss-you notes + Web Push.
- Hosted free on **GitHub Pages** or **Render** (HTTPS — required for microphone).

### Files in this repo

```
index.html            — the whole app (structure, design system, logic, inlined libs & art)
sw.js                 — service worker (phone notifications + offline shell cache)
manifest.webmanifest  — installable web-app manifest
icon-180/192/512.png  — PWA / home-screen icons
render.yaml           — Render Blueprint (free static site)
DEPLOY-MISS-YOU.md    — optional mailbox + Web Push setup guide
README.md, LICENSE    — docs & MIT license
```

## 🚀 Deploy on GitHub Pages

1. Go to [github.com/new](https://github.com/new) and create a repository
   named **`vaanila-fm`**, set to **Public**.
2. Upload `index.html`, `sw.js`, `manifest.webmanifest`, the icons and
   `.nojekyll` (or push this repository with `git`).
3. In the repo, go to **Settings → Pages**:
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` · **Folder:** `/ (root)`
   - Click **Save**.
4. Wait 1–2 minutes, then open your live site:
   **`https://YOUR-USERNAME.github.io/vaanila-fm/`**
5. Share that link with your person. Open it on **both** phones, enter the
   same key on both, and allow the microphone → you're on air. 🎧

Or with the command line:

```bash
git init -b main
git add .
git commit -m "Vaanila FM — private radio for two skies"
git remote add origin https://github.com/YOUR-USERNAME/vaanila-fm.git
git push -u origin main
```

## ☁️ Deploy on Render (Free Static Site)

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
text) from the Notes tab. The note waits on the small mailbox server keyed by a
one-way hash of your private key — the key itself is never sent — and the next
time your person tunes in on the same frequency it appears in their inbox.
Phones that tap **Notify my phone** also get a real Web Push notification,
even with the page closed (Android Chrome; iPhone via Home-Screen install).
See **[DEPLOY-MISS-YOU.md](DEPLOY-MISS-YOU.md)** for the one-time setup.

## 💻 Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

> Note: browsers only allow microphone access on **HTTPS** pages
> (or `localhost`). That's why GitHub Pages / Render is perfect for this app.

## 📱 Using it with your person

- Live voice/text needs both users **online at the same time** with the tab
  open — but **miss-you notes** (optional mailbox backend) can be left while
  your person is offline and delivered next time they tune in.
- Use **Chrome / Edge / Safari**. Allow mic permission when prompted.
- Sound effects start after your first tap (browser autoplay rules). Tap 🔊 to
  mute them, 🌸 to change the garden.
- Voice normally connects directly between the phones after a quick
  signalling handshake — conversations are not recorded anywhere.

## 🔧 Troubleshooting

| Problem | Fix |
|---|---|
| Mic doesn't work | Open the site via the `https://…github.io` link (not a downloaded file), tap the lock icon → allow Microphone, then reload |
| "Waiting for your sky…" forever | Make sure **both** devices entered the *exact same* key and both tapped **Tune In** |
| One-way / no audio | Unmute (mic button), turn Partner Volume up, check the ringing device isn't muted; try Chrome on both phones |
| No sound effects | Check the 🔊 button in the header and your phone's silent switch; sounds unlock after the first tap |
| Page shows raw text / 404 | In **Settings → Pages**, confirm Branch = `main`, Folder = `/ (root)`, and wait for the build banner to turn green |
| Old design still showing | The service worker caches the shell — pull-to-refresh once, or clear site data; the cache version is bumped with each rework |
| Desktop looks like a phone | Use a window at least 1024px wide — the two-column layout and section nav switch on automatically |

## 📄 License

MIT — free to use, modify, and share. *Vaanila FM is a fan-made concept
inspired by the film Irandu Vaanam; no copyrighted audio/video is included.*
