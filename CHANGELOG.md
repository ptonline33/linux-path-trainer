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
