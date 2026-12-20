# Changelog

## 2026-12-19 — Make PWA Install button always visible with fallback instructions

**Project:** `linux-path-trainer`

### What was done (plain English)
- The Install button was hidden unless Chrome fired `beforeinstallprompt`, so it looked missing in browsers that do not send that event (or when the browser had already decided not to offer it).
- The button now always shows. If the browser supports a one-click install prompt it runs; otherwise it opens a short note explaining how to install from the browser menu.

### Technical details
- `public/index.html`: removed `hidden` from `#installBtn`, added `#installToast` help panel and dismiss button, and rewrote `setupInstall()` so the button is visible by default, uses `deferredPrompt` when available, and falls back to instructions.
- `public/sw.js`: cache bumped `linux-path-trainer-v3` → `linux-path-trainer-v4`.
- `README.md` updated to describe the always-visible button.

### Verification
- Extracted inline JavaScript and ran `node --check` — syntax OK.
- Loaded in headless Chromium: `#installBtn` is visible and clicking it reveals `#installToast` when no install prompt is available.

## 2026-12-19 — Aetheria theme, focused lesson dialog, install button, clearer exercises, journal prompts

**Project:** `linux-path-trainer`

### What was done (plain English)
- Changed the whole look to match the Aetheria Omarchy theme currently running on this machine (dark plum background with red/coral, teal, lime, and orange accents).
- Changed the workflow so a module opens in a focused, full-screen lesson dialog. You move through one exercise at a time instead of scrolling one giant accordion; at the end of each module there are two journal questions.
- Added a PWA Install button that appears only when the browser says the app can be installed.
- Reworked all 36 exercises to be clearer for a beginner: each step now has a plain instruction, a single command to type, what you should see, and a short explanation; added a “by the end you can” outcome to every exercise.
- Added two journal questions to every module (24 total) to check understanding in your own words.

### Technical details
- `public/index.html`: complete rewrite with Aetheria CSS variables, native `<dialog>` lesson view with exercise navigation, journal panel, per-exercise notes, copy buttons, progress tracking, search/todo filter, and `beforeinstallprompt` install flow.
- `public/data/exercises.json`: added `outcome` to all 36 exercises, `journalQuestions` to all 12 modules, rewrote/clarified 40 expected outputs, removed three “echo an explanation” pseudo-steps, and added explanatory notes to compound commands.
- `EXERCISES.md`: regenerated from the JSON so the markdown and app stay in sync (now includes outcomes and journal questions).
- `public/manifest.webmanifest`: `theme_color` `#BE3F50`, `background_color` `#0e091d`; `public/sw.js`: cache bumped to `linux-path-trainer-v3`; `README.md` updated for the dialog workflow.
- Storage key moved to `linux-path-trainer-v3` with automatic migration of old `done`/`notes` data.

### Verification
- `python3 -m json.tool public/data/exercises.json` passed; confirmed 12 modules, 36 exercises, 2 journal questions per module, and no generic placeholder expectations.
- Extracted inline JavaScript and ran `node --check` — syntax OK.
- Served `public/` on port 8010 and loaded in headless Chromium: 12 module cards rendered, dialog opened with 4 nav items, 6 steps and 5 copy buttons in exercise 1, journal view showed 2 textareas, journal answer saved to localStorage, and the dialog closed on “Finish module”.
- Confirmed no browser console errors in headless Chromium.

## 2026-12-18 — Created Linux Path Trainer (exercises + PWA)

**Project:** `linux-path-trainer`

### What was done (plain English)
- Created a new local companion project for following along with https://linux-path.com.
- Wrote a 12-module, 40-exercise hands-on pack focused on real terminal use on this Omarchy/Arch machine and job-ready Application Support (Operations) skills (navigation, text-fu, permissions, users/sudo, processes, systemd/journalctl, disk/filesystem, networking, troubleshooting, incident scenarios, capstone).
- Built a small offline-friendly PWA to track progress (checkboxes + notes saved in browser localStorage) with a matching `EXERCISES.md`.

### Technical details
- New project: `/home/ptalwar/Projects/linux-path-trainer/`
- Content: `EXERCISES.md` (40 exercises) mapped to linux-path.com lesson slugs/chapters.
- PWA: `public/index.html`, `public/data/exercises.json`, `public/sw.js` (`linux-path-trainer-v1`), `public/manifest.webmanifest`, `public/icons/icon.svg` (+ fallback PNGs).
- Exercises tailored to this machine context: Omarchy/Arch, bash, systemd, pacman, journalctl.

### Verification
- `python3 -m json.tool public/data/exercises.json` validated JSON.
- Served `public/` locally with `python3 -m http.server` and confirmed `index.html`, `data/exercises.json`, `sw.js`, `manifest.webmanifest` returned HTTP 200.

## 2026-12-18 — Simplified beginner exercises + modern PWA + GitHub/Vercel deploy

**Project:** `linux-path-trainer`

### What was done (plain English)
- Rewrote the exercises to be simpler and more beginner-friendly: clear step-by-step instructions, exact commands to type, what you should see, plain-English notes, common mistakes, and “check yourself” prompts.
- Rebuilt the web app as a modern, vibrant PWA (dark gradient UI, module cards, copy-command buttons, progress tracking, notes, search, todo filter). Progress/notes are saved locally in the browser.
- Published the project to GitHub and deployed to Vercel.

### Technical details
- Exercise data: `public/data/exercises.json` (12 modules, 36 beginner exercises) with structured steps (`text/cmd/expect/note`), `why`, `observe`, `check`, `mistakes`, `terms`.
- Markdown: `EXERCISES.md` regenerated from the same content.
- PWA: `public/index.html` (modern UI), `public/sw.js` bumped to `linux-path-trainer-v2`, `public/manifest.webmanifest` theme updated.
- GitHub: `https://github.com/ptonline33/linux-path-trainer` (master).
- Vercel: `https://linux-path-trainer.vercel.app` (production, aliased).

### Verification
- `python3 -m json.tool public/data/exercises.json` passed.
- Local serve returned HTTP 200 for `index.html`, `data/exercises.json`, `sw.js`, `manifest.webmanifest`, `icons/icon.svg`.
- `vercel deploy --prod --yes` completed and aliased to `https://linux-path-trainer.vercel.app`.
