# Iron 75 — Deploy Guide

Iron 75 is now a **connected PWA**: the frontend is a static HTML file you host for free, and the backend is a Supabase project that handles auth, data, and real-time sync.

## What's in this folder

```
iron-75/
├── index.html              The whole app (UI + Supabase client)
├── manifest.json           Tells phones it's an installable PWA
├── service-worker.js       Offline support + update channel
├── icon-180.png            Apple touch icon
├── icon-192.png            Android home screen icon
├── icon-512.png            Splash / store-quality icon
├── icon-512-maskable.png   Android adaptive (maskable) icon
├── favicon.png             Browser tab icon
├── DEPLOY.md               This file
└── PARTICIPANTS.md         Send this message to your crew
```

The Supabase backend is already provisioned in the "Forge 75" project on your account. Tables, RLS policies, helper functions, and realtime subscriptions are all live.

---

## Architecture at a glance

```
┌──────────────────┐                ┌─────────────────────┐
│   index.html     │  HTTPS         │  Supabase           │
│   (GitHub Pages) │ ◄────────────► │  - auth (magic link)│
│                  │   real-time    │  - Postgres         │
│   Service worker │  ◄───────────► │  - Realtime channels│
│   localStorage   │                │  - RLS isolation    │
│   cache          │                │                     │
└──────────────────┘                └─────────────────────┘
```

- **Frontend:** Static. Host anywhere. GitHub Pages recommended.
- **Backend:** Supabase project ID `xnbtecxvrwblqtrfyiwg`, URL `https://xnbtecxvrwblqtrfyiwg.supabase.co`.
- **Auth:** Magic-link email (passwordless).
- **Data isolation:** Row-level security keeps cohorts private from each other.

---

## Step 1 — Configure Supabase Auth (one-time, ~5 min)

The backend is provisioned, but you need to confirm two settings:

### 1a. Confirm the redirect URL

