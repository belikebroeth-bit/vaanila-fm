# 📬 Vaanila FM — Turn ON "Miss You" Notes + Phone Notifications

Your person can now leave you a **miss-you note** (with an optional short
message) even when you are **not online**. It waits on a tiny mailbox server
for up to 7 days. When you next open Vaanila FM with the same key, the note
is waiting inside the app — and if you turned on phone notifications, your
phone also pops up a notification **even when the app page is closed**.

For this to work you need **two things deployed**:

1. **The updated website files** (all files, not just `index.html`) on your
   existing Render *Static Site* — this is fast and never sleeps.
2. **One tiny free backend service** called `vaanila-fm-mailbox` — this stores
   the notes and sends the phone pings. It is free, but it sleeps when idle,
   so the *first* miss-you note after a long gap may take about a minute
   while it wakes up.

Total setup: about 10 minutes, one time only. 🔑 The two secret keys you
paste into Render in Step 2 were generated for you — they are in the Arena
chat message that came with this guide. **Never put them in GitHub.**

---

## Step 1 — Upload the updated website files to GitHub

1. Download **`vaanila-fm-updated-ui.zip`** from Arena and unzip it.
2. Go to your `vaanila-fm` repository on GitHub → **Add file → Upload files**.
3. Upload **everything** from the unzipped folder (replacing the old files):
   - `index.html` ← keep this exact name, lowercase
   - `css/`, `js/`, `vendor/`, `img/`, `icons/` folders
   - `sw.js`, `manifest.webmanifest`
   - `backend/` folder (harmless on the static site; Step 2 uses it)
   - `DEPLOY-MISS-YOU.md`, `README.md`, `render.yaml`
4. Commit the upload ("Add files via upload").
5. Your existing **Render Static Site** auto-deploys in 1–2 minutes.
   Open `https://vaanila-fm.onrender.com` and check the new
   **"Miss you, whenever"** card appears after you tune in.
   (Until Step 2 is done, that card will politely say the server may be
   waking up — the radio/voice/chat still work perfectly.)

## Step 2 — Create the free mailbox backend on Render

1. Go to [dashboard.render.com](https://dashboard.render.com) →
   **New +** → **Web Service**.
2. Connect the **same** `vaanila-fm` GitHub repository.
3. Fill exactly:

   | Field | Value |
   |---|---|
   | Name | `vaanila-fm-mailbox` |
   | Region | Singapore |
   | Branch | `main` |
   | Root Directory | `backend` |
   | Build Command | `npm install` |
   | Start Command | `node server.js` |
   | Instance Type | **Free** |

   > ⚠️ The name matters: the website is pre-set to talk to
   > `https://vaanila-fm-mailbox.onrender.com`. If Render gives a
   > different URL (name taken), tell Arena the exact URL — or edit the
   > one line in `js/config.js` yourself and re-upload that file.

4. Before creating, open **Advanced → Environment Variables** and add:

   | Key | Value |
   |---|---|
   | `VAPID_PUBLIC_KEY` | *(paste the public key from the Arena chat)* |
   | `VAPID_PRIVATE_KEY` | *(paste the private key from the Arena chat — secret!)* |
   | `VAPID_SUBJECT` | `mailto:YOUR-EMAIL@gmail.com` (put your own email) |

5. Click **Create Web Service** and wait until it shows **Live**.
6. Check it works: open
   `https://vaanila-fm-mailbox.onrender.com/api/health`
   You should see: `{"ok":true,"pushConfigured":true,"storage":"json-file"}`

## Step 3 — (Recommended) Give the mailbox a permanent memory

Without this step, notes live in a small file on the free server and can
disappear if the server restarts/redeploys. With a free Render Postgres
database, notes and phone subscriptions survive restarts.

1. Render dashboard → **New +** → **PostgreSQL**.
   Name: `vaanila-mailbox-db`, plan **Free**, create it.
2. On its page, copy the **Internal Database URL**
   (starts with `postgres://…@…` — internal is fine, the backend runs on Render too).
3. Go to your **`vaanila-fm-mailbox`** Web Service →
   **Environment** → add variable:
   `DATABASE_URL` = *(paste the internal URL)*
4. Render redeploys automatically after saving env vars.
5. Re-open `…/api/health` — it should now say `"storage":"postgres"`.

> Note: Render free Postgres databases expire after 30 days. If notes ever
> stop keeping, just create a new free database and paste its new URL into
> `DATABASE_URL` again. Nothing else changes.

## Step 4 — Test it like real phones 📱💙

**Test the note (next-open inbox):**
1. Phone 1: open the site, tune in with a test key (e.g. `miss-test-99`).
2. Scroll to **"Miss you, whenever"**, type `call me when free`, tap
   **Send miss-you note**.
3. Phone 2 (or a private/incognito tab): open the site with the **same key**,
   tune in → a **"Missed notes for you"** box appears with the message.
   Tap **Clear all** to remove it.

**Test the phone notification:**
1. On the phone that should receive pings: tune in, tap
   **Notify my phone** in the Voice card, tap **Allow**.
   - Android: works in Chrome directly.
   - iPhone: first use Safari → Share → **Add to Home Screen**, open
     Vaanila FM from the new home-screen icon, *then* tap Notify.
2. Close/minimize the browser tab on that phone.
3. From the other phone, send a miss-you note → the first phone should
   **pop up a notification** 💙 even though the page is closed.
4. Tap the notification → Vaanila FM opens.

## How it stays private 🔒

- The mailbox server **never sees your private key**. Your browser turns it
  into a one-way hash (the "mailbox id"); only that hash travels.
- Notes are visible only to someone who opens the app **with the same key**,
  kept for up to 7 days, then auto-deleted. You can tap **Clear all** anytime.
- The small server does see the note text (that's the point of a mailbox) and
  your phone's push address, delivered over HTTPS. Voice calls and live chat
  are **still direct phone-to-phone** — the mailbox never hears them.
- The `VAPID_PRIVATE_KEY` lets *your* server send notifications to phones
  that subscribed. Keep it only in Render's Environment settings — never in
  GitHub, never in code.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Miss-you server may be waking up…" every time | Backend not deployed yet (Step 2), or its URL differs — check `…/api/health`, then fix the URL in `js/config.js` |
| Notify button says server is still being set up | `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` missing or mistyped in the backend's Environment settings |
| Note sent, but no phone ping | On the receiving phone: notifications allowed for the site? App opened once after enabling? Android Chrome / iPhone Home-Screen app only. Remember the free backend sleeps — first ping after a long gap can take ~1 minute to wake |
| Notes disappeared | Free backend restarted without Postgres (do Step 3), or 7 days passed (notes auto-delete by design) |
| Works on Wi-Fi, not on mobile data | Some networks block the signalling server — try the other network once; both phones just need internet |

---

Made with 💙 for two skies. *Vaanila FM — Two skies, one frequency.*
