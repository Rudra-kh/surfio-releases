# Surfio

**Your internet life, wrapped.**



https://github.com/user-attachments/assets/75ef335a-b74b-4844-8f1c-4aa7676c0bcf



A 100% local Chrome extension (Manifest V3) that turns your browsing history — or a Google Takeout `History.json` — into recaps, heatmaps, Surf DNA, local roasts, a 12-slide Rewind, and shareable Surf Cards. No accounts, no servers, no tracking.

![Surfio Overview dashboard](docs/screenshots/surfboard.png)

![Surfio 12-slide Rewind](docs/screenshots/rewind.png)

## Features
- **Full 1-Year Wrap:** Chrome stores ~90 days locally. Use **Import History.json** (from `takeout.google.com`) to view a full year in memory with zero uploads — or enable the opt-in **Local yearly archive** in Settings.
- **Surfboard & Heatwave:** Recorded visits, unique domains, streaks, late-night share, daily/hourly charts, 7 × 24 and calendar heatmaps.
- **Surf DNA & Roast My Surf:** 12 browsing personalities with match scores, top signal, runner-up trait, and **75** local roasts (*Friendly*, *Sarcastic*, *Savage*).
- **12-Slide Rewind:** Animated story player with keyboard/swipe navigation, **Hide site names** mode, and autoplay.
- **Surf Cards:** Square (`1080×1080`) and Story (`1080×1920`) PNG exports with privacy redaction and **6 refreshable social captions**.
- **Guided Tour & Holiday Theme:** Built-in spotlight **Tour**, **How to** guide, `google.com` excluded by default (restorable in Site rules), and an automatic **Dec 20 – Jan 5 snow theme** with a gliding Santa sleigh (click for Jingle Bells).

## How to Install (Chrome / Edge / Brave)

### From a Release (Easiest)
1. Download and unzip **`surfio-1.0.0.zip`** from [Releases](https://github.com/Rudra-kh/surfio-releases/releases).
2. Open **`chrome://extensions`** in Chrome.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the unzipped folder containing `manifest.json`.
5. Pin **Surfio** from the puzzle-piece Extensions icon and click it to start.

### From Source
Requires Node.js 24+ (or `>=22.12.0`).
```powershell
npm.cmd ci
npm.cmd run build
```
Then load **`dist/`** using steps 2–5 above.

### Updating
Replace the folder contents (or re-run `npm.cmd run build`), then click the **reload** arrow on Surfio at `chrome://extensions`.

## Privacy
Everything runs locally with `connect-src 'none'`. History access is optional and read-only. Full URLs, paths, titles, and search queries are never stored or transmitted. See [PRIVACY.md](PRIVACY.md) for details.

## Development
| Command | Purpose |
| --- | --- |
| `npm.cmd run dev` | Local preview with synthetic demo data |
| `npm.cmd test` | Run Vitest unit tests |
| `npm.cmd run build` | Type-check, build `dist/`, and run package guards |
| `npm.cmd run test:e2e` | Run Playwright end-to-end tests |
| `npm.cmd run screenshots` | Regenerate demo screenshots in `docs/screenshots/` |
