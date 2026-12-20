# Linux Path Trainer

Hands-on Linux exercises to follow along with [linux-path.com](https://linux-path.com), tailored to this machine (Omarchy/Arch, bash, systemd).

**Focus:**
- Use the terminal properly (navigation, files, text-fu, pipes, grep)
- Understand how Linux works on this machine (users, permissions, processes, systemd, logs, filesystem, networking)
- Be job-ready at an **Application Support (Operations)** level (triage, logs, services, ports, disk, incidents)

## What's inside

- `EXERCISES.md` — full exercise pack (36 exercises across 12 modules) with clear steps, expected output, "check yourself", and 2 journal questions per module.
- `public/` — an offline-friendly PWA with Aetheria-themed styling. Each module opens in a focused lesson dialog: work through one exercise at a time, then answer two journal questions. Checkboxes, notes, and journal answers are saved in your browser. The Install button is always visible; it uses the browser's install prompt when available and shows manual install instructions otherwise.

## Run the PWA locally

The PWA loads `data/exercises.json` via `fetch`, so serve it over HTTP (not `file://`):

```bash
cd /home/ptalwar/Projects/linux-path-trainer/public
python3 -m http.server 8010
# open http://localhost:8010
```

Or just open the markdown:

```bash
less /home/ptalwar/Projects/linux-path-trainer/EXERCISES.md
```

## Safety

- Practice in `/tmp/opencode/lab` or your home directory.
- Read every command before running it, especially anything with `sudo`.
- Don't run destructive commands (`rm -rf`, `mkfs`, `dd`, partition edits) against real system paths.

## Suggested pace

- Week 1: Modules 1-3 (navigation, files, text-fu)
- Week 2: Modules 4-6 (permissions, users, processes)
- Week 3: Modules 7-9 (systemd/logs, disk, networking)
- Week 4: Modules 10-12 (troubleshooting, scenarios, capstone)