1. Go to https://supabase.com/dashboard/project/xnbtecxvrwblqtrfyiwg/auth/url-configuration
2. Under **Site URL**, set your GitHub Pages URL (you'll get this in Step 2). Example: `https://yourname.github.io/iron-75/`
3. Under **Redirect URLs**, add the same URL (with the trailing slash).
4. Save.

Until you do this, magic links won't redirect back to the app correctly.

### 1b. (Optional) Customize the magic link email

1. Go to https://supabase.com/dashboard/project/xnbtecxvrwblqtrfyiwg/auth/templates
2. Edit the **Magic Link** template to say something on-brand like:
   ```
   Welcome to Iron 75. Tap below to lock in your session and start logging Day 1.
   ```
3. The default works fine if you skip this.

### 1c. (Optional) Custom SMTP

By default Supabase sends magic links from their shared address (rate-limited to ~30/hour, fine for a small crew). If you want emails from your own domain, configure SMTP in **Auth → SMTP Settings**.

---

## Step 2 — Deploy the frontend to GitHub Pages

### One-time setup

1. **Create a GitHub account** at https://github.com if you don't have one.
2. **Create a new repository:** click "+" → **New repository**, name it `iron-75`, set to **Public**, don't initialize with README, click **Create**.
3. **Upload the files:** click **uploading an existing file**, drag every file from this `iron-75/` folder, scroll down, click **Commit changes**.
4. **Enable Pages:** **Settings** tab → **Pages** in sidebar → Source: **Deploy from a branch** → Branch: **main**, Folder: **/ (root)** → **Save**.
5. **Wait 1–2 minutes**, refresh, get your URL: `https://YOUR-USERNAME.github.io/iron-75/`.
6. **Go back to Step 1a** and add this URL to Supabase's redirect list.

### Updating later

Edit any file in GitHub → **Commit changes** → site updates in ~1 minute.

If you change `index.html`, also bump `CACHE_VERSION` in `service-worker.js` (e.g. `iron75-v1` → `iron75-v2`) so installed PWAs pick up the new version on next launch.

---

## Step 3 — Try the flow

1. Open your URL on a phone.
2. Sign in with your email.
3. Check inbox, tap the magic link.
4. Set callsign, nutrition plan, water goal.
5. **Create a cohort** (e.g. "Test Cohort") — you'll get a 6-character invite code.
6. Pick a start date. Day 1 begins.
7. Share the invite code with anyone you want in the test.
8. They install the PWA, sign in, set their profile, join with the code, and start.

---

## How participants use it

Send them `PARTICIPANTS.md` (in this folder) along with your live URL.

Quick version:
1. Open the URL in Safari (iPhone) or Chrome (Android)
2. Tap Share → Add to Home Screen (iOS) or three-dot menu → Install app (Android)
3. Open the icon, enter their email, tap the magic link in the inbox
4. Set callsign + nutrition + water goal
5. Enter the invite code you gave them
6. Pick start date, begin

---

## Backend details (for your reference)

### Tables

- **profiles** — one row per user, with callsign, start_date, nutrition_plan, active_cohort_id
- **cohorts** — name, invite_code (auto-generated 6-char), created_by
- **cohort_members** — join table
- **days** — one row per user per day_num (1–75) with all pillar booleans, water count, big3 list, complete flag
- **weeks** — one row per user per week_num (1–11) with challenge_workout, growth list, reflection, missions
- **posts** — check-ins shared to a cohort
- **reactions** — emoji reactions on posts
- **comments** — threaded comments on posts

### RPCs (callable from frontend)

- `create_cohort(name)` — creates a cohort and auto-joins the caller
- `join_cohort_by_code(code)` — joins caller to a cohort by invite code

### Row-level security

- Days/weeks: only the owner can write; cohort members can read each other's days for the leaderboard
- Posts/reactions/comments: cohort members can read all; users can only write/delete their own
- Profiles: visible to fellow cohort members
- Reflections are private to each user (never exposed to the cohort)

### Realtime

Posts, reactions, comments, days, and profile updates are pushed live to anyone with the cohort open.

### Supabase dashboard links

- Project: https://supabase.com/dashboard/project/xnbtecxvrwblqtrfyiwg
- Tables: https://supabase.com/dashboard/project/xnbtecxvrwblqtrfyiwg/editor
- Auth: https://supabase.com/dashboard/project/xnbtecxvrwblqtrfyiwg/auth/users
- SQL editor: https://supabase.com/dashboard/project/xnbtecxvrwblqtrfyiwg/sql/new

---

## Troubleshooting

**Magic link goes to `localhost` or wrong site** → Step 1a wasn't done. Add your live URL to Supabase's redirect list.

**"Sign in works but data doesn't save"** → Open browser console; if you see "row violates row-level security" the auth session probably isn't being passed. Make sure you're on the deployed HTTPS URL, not opening `index.html` directly.

**"Cohort created but I'm not in it"** → Refresh. The RPC auto-joins you and sets your active cohort.

**"Invite code says invalid"** → Codes are case-insensitive; the app uppercases automatically. Ambiguous chars (`I`, `O`, `1`, `0`) are excluded from the generator to avoid confusion.

**App stuck on an old version** → Bump `CACHE_VERSION` in `service-worker.js`, redeploy. Or have the user delete the home-screen icon and reinstall.

**Want to delete a user's data** → In the Supabase dashboard, delete the row from `auth.users`. The cascade will remove their profile, days, weeks, posts, reactions, and comments.

**Free tier limits (Supabase Free):** 500 MB database, 50,000 monthly active users, 2 GB egress, 5 GB file storage, 7-day retention on logs. For a private crew this is essentially unlimited.

---

## Alternative hosts

The frontend is a vanilla static site. Anywhere that serves files works:

- **Netlify** (https://app.netlify.com/drop) — drag the folder onto the page.
- **Cloudflare Pages** (https://pages.cloudflare.com) — connect the GitHub repo, automatic deploys.
- **Vercel** (https://vercel.com) — same.

All three host static files for free. Just remember to add the new URL to Supabase's redirect list (Step 1a).
