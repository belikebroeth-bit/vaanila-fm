# 📻 Vaanila FM

> **Just us, on air.**
> An immersive private radio for two people — themed after the Tamil film *Irandu Vaanam* (2026).

Enter the **same private key** on both phones and talk live by voice + text.
Only people who know the key meet on that frequency. There is no public room,
no account, and no server that hears your conversation.

![Just us, on air](https://img.shields.io/badge/Vaanila_FM-A_station_for_two-B1536B?style=for-the-badge)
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

## ✎ Now: a hand-drawn notebook for two

The UI is now a **doodle / scrapbook skin** — playful, hand-drawn and made for
couples, without losing the DUO navigation shell underneath.

- **Ruled notebook paper** — faint blue lines, a red margin line, dot grid and
  a dashed doodle rule across the background.
- **Ink outlines everywhere** — 1.8px hand-drawn borders, wobbly asymmetric
  corners, a second dashed inner line, and a small offset "sketch" shadow on
  cards, tiles, sheets, inputs and the dashboard.
- **Handwriting & scribbles** — Kalam headings, buttons, nav items and labels;
  squiggly pen underlines under headings, a doodle arrow under the hero, a
  hand-drawn heart in the corner of the dashboard and on the station rail.
- **Scrapbook details** — washi tape strips on the dashboard and soft cards,
  slightly rotated polaroid name tiles, sticky-note stat cards, highlighter
  swipes on group titles and the active nav item, dashed rail border.
- **Four pen colours** — Coral, Sunset, Sage and Violet ink (♡ in the header)
  still sync to both phones when tuned in together.
- Still **no touch wave/ripple**, no petals, no aurora, no glass blur; simple
  mode, reduced motion and the phone/tablet/desktop layouts are preserved, as
  are all sound effects, animations and haptics.

## ♡ The **DUO** shell (architecture)

A **rebuilt information architecture**, still in place under the doodle
skin above: a couple dashboard, grouped navigation and a real app shell.
First-class on **phone and desktop**.

- **Our little world** — a couple dashboard when you tune in: both names joined
  by a twin-wave line, days together, love coins, photo streak, a time-of-day
  greeting, today's photo prompt & daily question, and one-tap **Hold to hug**,
  **Knock knock**, **Surprise box** and **Wishlist** actions.
- **Grouped navigation** — the old 7-tab bar is replaced by a **station rail**
  on desktop and a **bottom dock + sheet** on phones. Destinations are grouped
  into *Tonight* (Voice, Chat, Music), *Play* (Draw, Games, Photo-a-Day &
  Frames, Watch Together), *Keepsakes* (Gifts, Wishlist, Miss-you notes,
  Sealed letters) and *Us* (Story, Pet, Countdowns, Reminders, Day counter).
  Every destination drives the existing tab/segment controls and scrolls to
  the right section, so no feature was lost.
- **Superseded visual skin** — the original editorial keepsake look
  (Cormorant Garamond, cream paper, hairline borders) has been replaced by the
  hand-drawn notebook skin described above; the structure it introduced stays.
- **Four pen colours** — Coral, Sunset, Sage and Violet ink (♡ in the header).
  They change on **both** screens when you're tuned in together.
- **Sound effects everywhere** — the procedural Web Audio engine is unchanged:
  dial static, tuning chime, tap, tab switch, message sent/received,
  connect/disconnect, mic toggle, reactions, gifts, ring, notes and game
  moves. Toggle with 🔊; the choice is remembered.
- **Signal HUD** — a breathing heart orb with live signal bars that follow the
  real microphone equalizer, plus connection state at a glance.
- **Feelings & heartbeat (synced)** — 💗 Hug, 😘 Kiss, ✨ Sparkle, 🌙 Good
  night and a full-screen 💓 Heartbeat over the existing private data channel.
- **No touch wave** — no ripple, cursor glow or pointer parallax on any screen.
- **Genuinely responsive** — phones: bottom dock with a "More" sheet, focused
  single-space views, generous spacing and safe-area support down to 360px.
  Tablets: two-column card feed. Desktops (1024px+): fixed 236px station rail,
  a centred 960px feed with **all sections visible at once** in a two-column
  grid, section jump & spotlight, larger type and hover states; 1440px+ widens
  both. Reduced-motion and simple mode are respected throughout.

## 🌿 Little things for two

Ten small rituals, built into the DUO UI. They all ride the **same private
peer link** (or the existing miss-you mailbox when your person is away), and
their little state lives on the two phones — no new account, no new server.

| Where | What |
| --- | --- |
| Talk | 🤗 **Hold-to-Hug** — press and hold the heart; your person's phone pulses a heartbeat while you hold, and releasing delivers the hug with its duration. 🚪 **Knock Knock** — a soft tap-tap that arrives as a gentle card on their next open. |
| Play | 📸 **Photo-a-Day** — one shared daily prompt, a shared streak and photos that drop into the Hall of Frames. 🍿 **Watch Together** — a new *Watch* segment: paste a YouTube link and Play / Pause / Sync travel to the other phone. |
| Us | 📖 **Our Story** — an auto-milestone timeline (Day 1, monthiversary, first letter, first gift, first hug…) plus your own photo & text entries. ⏳ **Countdowns** — automatic every-30-days monthiversary and your own dates. 🐶 **Our Little Pet** — adopt a puppy, kitten, bunny or plant; feed and play with love coins; it grows with your care. 💌 **Gentle Reminders** — a timed note that arrives as a soft card when due, plus a mailbox nudge if your person is away. |
| Gifts | 🎁 **Daily Surprise Box** — one free mystery gift a day, the same surprise on both phones, +100 love coins. ♥ **Wishlist** — heart store gifts so your person gets a hint; gifts sent that way arrive labelled *from your wishlist*. |

The sound engine, haptics, doodle palette, four shared pen colours,
responsive phone/tablet/desktop layouts, simple mode and reduced-motion
support all apply to these panels too.

## 🎮 100+ games for two

A new hub in **Play → Games** (and in the station rail / dock as *100+ Games*)
with **120 named couple games** across 12 categories, on top of the five
original board games. Search, filter by category, favourite a game with ♥,
or hit **✦ Surprise me** to pick one at random. Play counts, favourites and
points are kept on each device.

| Category | What you play |
| --- | --- |
| Warm-up · Deep talk | Turn-based question rounds — 48 little and meaningful prompts |
| This or That | 24 either/or dilemmas, picked secretly and revealed together |
| Tiny dares · Against the clock | 24 challenges with 30s / 60s timers and a "Done!" button |
| Word play | 20 prompts, type an answer and reveal both answers at once |
| Guess & reveal | 24 clues with a reveal and a point if you knew it |
| Quiz night | 20 four-option trivia questions with a running score |
| Doodle games | 24 drawing prompts with a one-tap jump to the shared whiteboard |
| Spin & pick | 28 tiny ideas on a shared spinner |
| Rate it | 24 things to rate 1–10 secretly, revealed together |
| Checklist games | 10 bingo-style boards (12 squares each) that tick in sync |

Every game uses the same deterministic seed from your private key + game +
round, so **both phones see the same prompt**; choices, answers, ratings,
ticks, next-round and join requests travel over the existing private peer data
channel (`v17g` messages). The doodle notebook styling, sound effects,
haptics, simple mode and responsive layouts all apply.

### ♥ Wishlist — real shopping, real gifting

The new **Wishlist** segment in Gifts accepts **real product links** from any
store: Amazon, Flipkart, Shopify and WooCommerce-powered shops, or any other
`https://` product page. Each wish shows a store badge, an optional name and
price, and an **Open in store ↗** button for your person.

1. One of you adds a product link to *My wishlist*.
2. The other sees it under *Their wishlist*, opens the link and buys it in the
   real store if they want to.
3. After opening the link they tap **Mark as gifted ♥**. Both phones then show
   *gifted & fulfilled*, with a soft "your wish was fulfilled" card (and a note
   in the miss-you mailbox if the other phone was closed).

> **Honest note about shop integrations:** Vaanila FM is a static, serverless
> page — external stores do not send it purchase or affiliate callbacks, so it
> cannot verify a checkout on its own. Fulfilment is confirmed by the giver
> after they have opened your link; no store account, payment detail or order
> data is ever read by the app. If you later add store-side webhooks, the
> `v17-wish` `fulfilled` message is the single hook to drive automatically.

Everything from before is still here:

- **Live voice** between the two devices (WebRTC, peer-to-peer)
- **Real-time text chat** with names, replies, reactions, edit/delete, stickers,
  GIFs, photos, videos and voice notes
- **Mic mute toggle**, partner volume, speaking indicator + live equalizer
- **Music together** — shared link player, synced soundscapes (rain / waves / night)
- **Play together** — live shared whiteboard, Hall of Frames, the five
  board games (Ludo, Chess, Tic-Tac-Toe, Memory Match, Connect Four) and the
  **100+ games hub** described above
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
