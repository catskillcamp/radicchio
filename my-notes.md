# My notes

## What this copy is for
Tracking hours and weekly invoices for lunch-cooking work, plus a grocery budget tracker.

## Setup so far
- Mac (macOS 14), Pixel phone. Repo cloned to ~/Projects/radicchio (renamed from daybook 2026-11-30).
- gh installed from GitHub's .pkg (Homebrew doesn't support macOS 14).
- config.js: modules time, groceries, look; Drive sync on (since 2026-11-30).

## Planned
- "groceries" module: manual expense entry + optional receipt photo,
  weekly budget (editable per week), running balance from start date.

## Done
- groceries module (budget, receipts, other expenses, billed weekly)
- look module: Arial + graphite colours
- 2026-11-30: caught up with Eamon's app (version 1.20.0). upstream now points
  at sawn-red-oak/radicchio. Groceries and look modules work unchanged.
- 2026-11-30: Google Drive sync turned on (googleClientId set to Eamon's shared
  client). On GitHub Pages, sign-in lasts an hour; tap the header to sync again.
  Receipt photos stay on the device where they were taken; they don't sync.
- 2026-11-30: repo renamed to catskillcamp/radicchio. App now hosted on
  Cloudflare Pages at https://radicchio-hannah.pages.dev (deploys from main),
  so Google Drive stays signed in. Cloudflare secret GOOGLE_CLIENT_SECRET
  belongs to Eamon's Google client; if he changes it, update it there too.
  The Drive folder is "Radicchio" (the app's own); old files moved into it.
