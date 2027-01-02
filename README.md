# 📻 Vaanila FM — doodle radio

> **Two hearts, one frequency.**
> A private little radio for two people, drawn from zero as a bright
> hand-drawn doodle radio. Inspired by the Tamil film *Irandu Vaanam* (2026).

Enter the **same secret key** on both phones and everything you do lands on
the same frequency: live voice, chat, shared music scenes, duels, gifts,
letters and keepsakes. There is no account, no public room and no server
that hears your conversation.

---

## ✨ How it works

1. **Agree on a private key** — a word, a date, or a secret only you two know
   (the app can also make one for you).
2. **Both of you** open the site, enter your name and the *exact same key*,
   and tap **Open our station**.
3. **Allow microphone permission** when you start a voice call.
4. You're on the same frequency. Anything either of you does syncs to the
   other phone over that private peer link.

The first phone to tune in becomes the host for that key; the second joins
it. If your person arrives later, a snapshot of the shared station is sent
as soon as the link opens, so nothing is missed.

> இரண்டு வானம், ஒரே அலைவரிசை — *Two skies, one wave.*

## ✎ The "doodle radio" design — bright, hand-drawn, zero glow

The interface is a bright paper world built around one idea: *a little FM
station two people run together.*

- **White paper background** with faint pencil-dot speckles and scattered
  ink doodles (squiggles, hearts, stars) — nothing dark, nothing glowing.
- **Hand-drawn everything** — wobbly ink borders (every card, button and
  field has its own slightly-crooked hand-drawn radius), flat offset
  "ink shadow" instead of glows, washi-tape accents on special cards.
- **Radio motifs** — a doodle radio mascot (lobby, header, app icon), an
  ON AIR rubber stamp in the header, frequency digits on the dial, a
  breathing waveform, and a squiggle divider under the logo.
- **Marker palette** — coral (default), sun, leaf and grape. The ✦ button
  changes *our colour* and it syncs to their phone like a shared pen.
- **Type** — Caveat for headings, Patrick Hand for buttons and labels,
  Nunito for reading, Space Mono for frequencies and timers. Noto Sans
  Tamil for the தமிழ் tagline.
- **One-tap navigation** — the Home screen carries a full **station map**:
  eight big doodle tiles that jump straight to Voice, Chat, Music, Play,
  Gifts, Keepsakes, Us and Profile. The phone dock keeps five favourites
  plus "More"; desktops get a friendly rail.
- Motion is light and springy (stamps bounce, tiles tilt);
  `prefers-reduced-motion` and a calm-mode switch dial everything back.

## ♡ Stations

| Group | What's there |
| --- | --- |
| **Home** | The dial: days on air, live presence for both of you, one-tap voice, hold-to-hug, knock, surprise box, miss-you note, love coins, streaks, a "just landed" feed and tonight's scene |
| **Voice** | A real WebRTC call: mute, partner volume, live mic waveform, hold-to-hug, knock, call timer |
| **Chat** | Text, photos, voice notes, stickers, replies, emoji reactions (double-tap ♥), edit, delete for me / for everyone, message search, pinned banner, seen ticks, typing indicator, five synced wallpapers |
| **Music** | Paste a YouTube / Spotify / Vimeo / SoundCloud / direct audio-video link — the same scene opens on both phones with a shared playback clock, ⇄ sync, and three generated soundscapes (rain, fireplace, night static) that follow you across |
| **Play** | Draw together (every stroke lands live), **The Challenge Cup** with six duels, photo-a-day wall with streaks |
| **Gifts** | Love coins, a boutique of small gifts, wrapping & unwrapping, daily surprise box, honest real-store wishlist, our shelf |
| **Keepsakes** | Sealed letters that blur until their day, memory jar, offline miss-you notes (optional mailbox server), memory poster, QR invite |
| **Us** | Our story one line at a time, day counter & monthiversary, countdowns, our little pet (shared, feed / play / levels), gentle reminders, settings |
| **Profile** | A private feed just for two: couple photo, handles, bio, stats, 24-hour stories with rings & viewer, posts (photos, notes, songs, videos, links) with likes, comments and saves |

### 🎮 The Challenge — six duels

**Paper Pong** · **Air Hockey** · **Tic-Tac-Toe** · **Four in a Row** ·
**Memory Match** · **Reaction Duel** — each playable three ways:

- **🤖 vs Bot** — seeded AI, playable any time.
- **📱 Two on one phone** — two touch zones, the classic way.
- **💞 Challenge my person** — both phones get the *same seeded round*, play
  it on their own, and the results are exchanged as duel messages. The
  winner takes two points in **🏆 The Challenge Cup** (one each for a tie);
  the cup syncs to both phones.

