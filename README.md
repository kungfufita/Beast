# BEAST — Train / Fuel / Log

A installable workout + diet tracker PWA. Log lifts, track weight/set progression
over time, see your history, get flagged when it's time to add weight, and edit
your training plan — including a built-in 3-day/week full-body split and the
original 6-day BEAST split.

## Install on your phone (e.g. a Pixel)

1. Host this folder somewhere over HTTPS — the easiest option is GitHub Pages:
   repo **Settings → Pages → Deploy from a branch**, pick this branch and the
   `/ (root)` folder, save. GitHub Pages serves `index.html` at the site root.
2. Open the site URL in Chrome on your phone.
3. Tap the **⋮** menu → **Add to Home screen** (Chrome will usually also show an
   install banner automatically). The app installs with its own icon and opens
   full-screen, no browser chrome.
4. It keeps working offline — a service worker caches the app shell — and all
   your data stays on-device in `localStorage`.

You can also just open `index.html` directly for local testing, but installability
and offline caching require it to be served over `http(s)://` (service workers
don't run from `file://`).

## Features

- **Two BEAST programs**: the original 6-day body-part split, and a 3-day/week
  full-body split (Mon/Wed/Fri style). Switch between them any time in Setup —
  each keeps its own exercise list, and shared lifts (e.g. Squat, Bench) share
  progression history across both.
- **Progression tracking**: every logged set is saved to history per exercise,
  with a top-set sparkline and PR list in Stats.
- **Session history**: a date-by-date log of everything you've done, expandable
  per day.
- **Add-weight flag**: when you hit the top of your target rep range on every
  set last time, the exercise gets flagged (⬆) as a cue to bump the weight.
- **Editable plan**: rename exercises, change set counts, add or remove
  exercises per day, or reset a plan back to BEAST defaults — all in Setup.
- **Diet targets**: calorie/macro targets driven off bodyweight and training
  phase (Lean/Bulk/Cut).
- **Track tab**: a plank-hold timer with history/best time, and a simple
  personal log (count + history) for another private metric — both behind
  the app lock below.
- **App lock**: a 4-digit code (default `4321`, changeable in Setup) gates
  the whole app on every open. It's a casual screen lock, not encryption —
  data in `localStorage` is still plain text to anyone with device/dev-tools
  access.

## Files

- `index.html` — the app (single-file UI + logic)
- `manifest.json` — PWA manifest (name, icons, display mode)
- `sw.js` — service worker for offline app-shell caching
- `icons/` — app icons (192×192, 512×512)

All data is stored locally on-device only — nothing is sent to a server.
