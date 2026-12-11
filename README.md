# Retainiac

A spaced-repetition (SM-2) flashcard app for learning anything (ships with Lean UX and World Flags packs), built as a single self-contained HTML file.

- **Source:** [`index.html`](./index.html)
- **Hosting:** Vercel (deploys automatically from this repo's `main` branch)
- **Data:** Supabase (Postgres + email/password auth) — progress is synced per signed-in user across every device, not stored per-browser

This repo is the single source of truth for the app's code. Every change is committed and pushed here.

## Ready-made packs and picture cards

- **Lean UX Drills** is bundled in the app. Existing accounts keep it as before; brand-new accounts start with an empty home and add it from Ready-made packs (tracked by `state.hiddenBuiltins`, so adding it never resets progress).
- `packs/*.json` are complete decks that the app's **Add a new Flashcard Pack → Ready-made packs** screen can add in one tap (currently `world-flags.json`: all 195 countries, grouped by continent).
- A card can carry a picture: `"i": "fr"` is an image code, resolved against the pack's `"imageBase"` template (e.g. `https://flagcdn.com/w640/{code}.webp`), or a full `https://` address. Only the reference is stored, never image data. Flag images come from [flagcdn.com](https://flagcdn.com) (built from Wikimedia Commons; the site asks for a link back to [flagpedia.net](https://flagpedia.net)).
- `"hideSections": true` in a pack's JSON hides the section name on the front of cards while studying (togglable with the eye button on the Study tab), for packs where it would give the answer away.

## Sign-ups

The sign-in screen has a **Create an account** option. Whether it works is controlled in Supabase (Authentication → Sign In / Providers → *Allow new users to sign up*): when off, the app shows "Sign-ups are closed right now." If *Confirm email* is on, new users are told to confirm by email before signing in. A different account signing in on a browser resets that browser's local copy, so accounts never inherit each other's progress.

## Offline use

`sw.js` (a service worker) saves the app and its libraries on the first online visit, so it opens with no connection; the page is always fetched fresh when online, so a new deploy appears on the next load. A pack's ⋮ menu has **Download for offline**, which saves its pictures (flags come to about 0.5 MB) into the `retainiac-assets-v1` cache. Answers are written to the device first and synced afterwards; if a sync fails the app remembers and pushes it when the connection returns (`retainiac-sync-dirty-v1`). The first sign-in on a device must be online; after that a stored login is used when the network is down. Syncing is still last-write-wins: studying the same account on two devices while one is offline can overwrite the other's progress.

## Notes

While studying, ⋮ → **Leave a note** saves a passing thought (usually something to look into) to the pack's **Notes** tab, a checklist with the card it was written on for context. Notes live in `state.packs[id].notes` and sync like everything else.

## Catching up after a break

Nothing piles up while a pack sits unopened. New (unseen) cards are released per day you actually study: the daily limit minus those already introduced today (`first` on a card's record). Reviews due on their scheduled day and "Again" retests are never held back; only reviews that are already overdue come back at a steady pace, oldest first, at max(20, half your biggest recent day) a day (`bk` marks those answered today). `studyPlan()` / `plannedDayFor()` are the single source for the queue, counts, calendar and streak.

A pack's ⋮ menu has **Catch up…** (also in Edit): **Reschedule from today** sets the new-card pace and spreads overdue reviews over the coming days, keeping every card's history and your streak, and can be undone for 14 days. **Reset this pack's progress** wipes schedule, history and streak but keeps card edits, notes and settings.

## Flights and time zones

Offline: `sw.js` saves the app, its libraries and the Latin fonts; the app enters straight away when the device reports it's offline (using the saved login) and never waits more than a few seconds on a dead connection. Every save marks `retainiac-sync-dirty-v1` first and clears it only when the cloud confirms, and the next online visit pushes it. Settings → **Check offline readiness** lists what's missing.

Time zones: the study day is the UTC date (see DATE HELPERS), so a zone change can't move today's date. To cover the stretch of time between two sessions growing past a UTC midnight, the first session after the device's zone offset changes gets one extra day of streak slack (`streak.lastTz`), and a last-study date ahead of today (clock set back) never breaks or inflates the streak.

## Daily budget and learning steps

**Daily card budget** (Edit pack, default 80, 0 = none): new cards only get the room the day's reviews leave inside it, so a heavy review day releases fewer or no new cards instead of snowballing. Reviews due on schedule are never held back. The review total is the same whether reviews are waiting or done (`studyPlan().reviewLoad`), so the allowance doesn't shift while you study; the Today strip says when new cards are limited. The calendar's projection of future new cards still assumes the full daily limit.

**Learning steps** (`applyGrade`): a new card, or one that lapsed, stays in today's session as a pending card (reps 0) and returns a few cards later until recalled: a new card needs one more successful recall after its first sight (two after an Again), a lapsed card one, and Easy graduates at once. `r.ls` counts recalls still owed. Only on graduating does it get its normal 1-day interval, so a card isn't tested once and then forgotten by tomorrow. Cards saved before this existed behave as before.

