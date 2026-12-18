# Changelog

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
