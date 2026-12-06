# BoatRun Viewer - instructions for Claude

The Viewer is the live squad map for spectators (parents, supporters, coaches on the bank).
It shows each boat's position, pace and stroke rate while a squad is on the water. It is one
single-file page, `index.html` (Leaflet map), served at https://viewer.boatrun.au.

BoatRun is a rowing app for rowers, coxes and coaches. David is the only developer and a
competitive masters sculler. He has basic coding skills.

## How to work with David
- Keep answers short and plain. Skip explanations unless he asks.
- One feature or fix at a time. Don't bundle unrelated changes.
- Edit the files directly. Never hand him snippets or line numbers.
- Tell him when a Cloudflare Worker or the Firebase database rules would need to change.
  Those live in the private `BoatRun-metrics` repo (`backend/`) and he deploys them himself.

## This repo
- **Public.** Anyone can read every file. Never put Metrics code, Worker code, keys or
  anything private here.
- **Every push to `main` goes live.** `.github/workflows/deploy.yml` runs
  `scripts/build.js`, which obfuscates the inline scripts and publishes `dist` to GitHub
  Pages. Never push or merge to `main` unless David asks.
- `scripts/build.js` skips `CLAUDE.md` and `.claude`, so these instructions are never put on
  the website. Keep it that way.
- Data comes from the Firebase Realtime Database
  (`https://boatrun-default-rtdb.asia-southeast1.firebasedatabase.app`) and the
  `boatrun-squad` Worker (`https://boatrun-squad.davidmacready74.workers.dev`). The phone
  app (Metrics) writes the live data. Don't change the data format here without changing
  Metrics to match.

## Rules
- The Viewer is always fully free. No Pro gating, no sign-in needed: a link and a squad code.
- It is watched on phones on the bank and on big screens. Keep text large and high contrast.
  No grey labels.
- After editing, syntax-check every inline `<script>` (extract and run `node --check`), and
  test in a headless browser (Playwright + Chromium) when you can: load the page, drive the
  feature, take screenshots, and check there are no page errors.
- Make exact, small replacements. Don't reformat or reorder code you didn't need to change.
- Keep the dated comments style: `/* 6 Dec: why this is here */`.
- Commit each finished change with a short message saying what changed. Don't push unless asked.

## Never commit
Keys and passwords: `*.jks`, `*.keystore`, `keystore.properties`, `*.p8`, `.env`, API keys.
If one turns up in `git status`, stop and tell David.