Starting a game opens a **full-screen play surface**: the board fills the
phone, the dock and header step aside, and ✕ / Escape / the back button
returns you to the shelf. Wins pay love coins; play counts are kept on this
device.

## ♥ Real-store Wishlist — honest by design

Paste any `https://` product link and it appears as a hint for your person,
with a detected store label and an **Open ↗** link. There is **no store
API, purchase verification or checkout**: the person giving the gift taps
**Mark as gifted ♥** themselves, and that confirmation is what the app
records.

## 🧱 Architecture

**One self-contained `index.html`.** No build step, no framework, no new
server, no account. Styles, art (SVG/CSS/canvas), the app, and vendored
libraries (PeerJS 1.5.4, qrcode-generator 1.4.4) are inlined. There is
still an *optional* mailbox server for offline miss-you notes and push
notifications — see `DEPLOY-MISS-YOU.md`.

Inside the app script, everything is organised as clear sections:

1. **Helpers & state** — namespaced localStorage (`vfm:prefs`,
   `vfm:<key-hash>`), a defaulted/merged schema, append-only shared lists
   with id-based merging, and a `snapshot()` for late joiners.
2. **Message bus** — `send(type, payload)` / `handleRemote(message)` with a
   typed protocol (`hello`, `wantState`, `state`, `who`, `item`, `del`,
   `obj`, `sig`, `startday`, `typing`, `seen`, `hug`, `knock`, `draw`,
   `mcmd`, `scape`, `duel`, `duelResult`, `presence`, `ping`/`pong`).
   Shared objects (`music`, `couple`, `pet`, `cup`, `chatTheme`) carry an
   `updated` timestamp so the newer edit wins — never an empty late-join
   snapshot. Unknown types are ignored; every handler validates its payload.
3. **Peer link** — one PeerJS peer per key (`vfm-x<hash>`); the second phone
   falls back to a random id and connects to the host, with automatic
   retries, presence pings, snapshot resync and a WebRTC voice call.
4. **Shell & features** — a single `go(pane)` router with one renderer per
   pane, then independent modules: voice, chat, music, draw, games, gifts,
   keepsakes, us, profile.
5. **Playback clock** — music state travels as `pos` + wall-clock `at`, so
   both phones land on the same minute even with skewed device clocks or a
   late message. The player is mounted once per link; in-player play/pause
   (YouTube, Vimeo, SoundCloud, Spotify, audio/video) broadcasts to the
   other phone. Social embeds say honestly that remote control is limited.

Everything shared is an append-only item with an id and timestamp; the two
phones converge by merging ids. Local-only data (coins, streaks, saves,
play counts, reminders, your profile, messages hidden "for me") stays on
that device. Your name and key from a previous build (`vfm2:prefs`) are
picked up so re-tuning is one tap.

## 🔒 Privacy & limits

- Voice, chat, drawings, gifts and game moves go **peer to peer** over
  WebRTC (STUN relays are only used to establish the connection).
- Offline **miss-you notes** are stored on the optional mailbox server,
  keyed by a hash of your secret key, and expire after 7 days. Anyone who
  knows the key could read those notes; don't put sensitive info there.
- The page is a **static site**: "accounts" are local profiles in this
  browser. Display pictures are small images stored on your device and sent
  peer-to-peer. Wishlist fulfilment is giver-confirmed. Posts and stories
  are only visible to the two phones on the same key.
- Soundscapes, haptics and push notifications depend on browser support and
  permissions; they are optional enhancements.

## 🚀 Run / deploy

Open `index.html` directly, or serve the folder statically
(`python3 -m http.server`). For Render, use `render.yaml` — a static site
with no build command. `sw.js` caches the app shell and handles optional
push notifications; the cache version is bumped whenever the shell changes
(current: `vaanila-fm-doodle-v1`).
`manifest.webmanifest` makes it installable on a phone.

## ✅ Checks

The rebuilt app was validated with `node --check` on the app script, a CSS
brace-balance pass on the single stylesheet, and a **56-check two-phone
jsdom harness** that boots two simulated phones on a fake PeerJS cloud and
exercises: lobby validation and key generation, host/join pairing with
snapshot resync, partner presence and beacons, chat send/typing/unread
badges/seen ticks, shared music scenes and play-state sync, coin spending,
gift wrapping, remote unwrapping and the shelf, sealed letters, story
lines, pet feeding sync, couple-profile editing and adoption, posting and
liking, signal-colour sync, the games hub, a full-screen duel vs the bot,
tic-tac-toe bot play, draw boards, the daily surprise box, local
persistence of chat/gifts/couple, and the back-guard sheet. No real-device
voice call or real-browser media test is included in those checks.

## Files

`index.html` · `sw.js` · `manifest.webmanifest` · `icon-*.png` ·
`DEPLOY-MISS-YOU.md` · `render.yaml` · `LICENSE`
