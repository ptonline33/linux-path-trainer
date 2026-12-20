# Linux Path Trainer — Beginner Exercises

Companion exercises to follow along with [linux-path.com](https://linux-path.com).

**Goal:** learn the Linux terminal step by step, understand how this machine works, and become job-ready for **Application Support (Operations)**.

> **Safe practice rule:** work in `/tmp/opencode/lab`. Read every command before pressing Enter, especially anything with `sudo`. Never run destructive commands on real system files.

## How to use
1. Open the trainer in your browser and choose a module — it opens in a focused lesson dialog.
2. Follow one exercise at a time in your real terminal. Type each command yourself.
3. Compare what you see with “What you should see”.
4. Mark the exercise done, and write a short note if something was confusing.
5. At the end of the module, answer the two journal questions in your own words.

## This machine
- Made for this machine: Omarchy (Arch-based Linux), bash shell, systemd. Commands also work on most Linux systems; package/service names may differ.

---

## Module 1 — Getting Started: Know Your Machine

**Goal:** Learn what system you are using and how to get help. This is the first thing every support person does.

**linux-path.com lessons:** linuxhistory, choosingalinuxdistribution, debian, archlinux

### M1E1 — Who am I and what machine is this?

**By the end you can:** Identify your username, OS, kernel, and shell from a fresh terminal.

**Why this matters:** Before fixing anything, you need to know: what computer is this, what OS, and who are you logged in as.

**Steps**
1. Open your terminal. You should see a prompt where you can type commands. The prompt usually ends with `$`.
   - What you should see: A blinking cursor after a prompt like `ptalwar@omarchy:~$`
   - Note: The `$` you see is the prompt — it is not part of the command you type.
2. Find out your username (who you are logged in as).
   - Command: `whoami`
   - What you should see: ptalwar (or your username)
   - Note: This is your Linux user account name.
3. See your current folder (called the 'working directory').
   - Command: `pwd`
   - What you should see: Something like `/home/ptalwar`
   - Note: `pwd` means Print Working Directory.
4. See what operating system you are running.
   - Command: `cat /etc/os-release`
   - What you should see: Lines showing NAME=Omarchy, ID=omarchy etc.
   - Note: This file describes your Linux distro.
5. See kernel and system info.
   - Command: `uname -a`
   - What you should see: One long line with Linux, kernel version, x86_64...
   - Note: The kernel is the core of Linux. `-a` means 'show all'.
6. See your default shell (the program that reads your commands).
   - Command: `echo $SHELL`
   - What you should see: /usr/bin/bash
   - Note: `bash` is the most common shell.

**What to notice:** This machine is Omarchy (Arch-based Linux) using bash. Your answers may differ slightly, but the commands work on almost any Linux.

**Check yourself:** Say this out loud/in notes: 'I am <user> on <OS> using <shell>, kernel <version>'.

**Common mistakes:**
- Don't type the `$` — that symbol just represents the prompt.
- Commands are case-sensitive: `PWD` is not the same as `pwd`.

**Terms:** terminal, shell, directory, kernel, distro

### M1E2 — How to get help (the most important skill)

**By the end you can:** Find help for a command with `man`, `whatis`, `which`, and `--help`.

**Why this matters:** You will not remember every command. Good operators know how to find answers quickly.

**Steps**
1. Open the manual for the `ls` command.
   - Command: `man ls`
   - What you should see: A help page opens. Use arrow keys or Page Up/Down to move.
   - Note: Press `q` to quit the manual and return to the prompt.
2. Search manual page names/descriptions for a keyword.
   - Command: `man -k directory | head`
   - What you should see: A list of commands related to directories.
   - Note: `man -k` is like searching the manual index.
3. See a short description of a command.
   - Command: `whatis ls`
   - What you should see: ls (1) - list directory contents
4. Find where a command lives on disk.
   - Command: `which ls`
   - What you should see: /usr/bin/ls (or similar)
5. Try built-in help (works for many commands).
   - Command: `ls --help | head -15`
   - What you should see: A short usage summary.
   - Note: `| head` shows only the first lines so the output stays readable.

**What to notice:** When stuck: try `man <command>`, then `<command> --help`, then search the web. On this machine you can also use linux-path.com lessons.

**Check yourself:** Use `man` to find what the `-l` option does for `ls`.

**Common mistakes:**
- If `man` opens, don't panic — press `q` to exit.
- The `| head` shows only the first lines so output doesn't flood your screen.

**Terms:** man page, option/flag

### M1E3 — Terminal basics: typing safely and fixing mistakes

**By the end you can:** Type, repeat, and cancel commands without making mistakes.

**Why this matters:** Small typing habits save you from big mistakes.

**Steps**
1. Type this and press Enter.
   - Command: `echo hello`
   - What you should see: hello
   - Note: `echo` simply prints text back to you.
2. Use Tab completion. Type `ech` then press the Tab key (do not press Enter yet).
   - What you should see: It completes to `echo` (or shows options).
   - Note: Tab completion prevents typos.
3. Try command history. Press the Up Arrow key once.
   - What you should see: Your previous command appears (`echo hello`).
   - Note: Press Enter to run it again, or Down Arrow to go back.
4. See your recent commands.
   - Command: `history | tail -10`
   - What you should see: A numbered list of recent commands.
5. Practice cancel/clear: type `echo this is a mistake` but DO NOT press Enter. Then press Ctrl+U.
   - What you should see: The line is cleared.
   - Note: Ctrl+U clears the current line. Ctrl+C cancels a running command.

**What to notice:** The terminal is forgiving if you learn these shortcuts: Tab, Up Arrow, Ctrl+U, Ctrl+C, `q` to quit pagers.

**Check yourself:** Clear a typed command without running it. Then re-run the last command using Up Arrow.

**Common mistakes:**
- Ctrl+C stops a running command; it does not 'copy' in the terminal.
- Ctrl+L clears the screen (or type `clear`).

**Terms:** prompt, tab completion, history

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. In your own words, what is the difference between the kernel, the distribution, and the shell?
2. When you meet a command you do not recognize, what two things can you check before asking someone else?

---

## Module 2 — Moving Around Files and Folders

**Goal:** Learn to move around the Linux filesystem and look inside files. This is like learning to walk before you run.

**linux-path.com lessons:** theshell, printworkingdirectorypwdcommand, changedirectorycdcommand, listdirectorieslscommand, touchcommand, filecommand, catcommand, lesscommand

### M2E1 — Where am I? (pwd, ls, cd)

**By the end you can:** Move between `/`, `/etc`, and your home folder and always know where you are.

**Why this matters:** On servers you usually have no mouse/desktop — only the terminal. You must know where you are.

**Steps**
1. Show your current folder.
   - Command: `pwd`
   - What you should see: /home/ptalwar
   - Note: You start in your home folder.
2. List files/folders here.
   - Command: `ls`
   - What you should see: Names like Desktop, Projects, etc. (may vary)
   - Note: ls = list.
3. List with more detail.
   - Command: `ls -la`
   - What you should see: A longer list including hidden files that start with `.`
   - Note: `-l` = long details, `-a` = show all (including hidden).
4. Go to the root of the whole system.
   - Command: `cd /`
   - What you should see: Prompt may change to show `/`
   - Note: `/` is the top-level folder (root). Everything starts here.
5. Confirm where you are and look around.
   - Command: `pwd && ls`
   - What you should see: `/` and folders like etc, home, var, usr, tmp
   - Note: `&&` runs the next command only if the first one succeeds.
6. Go into /etc (system configuration files).
   - Command: `cd /etc`
   - What you should see: Your prompt now shows `/etc`, and `pwd` would print `/etc`.
7. See a few files there.
   - Command: `ls | head`
   - What you should see: A few config file names
   - Note: `| head` shows only the first lines so the output stays readable.
8. Go back to your home folder.
   - Command: `cd ~`
   - What you should see: Your prompt shows your home folder, and `pwd` would print `/home/<you>`.
   - Note: `~` is a shortcut for your home folder.
9. Confirm.
   - Command: `pwd`
   - What you should see: /home/ptalwar
10. Jump back to the previous folder.
   - Command: `cd -`
   - What you should see: Prints /etc and moves you there
   - Note: `cd -` toggles between last two folders.

**What to notice:** Key locations: `/` root, `/home/<user>` your files, `/etc` config, `/var/log` logs, `/tmp` temporary files.

**Check yourself:** Starting from `/var/log`, move to `/etc` using: `cd ../../etc` (a relative path). Then return home with one command.

**Common mistakes:**
- If you get 'No such file or directory', check spelling and use `pwd` to see where you are.
- `cd` with no arguments takes you home.

**Terms:** path, root, home, relative path, absolute path

### M2E2 — Look inside files safely

**By the end you can:** Read small and large files with `cat`, `less`, `head`, and `tail`.

**Why this matters:** In support work you read config files and logs all day. Use safe viewers for big files.

**Steps**
1. Create a practice folder for this course (safe place).
   - Command: `mkdir -p /tmp/opencode/lab && cd /tmp/opencode/lab`
   - What you should see: You are now in `/tmp/opencode/lab`; `pwd` prints that path.
   - Note: `mkdir -p` creates the folder (and parents) if missing. No error if it exists.
2. Create a small practice file.
   - Command: `echo 'Hello Linux learner' > hello.txt`
   - What you should see: No output on screen — the text is now inside `hello.txt`.
   - Note: `>` puts text into a file (creates or replaces it).
3. Show the file contents.
   - Command: `cat hello.txt`
   - What you should see: Hello Linux learner
   - Note: `cat` prints a file. Fine for small files.
4. See what kind of file something is.
   - Command: `file /etc/os-release`
   - What you should see: ASCII text (or similar)
5. Look at a system file safely with `less`.
   - Command: `less /etc/services`
   - What you should see: A scrollable view opens
   - Note: Use arrows to move, `/ssh` then Enter to search, `n` for next match, `q` to quit.
6. Show first 5 lines of a file.
   - Command: `head -n 5 /etc/passwd`
   - What you should see: First 5 lines
7. Show last 5 lines of a file.
   - Command: `tail -n 5 /etc/passwd`
   - What you should see: Last 5 lines

**What to notice:** Use `cat` for small files, `less` for big files/logs, `head`/`tail` for quick peeks.

**Check yourself:** Open `/etc/services` in `less`, search for `ssh`, then quit.

**Common mistakes:**
- Never `cat` a huge log file — it will flood your terminal. Use `less` or `tail`.
- To exit `less`, press `q`.

**Terms:** cat, less, head, tail

### M2E3 — Create, copy, move, delete (safely!)

**By the end you can:** Create, copy, move, and delete practice files without touching real data.

**Why this matters:** You need to manage files, but you must avoid deleting the wrong thing.

**Steps**
1. Make sure you're in the practice area.
   - Command: `cd /tmp/opencode/lab && pwd`
   - What you should see: /tmp/opencode/lab
   - Note: `&&` runs the next command only if the first one succeeds.
2. Make some folders.
   - Command: `mkdir -p inbox outbox archive`
   - What you should see: No output; three empty folders now exist.
3. Create empty files.
   - Command: `touch inbox/note1.txt inbox/note2.txt inbox/note3.txt`
   - What you should see: No output; three empty files now exist inside `inbox`.
   - Note: `touch` creates an empty file if it doesn't exist.
4. Put some text in one file.
   - Command: `echo 'important message' > inbox/note1.txt`
   - What you should see: No output; `note1.txt` now contains your message.
5. Copy a file.
   - Command: `cp inbox/note1.txt outbox/`
   - What you should see: No output; a copy is now in `outbox/` and the original is still in `inbox/`.
   - Note: `cp` = copy. Original stays.
6. Move (rename/move) a file.
   - Command: `mv inbox/note2.txt archive/`
   - What you should see: No output; `note2.txt` is now in `archive/` and gone from `inbox/`.
   - Note: `mv` moves it. It's gone from inbox.
7. List everything recursively.
   - Command: `ls -R`
   - What you should see: Shows inbox, outbox, archive contents
8. Delete one file (with confirmation prompt).
   - Command: `rm -i inbox/note3.txt`
   - What you should see: Asks: remove ...? Type `y` and Enter to confirm.
   - Note: `-i` asks before deleting. Good habit.
9. Try to remove a folder the wrong way (safe to fail).
   - Command: `rm archive`
   - What you should see: Error: rm: cannot remove 'archive': Is a directory
10. Remove a folder and its contents (be careful!).
   - Command: `rm -r archive`
   - What you should see: No output; the `archive` folder and its contents are deleted.
   - Note: `-r` means recursive (folder + contents). Only use when you're sure.

**What to notice:** Copy = `cp`, move/rename = `mv`, delete = `rm`. Deleting is permanent (no recycle bin). Practice in `/tmp/opencode/lab` only.

**Check yourself:** What's the difference between `cp` and `mv`? What does `rm -i` do?

**Common mistakes:**
- Double-check `pwd` before `rm`.
- Avoid `rm -rf` unless you are 100% sure of the path.
- `mv` can also rename: `mv old.txt new.txt`.

**Terms:** copy, move, delete, recursive

### M2E4 — Find files and commands

**By the end you can:** Locate config files and find which program a command runs.

**Why this matters:** When something is broken, you need to find config files, logs, or programs.

**Steps**
1. Find files named like '*.conf' under /etc (only 2 levels deep).
   - Command: `find /etc -maxdepth 2 -name '*.conf' | head`
   - What you should see: A short list of .conf files
   - Note: `| head` shows only the first lines so the output stays readable.
2. Find where a program is installed.
   - Command: `which python3`
   - What you should see: /usr/bin/python3 (or similar)
3. Another way to identify a command.
   - Command: `type ls`
   - What you should see: ls is aliased to ... OR ls is /usr/bin/ls
4. Find files by name pattern in your practice area.
   - Command: `find /tmp/opencode/lab -name '*.txt'`
   - What you should see: Lists your .txt files

**What to notice:** `find` searches for files. `which`/`type` tells you which program will run.

**Check yourself:** Find all files under `/etc` whose name contains `ssh` (limit depth to 3). Command: `find /etc -maxdepth 3 -name '*ssh*'`

**Common mistakes:**
- `find` can print 'Permission denied' for protected folders — that's normal. Add `2>/dev/null` to hide errors.

**Terms:** find, which, type

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. Why is `pwd` the first command to run when you are unsure where you are?
2. Explain `cp`, `mv`, and `rm` in one sentence each — and why is `rm -i` safer than plain `rm`?

---

## Module 3 — Reading Output and Finding Problems (Text-Fu)

**Goal:** Learn to filter command output and find useful lines in logs. This is daily work in application support.

**linux-path.com lessons:** stdoutstandardoutredirect, pipeteeredirect, grepcommand, cutcommand, sortcommand, uniquniquecommand, headcommand, tailcommand

### M3E1 — Save command output to a file

**By the end you can:** Save normal output and error messages to files, and read exit codes.

**Why this matters:** During incidents you often need to save evidence (what you saw) into a file for a ticket.

**Steps**
1. Make a practice folder.
   - Command: `mkdir -p /tmp/opencode/lab && cd /tmp/opencode/lab`
   - What you should see: You are in `/tmp/opencode/lab`, ready to create practice files.
   - Note: `&&` runs the next command only if the first one succeeds.
2. Save output to a file (overwrites the file).
   - Command: `echo 'first line' > out.txt`
   - What you should see: No output; `out.txt` contains “first line”.
   - Note: `>` sends output to a file instead of the screen.
3. Add another line (append).
   - Command: `echo 'second line' >> out.txt`
   - What you should see: No output; `out.txt` now has a second line.
   - Note: `>>` adds to the end without erasing.
4. Check the file.
   - Command: `cat out.txt`
   - What you should see: first line
second line
5. Capture an error message too.
   - Command: `ls /nope 2> err.txt`
   - What you should see: (no output on screen, because error went to file)
   - Note: `2>` captures errors (stderr).
6. See the error.
   - Command: `cat err.txt`
   - What you should see: ls: cannot access '/nope': No such file or directory
7. Check the exit code of the last command (0 = success, non-zero = problem).
   - Command: `echo $?`
   - What you should see: 2 (or another non-zero number)
   - Note: `echo $?` prints the exit code of the command you just ran. `0` means success.
8. Now run a successful command and check exit code.
   - Command: `ls /tmp >/dev/null && echo $?`
   - What you should see: 0
   - Note: `&&` runs the next command only if the first one succeeds.

**What to notice:** `>` overwrite, `>>` append, `2>` error output. Exit code `0` means success.

**Check yourself:** Create a file with 3 lines using `echo` and `>>`, then show it with `cat`.

**Common mistakes:**
- One `>` can erase a file's contents. Be careful.
- `$?` only shows the exit code of the *most recent* command.

**Terms:** stdout, stderr, exit code, redirect

### M3E2 — Pipes and grep: find the line you need

**By the end you can:** Filter command output with pipes and `grep` to find exact lines.

**Why this matters:** Logs can be thousands of lines. You need to filter to the important ones.

**Steps**
1. See how many users exist on the system.
   - Command: `cat /etc/passwd | wc -l`
   - What you should see: A number
   - Note: The pipe `|` sends the file contents into `wc -l`, which counts lines.
2. Find the line for root.
   - Command: `grep root /etc/passwd`
   - What you should see: root:x:0:0:...
3. Understand the pipe `|`: it sends output of one command into the next.
   - Command: `cat /etc/passwd | grep bash`
   - What you should see: Lines of users that use bash
4. Case-insensitive search (ignores upper/lower case).
   - Command: `grep -i 'error' /var/log/pacman.log 2>/dev/null | tail -10`
   - What you should see: Matching lines (or none)
   - Note: `-i` = ignore case. Very useful for logs.
5. Show line numbers.
   - Command: `grep -n 'root' /etc/passwd`
   - What you should see: 1:root:...
6. Invert match (show lines that do NOT match).
   - Command: `grep -v '^#' /etc/pacman.conf | head`
   - What you should see: Non-comment lines
   - Note: `^#` means 'lines starting with #'.
7. Search running processes.
   - Command: `ps aux | grep bash | head`
   - What you should see: Processes containing bash
   - Note: `| head` shows only the first lines so the output stays readable.

**What to notice:** A pipe `|` connects commands. `grep` finds matching lines. This combo is the #1 log-analysis tool.

**Check yourself:** Count how many non-empty, non-comment lines are in `/etc/pacman.conf`: `grep -v '^#' /etc/pacman.conf | grep -v '^$' | wc -l`

**Common mistakes:**
- `grep pattern file` is the same as `cat file | grep pattern` (the first is simpler).
- If grep finds nothing, it returns exit code 1 — that doesn't always mean an error.

**Terms:** pipe, grep, filter

### M3E3 — Sort and count (find the most common thing)

**By the end you can:** Count and rank repeated values in command output.

**Why this matters:** In ops you often ask: which error happens most? which IP is noisy? which user has many processes?

**Steps**
1. Show just usernames (first field) from /etc/passwd.
   - Command: `cut -d: -f1 /etc/passwd | head`
   - What you should see: root, bin, ...
   - Note: `-d:` means delimiter is colon. `-f1` means field 1.
2. See which shells are used and how many users use each.
   - Command: `cut -d: -f7 /etc/passwd | sort | uniq -c | sort -nr`
   - What you should see: Counts per shell, highest first
   - Note: Read left to right: cut the field, sort it, count duplicates, then sort by count (biggest first).
3. Count words/lines/chars.
   - Command: `wc -l /etc/passwd`
   - What you should see: Number of lines
4. Convert text to lowercase.
   - Command: `echo 'ERROR Failed' | tr 'A-Z' 'a-z'`
   - What you should see: error failed

**What to notice:** The pattern `... | sort | uniq -c | sort -nr | head` gives you top counts. Memorize it.

**Check yourself:** Which shell is used by the most accounts on this system?

**Common mistakes:**
- `uniq` only groups adjacent duplicates, so sort before uniq.
- Use `sort -n` for numeric sort, `-r` for reverse.

**Terms:** cut, sort, uniq, wc, tr

### M3E4 — Watch a log live (tail -f)

**By the end you can:** Watch a log grow live with `tail -f` and stop it safely.

**Why this matters:** During a deploy or incident you want to watch logs as they happen.

**Steps**
1. Create a fake app log.
   - Command: `mkdir -p /tmp/opencode/lab && : > /tmp/opencode/lab/app.log`
   - What you should see: No output; an empty `app.log` is ready in the practice folder.
   - Note: `: > file` empties/creates a file.
2. In this terminal, watch the log live (it will wait).
   - Command: `tail -f /tmp/opencode/lab/app.log`
   - What you should see: (cursor waits; no output yet)
   - Note: Leave this running.
3. Open a SECOND terminal. Add a log line.
   - Command: `echo "$(date -Is) INFO app started" >> /tmp/opencode/lab/app.log`
   - What you should see: No output in this terminal — the line was appended to the log.
4. Add a few more lines.
   - Command: `for i in 1 2 3; do echo "$(date -Is) INFO request=$i status=200" >> /tmp/opencode/lab/app.log; sleep 1; done`
   - What you should see: Lines appear in terminal 1 in real time
5. Add an error line.
   - Command: `echo "$(date -Is) ERROR request=99 status=500 msg=timeout" >> /tmp/opencode/lab/app.log`
   - What you should see: No output here; the ERROR line is now in the log file.
6. Go back to terminal 1 and stop the watcher with Ctrl+C.
   - What you should see: tail stops, prompt returns
7. Now filter only errors from the saved log.
   - Command: `grep ERROR /tmp/opencode/lab/app.log`
   - What you should see: The ERROR line

**What to notice:** `tail -f` follows new lines in real time. `grep` filters what matters. For systemd services you'll use `journalctl -f` similarly.

**Check yourself:** Finish with a command that shows only the ERROR line from the saved log.

**Common mistakes:**
- `tail -f` keeps running until you press Ctrl+C.
- Make sure you append (`>>`) not overwrite (`>`) when adding log lines.

**Terms:** tail -f, follow logs, real-time

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. A log has 10,000 lines. How would you find only the lines containing `error` and save them to a file?
2. What does `sort | uniq -c | sort -nr` do, and when would you use it?

---

## Module 4 — Permissions: Who Can Read/Write/Run

**Goal:** Understand Linux permissions so you can fix 'Permission denied' safely.

**linux-path.com lessons:** filepermissions, modifyingpermissions, ownershippermissions, umask

### M4E1 — Read permission strings

**By the end you can:** Read a permission string and say who can read, write, and execute.

**Why this matters:** 'Permission denied' is one of the most common issues in support.

**Steps**
1. Look at permissions of a normal file.
   - Command: `ls -l /etc/os-release`
   - What you should see: -rw-r--r-- 1 root root ... /etc/os-release
   - Note: Read the string in three chunks: owner, group, everyone else. `r` = read, `w` = write, `x` = execute.
2. Look at a protected file.
   - Command: `ls -l /etc/shadow`
   - What you should see: -rw------- (or similar), owner root
   - Note: Only root can read it — it contains password hashes.
3. Look at a directory's permissions.
   - Command: `ls -ld /tmp`
   - What you should see: drwxrwxrwt ...
   - Note: `d` means directory. `t` at the end is the sticky bit (special rule).
4. Use stat for a clear view.
   - Command: `stat /etc/os-release`
   - What you should see: Shows Access, Uid, Gid, and file type.

**What to notice:** Permissions control access. If a script won't run or a file can't be read, check permissions first.

**Check yourself:** Who can read `/etc/shadow`? What does `x` mean on a directory (hint: 'enter/traverse')?

**Common mistakes:**
- Directory `x` means you can enter it. Directory `r` means you can list names inside.
- Don't change permissions on system files to 'fix' access.

**Terms:** permissions, owner, group, execute

### M4E2 — Change permissions safely (practice folder only)

**By the end you can:** Change permissions in the practice folder with `chmod`.

**Why this matters:** You'll need to make scripts executable or protect files.

**Steps**
1. Go to practice folder.
   - Command: `mkdir -p /tmp/opencode/lab/perms && cd /tmp/opencode/lab/perms`
   - What you should see: You are in `/tmp/opencode/lab/perms`.
   - Note: `&&` runs the next command only if the first one succeeds.
2. Create a file and view permissions.
   - Command: `echo 'secret' > secret.txt && ls -l secret.txt`
   - What you should see: Shows default permissions
   - Note: `&&` runs the next command only if the first one succeeds.
3. Make it private (owner read/write only).
   - Command: `chmod 600 secret.txt && ls -l secret.txt`
   - What you should see: -rw-------
   - Note: `600` means the owner can read and write; group and everyone else get nothing.
4. Make a tiny script.
   - Command: `printf '#!/usr/bin/env bash\necho hello from script\n' > hello.sh`
   - What you should see: No output; a small script file named `hello.sh` was created.
5. Try to run it.
   - Command: `./hello.sh`
   - What you should see: Permission denied
   - Note: The file is not executable yet.
6. Add execute permission and run again.
   - Command: `chmod +x hello.sh && ./hello.sh`
   - What you should see: hello from script
   - Note: `&&` runs the next command only if the first one succeeds.

**What to notice:** `chmod` changes permissions. `+x` makes a file executable. Use numeric modes when you need exact control.

**Check yourself:** Make a file readable by everyone but writable only by owner. (answer: `chmod 644 file`)

**Common mistakes:**
- Practice chmod only in /tmp/opencode/lab.
- `chmod 777` is almost always the wrong fix — it gives everyone full access.

**Terms:** chmod, executable, numeric mode

### M4E3 — Fix a fake 'permission denied' problem

**By the end you can:** Diagnose and fix a fake “Permission denied” problem.

**Why this matters:** Practice a realistic troubleshooting flow.

**Steps**
1. Create a fake app config.
   - Command: `mkdir -p /tmp/opencode/lab/app && echo 'port=8080' > /tmp/opencode/lab/app/config.ini`
   - What you should see: No output; a practice config file with `port=8080` now exists.
   - Note: `&&` runs the next command only if the first one succeeds.
2. Break permissions.
   - Command: `chmod 000 /tmp/opencode/lab/app/config.ini`
   - What you should see: No output; the file now has no read or write permissions at all.
3. Try to read it (this simulates the error).
   - Command: `cat /tmp/opencode/lab/app/config.ini`
   - What you should see: Permission denied
4. Diagnose: check permissions.
   - Command: `ls -l /tmp/opencode/lab/app/config.ini`
   - What you should see: ---------- (no permissions)
5. Fix: give owner read/write, others read.
   - Command: `chmod 644 /tmp/opencode/lab/app/config.ini`
   - What you should see: No output; the file is readable again.
6. Verify.
   - Command: `cat /tmp/opencode/lab/app/config.ini`
   - What you should see: port=8080

**What to notice:** Troubleshooting pattern: see error -> check permissions with `ls -l` -> apply minimal fix -> verify.

**Check yourself:** A user says 'my script won't run'. What 2 commands do you try first? (hint: `ls -l script.sh`, `chmod +x script.sh`)

**Common mistakes:**
- Fix the minimum permission needed, not everything.
- Also check the directory permissions if you can't reach the file.

**Terms:** troubleshooting, least privilege

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. You see `-rw-r-----` on a file. Who can read it, who can write it, and who can run it?
2. Why is `chmod 777` usually the wrong fix for “Permission denied”? What would you check first instead?

---

## Module 5 — Users, Groups & sudo

**Goal:** Understand who you are, what groups give access, and how sudo works.

**linux-path.com lessons:** usersandgroups, rootuser, etcpasswdfile, etcgroupfile, usermanagementtools

### M5E1 — Who am I and what access do I have?

**By the end you can:** Check your user ID and group memberships with `id` and `groups`.

**Why this matters:** Access issues are common: 'I can't run this' / 'I can't read that folder'.

**Steps**
1. Show your username.
   - Command: `whoami`
   - What you should see: ptalwar
2. Show your user id, group id, and groups.
   - Command: `id`
   - What you should see: uid=..., gid=..., groups=... wheel ...
   - Note: Groups give permissions. On Arch, `wheel` usually means sudo access.
3. List your groups nicely.
   - Command: `groups`
   - What you should see: A space-separated list
4. See your account record.
   - Command: `getent passwd $USER`
   - What you should see: ptalwar:x:1000:...:/home/ptalwar:/bin/bash
   - Note: Fields: name:password-placeholder:uid:gid:comment:home:shell
5. See what sudo allows (may ask for password).
   - Command: `sudo -l`
   - What you should see: A list of allowed commands or (ALL : ALL) ALL

**What to notice:** Your identity (user + groups) controls what you can do. Always check `id` when debugging access.

**Check yourself:** Which group gives you admin/sudo power on this machine?

**Common mistakes:**
- `$USER` is a variable that means your username.
- If sudo asks for a password, that's normal; it's your own password.

**Terms:** user, group, uid, sudo, wheel

### M5E2 — Where user/group info is stored

**By the end you can:** Find user and group records in `/etc/passwd` and `/etc/group`.

**Why this matters:** Knowing these files helps you understand system accounts.

**Steps**
1. Look at the password/user database (safe to read).
   - Command: `head -n 5 /etc/passwd`
   - What you should see: 5 account lines
2. Look at group definitions.
   - Command: `head -n 10 /etc/group`
   - What you should see: group names with member lists
3. Find the wheel/sudo group members.
   - Command: `getent group wheel 2>/dev/null || getent group sudo 2>/dev/null`
   - What you should see: Shows who is in admin group
   - Note: `2>/dev/null` hides error messages so the useful lines are easier to see.
4. See root's account.
   - Command: `getent passwd root`
   - What you should see: root:x:0:0:...:/root:/bin/bash

**What to notice:** `/etc/passwd` lists users. `/etc/group` lists groups. `/etc/shadow` stores password hashes (root only) — don't expose it.

**Check yourself:** What shell does root use on this machine?

**Common mistakes:**
- Never edit these files by hand unless you really know what you're doing. Use user management commands instead.

**Terms:** /etc/passwd, /etc/group

### M5E3 — Using sudo safely

**By the end you can:** Run one command with `sudo` and drop the cached credential afterward.

**Why this matters:** sudo gives temporary admin power. Use it carefully.

**Steps**
1. Run a command as root using sudo.
   - Command: `sudo whoami`
   - What you should see: root (after password if asked)
2. See the difference without sudo.
   - Command: `whoami`
   - What you should see: ptalwar
3. Try to list root's home without sudo (should fail).
   - Command: `ls /root`
   - What you should see: Permission denied
4. Now with sudo.
   - Command: `sudo ls /root`
   - What you should see: Contents or empty (but no permission error)
5. Drop cached sudo credentials (good habit after admin work).
   - Command: `sudo -k`
   - What you should see: No output; sudo will ask for your password again next time.

**What to notice:** Use `sudo` only for the specific command that needs it. Don't stay as root all day.

**Check yourself:** Why is `sudo <one command>` safer than working as root all the time?

**Common mistakes:**
- Read the command before pressing Enter on a sudo command.
- `sudo -k` makes sudo ask for password again next time.

**Terms:** sudo, root, least privilege

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. What does `id` tell you, and why is it a useful first step for an access problem?
2. Why is `sudo <one command>` safer than staying logged in as root all day?

---

## Module 6 — Processes: What's Running

**Goal:** Find running programs, understand PIDs, and stop stuck processes safely.

**linux-path.com lessons:** monitorprocessespscommand, processsignals, killingprocesses, jobcontrol

### M6E1 — See what's running

**By the end you can:** List running processes and understand PIDs.

**Why this matters:** When an app is 'down' or 'slow', first check if its process exists.

**Steps**
1. See a snapshot of processes.
   - Command: `ps aux | head -15`
   - What you should see: Columns like USER PID %CPU %MEM ... COMMAND
   - Note: `| head` shows only the first lines so the output stays readable.
2. Find your own shell process.
   - Command: `echo $$ && ps -p $$ -o pid,ppid,user,cmd`
   - What you should see: Shows your shell PID and its parent PID
   - Note: `&&` runs the next command only if the first one succeeds.
3. Live process view (press q to quit).
   - Command: `top`
   - What you should see: A live updating table. Press `q` to exit.
4. Find processes by name.
   - Command: `pgrep -a bash | head`
   - What you should see: PIDs and commands containing 'bash'
   - Note: `| head` shows only the first lines so the output stays readable.

**What to notice:** Every running program is a process with a PID (process ID). `ps` is a snapshot, `top` is live.

**Check yourself:** What is the PID of your current shell? (the answer came from `echo $$`)

**Common mistakes:**
- In top, press `q` to quit.
- If a system is very busy, top helps you see what's using CPU/memory.

**Terms:** process, PID, PPID, top, ps

### M6E2 — Start/stop a process safely

**By the end you can:** Stop a practice process politely, then force-stop one only if needed.

**Why this matters:** Sometimes you need to stop a stuck program.

**Steps**
1. Start a harmless background process (sleep for 300 seconds).
   - Command: `sleep 300 &`
   - What you should see: Shows [1] and a PID
   - Note: The `&` at the end puts the command in the background so you get your prompt back.
2. Capture its PID.
   - Command: `PID=$!; echo $PID`
   - What you should see: A number (the process ID)
   - Note: `PID=$!` saves the background process ID in a variable so later commands can use it.
3. Confirm it's running.
   - Command: `ps -p $PID -o pid,stat,cmd`
   - What you should see: Shows the `sleep` process with STAT `S` (sleeping).
4. Ask it to stop politely (SIGTERM).
   - Command: `kill $PID`
   - What you should see: No output if it worked; the process was asked to stop.
   - Note: Default kill signal is SIGTERM (15) = polite request to stop.
5. Check if it's gone.
   - Command: `ps -p $PID || echo 'process stopped'`
   - What you should see: process stopped
   - Note: `||` means “if the first command fails, run this instead”.
6. Now practice force-kill (only when needed). Start another.
   - Command: `sleep 300 & PID=$!; echo $PID`
   - What you should see: A PID number is printed, just like the first background process.
   - Note: This starts another practice process and saves its PID.
7. Force kill (SIGKILL = immediate).
   - Command: `kill -9 $PID`
   - What you should see: No output if it worked; the process was stopped immediately.
   - Note: `-9` is SIGKILL. Use as last resort.
8. Confirm gone.
   - Command: `ps -p $PID || echo 'gone'`
   - What you should see: gone

**What to notice:** Always try normal `kill` (SIGTERM) first. Use `kill -9` (SIGKILL) only if it won't stop.

**Check yourself:** Why prefer SIGTERM over SIGKILL? (hint: SIGTERM lets the program clean up)

**Common mistakes:**
- Killing the wrong PID can stop something important. Always confirm the PID.
- `kill` by itself does NOT mean 'force'. It means 'send a signal'.

**Terms:** signal, SIGTERM, SIGKILL, kill

### M6E3 — Background and foreground jobs

**By the end you can:** Pause, background, and resume a long-running command.

**Why this matters:** If you start a long command in the wrong terminal mode, you can move it to background.

**Steps**
1. Start a sleep in foreground.
   - Command: `sleep 60`
   - What you should see: (terminal waits)
2. Suspend it with Ctrl+Z (press keys).
   - What you should see: Shows [1]+ Stopped sleep 60
3. See jobs.
   - Command: `jobs`
   - What you should see: Shows stopped job
4. Resume it in background.
   - Command: `bg %1`
   - What you should see: Runs in background
5. See jobs again.
   - Command: `jobs`
   - What you should see: Shows running job
6. Bring it to foreground.
   - Command: `fg %1`
   - What you should see: Terminal attached again
7. Stop it with Ctrl+C.
   - What you should see: Prompt returns

**What to notice:** Ctrl+Z pauses, `bg` resumes in background, `fg` brings back, Ctrl+C stops.

**Check yourself:** You accidentally ran a long command in foreground. What keys/commands move it to background? (Ctrl+Z, then `bg`)

**Common mistakes:**
- A 'stopped' job is paused, not finished.

**Terms:** job control, foreground, background, Ctrl+Z

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. What is a PID, and how do you find the PID of a process you want to stop?
2. Why try `kill` (SIGTERM) before `kill -9` (SIGKILL)?

---

## Module 7 — Services and Logs (systemd)

**Goal:** Check whether a service is running and read its logs. This is core application support.

**linux-path.com lessons:** systemdoverview, systemdgoals, packagemanagementsystems

### M7E1 — Check a service status

**By the end you can:** Check whether a systemd service is active and enabled.

**Why this matters:** First question in many tickets: 'is the service running?'

**Steps**
1. Check the NetworkManager service status.
   - Command: `systemctl status NetworkManager --no-pager | head -20`
   - What you should see: Shows active (running) or other state
   - Note: `| head` shows only the first lines so the output stays readable.
2. Ask a simple yes/no style question: is it active?
   - Command: `systemctl is-active NetworkManager`
   - What you should see: active
3. Is it enabled to start at boot?
   - Command: `systemctl is-enabled NetworkManager`
   - What you should see: enabled (or similar)
4. List running services (first 15).
   - Command: `systemctl list-units --type=service --state=running --no-pager | head -15`
   - What you should see: A list of running services
   - Note: `| head` shows only the first lines so the output stays readable.
5. See failed services.
   - Command: `systemctl --failed --no-pager`
   - What you should see: Hopefully none; if any, they need attention

**What to notice:** `active` = running now. `enabled` = starts on boot. A service can be active but not enabled (and vice versa).

**Check yourself:** Pick one service and answer: is it active? enabled?

**Common mistakes:**
- Don't restart random services on a real system just to practice. Use status/list first.
- `--no-pager` keeps output in the terminal (easier for beginners).

**Terms:** service, systemd, systemctl, active, enabled

### M7E2 — Read logs with journalctl

**By the end you can:** Read recent and live logs for a service with `journalctl`.

**Why this matters:** When a service fails, logs usually tell you why.

**Steps**
1. See recent system logs for current boot.
   - Command: `journalctl -b --no-pager | tail -20`
   - What you should see: Recent log lines
2. See logs for one service.
   - Command: `journalctl -u NetworkManager -n 20 --no-pager`
   - What you should see: Last 20 NetworkManager log lines
3. See only errors from this boot.
   - Command: `journalctl -p err -b --no-pager | tail -20`
   - What you should see: Error lines (or none)
4. See logs from the last hour.
   - Command: `journalctl --since '1 hour ago' --no-pager | tail -20`
   - What you should see: Recent lines
5. Follow logs live (Ctrl+C to stop).
   - Command: `journalctl -f`
   - What you should see: Live stream
   - Note: Press Ctrl+C after a few seconds.

**What to notice:** `journalctl` reads systemd logs. Most useful options: `-u` service, `-n` number of lines, `-b` this boot, `-p err` errors, `-f` follow.

**Check yourself:** How do you show the last 50 lines for a service named `myapp`? (answer: `journalctl -u myapp -n 50 --no-pager`)

**Common mistakes:**
- Logs can be long — always limit with `-n`, `--since`, or `tail`.
- Time on the machine matters when filtering logs.

**Terms:** journalctl, logs, boot, priority

### M7E3 — Packages (what is installed)

**By the end you can:** Query installed packages and find which package owns a command.

**Why this matters:** Sometimes the issue is a missing or wrong package version.

**Steps**
1. Check which package manager this system uses.
   - Command: `which pacman || which apt || which dnf`
   - What you should see: /usr/bin/pacman on this machine
2. See info about an installed package (bash).
   - Command: `pacman -Qi bash | head -15`
   - What you should see: Name, version, install reason, etc.
   - Note: `| head` shows only the first lines so the output stays readable.
3. Find which package owns a command.
   - Command: `pacman -Qo /usr/bin/ls`
   - What you should see: ... is owned by coreutils ...
4. Search for a package (example).
   - Command: `pacman -Ss ripgrep | head -5`
   - What you should see: Package results
   - Note: `| head` shows only the first lines so the output stays readable.

**What to notice:** On Omarchy/Arch use `pacman`. On Ubuntu/Debian use `apt`, on Fedora use `dnf`. The idea is the same: query/install/update packages.

**Check yourself:** Which package owns `/usr/bin/grep` on this machine?

**Common mistakes:**
- Don't run system upgrades during a learning exercise unless you intend to.
- Read package commands carefully before using sudo.

**Terms:** package manager, pacman, install, query

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. Explain the difference between a service being `active` and being `enabled`.
2. If a service failed at 9:15 this morning, what `journalctl` command would show its logs from around that time?

---

## Module 8 — Disk and Filesystem Basics

**Goal:** Handle 'disk full' and know where files live.

**linux-path.com lessons:** filesystemhierarchy, diskusage, mountingandunmountingfilesystems, etcfstabfilesystemtable, inodes, symlinks

### M8E1 — Check disk space (the 'disk full' check)

**By the end you can:** Check disk and inode usage when someone reports a full disk.

**Why this matters:** Disk full can break apps, databases, and logins.

**Steps**
1. Show disk usage for mounted filesystems.
   - Command: `df -h`
   - What you should see: Size, Used, Avail, Use%, Mounted on
   - Note: `-h` means human-readable (GB/MB).
2. Check inode usage too.
   - Command: `df -i | head`
   - What you should see: Inode counts and IUse%
   - Note: `| head` shows only the first lines so the output stays readable.
3. See block devices/disks.
   - Command: `lsblk`
   - What you should see: Disk/partition tree
4. Find biggest folders under /var (common log/data area).
   - Command: `sudo du -sh /var/* 2>/dev/null | sort -h | tail -10`
   - What you should see: Largest folders at bottom
   - Note: `2>/dev/null` hides error messages so the useful lines are easier to see.

**What to notice:** If Use% is near 100%, disk is full. Also check inodes (`df -i`) — many tiny files can fill inodes.

**Check yourself:** Which mounted filesystem has the highest Use%?

**Common mistakes:**
- Don't delete files blindly to free space. Find what's big first.
- `du` can take time on large folders.

**Terms:** disk, df, du, inode, filesystem

### M8E2 — Know important Linux folders

**By the end you can:** Know which Linux folders hold configs, logs, programs, and user files.

**Why this matters:** Knowing where things live saves time during support.

**Steps**
1. List the top-level folders.
   - Command: `ls /`
   - What you should see: bin etc home var usr tmp opt ...
2. Remember this map:
   - Command: `echo 'etc=config, var/log=logs, home=user files, tmp=temp, usr/bin=programs'`
   - What you should see: The folder map is printed back to you.
   - Note: This is a memory aid, not a spell to memorize — the folders are explored in the next steps.
3. Look inside /var/log.
   - Command: `ls /var/log | head`
   - What you should see: Log files/folders
   - Note: `| head` shows only the first lines so the output stays readable.
4. Look inside /etc.
   - Command: `ls /etc | head`
   - What you should see: Config files
   - Note: `| head` shows only the first lines so the output stays readable.

**What to notice:** Configs usually in `/etc`. Logs in `/var/log`. App data often in `/var/lib` or `/opt`. User files in `/home`.

**Check yourself:** Where would you look for SSH config? (answer: `/etc/ssh/`) Where for logs? (`/var/log`)

**Common mistakes:**
- Not every app logs to /var/log as a plain file; some use journalctl only.

**Terms:** FHS, /etc, /var/log, /home, /tmp

### M8E3 — Symlinks (shortcuts/pointers)

**By the end you can:** Create, follow, and recognize a broken symlink.

**Why this matters:** Symlinks are used a lot (configs, current releases, service files). A broken symlink can break apps.

**Steps**
1. Go to practice area.
   - Command: `mkdir -p /tmp/opencode/lab/links && cd /tmp/opencode/lab/links`
   - What you should see: You are in `/tmp/opencode/lab/links`.
   - Note: `&&` runs the next command only if the first one succeeds.
2. Create a real file.
   - Command: `echo 'version 1' > real.txt`
   - What you should see: No output; `real.txt` contains “version 1”.
3. Create a symlink pointing to it.
   - Command: `ln -s real.txt current.txt`
   - What you should see: No output; `current.txt` now points to `real.txt`.
4. List with details.
   - Command: `ls -l`
   - What you should see: current.txt -> real.txt
5. Read through the symlink.
   - Command: `cat current.txt`
   - What you should see: version 1
6. Break the link by removing the real file.
   - Command: `rm real.txt && ls -l current.txt`
   - What you should see: current.txt points to missing target (often shown in red)
   - Note: `&&` runs the next command only if the first one succeeds.
7. Read broken link (fails).
   - Command: `cat current.txt`
   - What you should see: No such file or directory

**What to notice:** A symlink points to a path. If the target is gone, the symlink is broken.

**Check yourself:** Explain in one sentence what a symlink points to and how you can tell it is broken.

**Common mistakes:**
- Deleting a symlink usually does not delete the target (but be careful).

**Terms:** symlink, target, broken link

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. A user says “the server is full.” Which two commands would you run first, and what would each tell you?
2. What does a symlink do, and how can a broken symlink make an app fail?

---

## Module 9 — Networking Basics for Support

**Goal:** Diagnose basic connectivity problems: no IP, bad DNS, port not listening, HTTP error.

**linux-path.com lessons:** networkbasics, networkaddressing, dhcpoverview, dnsprocess, networkinterfaces

### M9E1 — Check your IP and network info

**By the end you can:** Find your IP address, default route, and DNS servers.

**Why this matters:** First step for network issues: does this machine have an IP and route?

**Steps**
1. Show network interfaces and IPs.
   - Command: `ip -br addr`
   - What you should see: Interfaces with UP/DOWN and IP addresses
   - Note: `-br` = brief, easier to read.
2. Show the routing table.
   - Command: `ip route`
   - What you should see: Shows default route via ... (gateway)
3. Show DNS config.
   - Command: `cat /etc/resolv.conf`
   - What you should see: nameserver lines

**What to notice:** You need an IP, a default route (gateway), and DNS to reach internet hosts by name.

**Check yourself:** What is your default gateway? (look for the `default via ...` line)

**Common mistakes:**
- If there's no default route, traffic can't leave the local network.

**Terms:** IP address, gateway, DNS, interface

### M9E2 — Is it DNS or the network?

**By the end you can:** Tell the difference between a DNS problem and a network problem.

**Why this matters:** A classic issue: 'website not working' — is name resolution broken or is network down?

**Steps**
1. Test internet by IP (no DNS needed).
   - Command: `ping -c 3 1.1.1.1`
   - What you should see: 3 replies, 0% packet loss (if internet works)
2. Test by name (needs DNS).
   - Command: `ping -c 3 google.com`
   - What you should see: Replies if DNS works
3. Resolve a name with getent.
   - Command: `getent hosts example.com`
   - What you should see: Shows an IP address
4. Try curl to a website.
   - Command: `curl -I -s https://example.com | head -5`
   - What you should see: HTTP/2 200 or similar
   - Note: `| head` shows only the first lines so the output stays readable.

**What to notice:** If IP ping works but name ping fails, suspect DNS. If both fail, suspect network/firewall/gateway.

**Check yourself:** Explain in one sentence the difference between DNS problem and network problem.

**Common mistakes:**
- Some networks block ping (ICMP). curl may still work.

**Terms:** ping, DNS, curl, ICMP

### M9E3 — Check ports and listening services

**By the end you can:** See which ports are listening and which process owns them.

**Why this matters:** If an app is 'up' but users can't connect, maybe it's not listening on the right port.

**Steps**
1. Show listening TCP/UDP ports.
   - Command: `ss -tulpen | head -20`
   - What you should see: LISTEN lines with ports and processes
   - Note: ss is the modern replacement for netstat.
2. Check if something is listening on port 22 (SSH).
   - Command: `ss -tlnp | grep ':22' || echo 'nothing on 22'`
   - What you should see: A line or 'nothing on 22'
3. Test a local port that is NOT used (expect connection refused).
   - Command: `curl -v --max-time 2 http://127.0.0.1:9999 2>&1 | tail -5`
   - What you should see: Connection refused

**What to notice:** 'Connection refused' usually means nothing is listening on that port. 'Timeout' can mean firewall/network/path issue.

**Check yourself:** What command shows which process is listening on which port? (answer: `ss -tulpen`)

**Common mistakes:**
- You may need sudo to see process names for some ports.
- `127.0.0.1` means 'this same machine' (localhost).

**Terms:** port, listen, ss, localhost, connection refused

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. `ping 1.1.1.1` works but `ping example.com` fails. What does that tell you?
2. What does “connection refused” usually mean, and how is it different from a timeout?

---

## Module 10 — Troubleshooting Like Support

**Goal:** Use a simple checklist to diagnose common problems.

**linux-path.com lessons:** systemlogging, generallogging, ping, traceroute, netstat

### M10E1 — The 60-second health check

**By the end you can:** Run a five-command health check on any machine.

**Why this matters:** When someone says 'server is broken', do a quick baseline first.

**Steps**
1. When and how long has system been up?
   - Command: `uptime`
   - What you should see: Time, users, load average
2. Memory check.
   - Command: `free -h`
   - What you should see: total/used/free/available memory
3. Disk check.
   - Command: `df -h`
   - What you should see: Filesystem usage
4. Failed services.
   - Command: `systemctl --failed --no-pager`
   - What you should see: Failed units list or none
5. Recent errors.
   - Command: `journalctl -p err -b --no-pager | tail -15`
   - What you should see: Recent errors or none

**What to notice:** This gives you a fast picture: load, memory, disk, failed services, errors.

**Check yourself:** Which of these would you check first for 'website is slow'? (trick: check all, but load/cpu/memory + service status are quick wins)

**Common mistakes:**
- Save this output into a ticket/note when possible.

**Terms:** triage, uptime, load, free, df

### M10E2 — Find top CPU/memory processes

**By the end you can:** Find the processes using the most CPU and memory.

**Why this matters:** For 'slow server' or 'app crashing' reports.

**Steps**
1. Show top CPU processes.
   - Command: `ps aux --sort=-%cpu | head -10`
   - What you should see: Highest CPU at top
   - Note: `| head` shows only the first lines so the output stays readable.
2. Show top memory processes.
   - Command: `ps aux --sort=-%mem | head -10`
   - What you should see: Highest MEM at top
   - Note: `| head` shows only the first lines so the output stays readable.
3. Check load vs CPU cores.
   - Command: `echo cores=$(nproc) && uptime`
   - What you should see: Compare load average to core count
   - Note: `&&` runs the next command only if the first one succeeds.

**What to notice:** If load is much higher than cores for long periods, CPU is overloaded. Check which process is responsible.

**Check yourself:** What's the top memory process on your system right now?

**Common mistakes:**
- High memory use is not always bad; look for unexpected growth.
- One busy core on a multi-core system may not show as huge total load.

**Terms:** CPU, memory, load average

### M10E3 — A simple incident workflow

**By the end you can:** Work through a ticket with a repeatable, evidence-first checklist.

**Why this matters:** Use a repeatable method instead of guessing.

**Steps**
1. Practice the method mentally with this scenario: 'Users say app returns 500 error'.
   - Command: `echo '1) Confirm 2) Check service 3) Check logs 4) Check resources 5) Fix 6) Verify'`
   - What you should see: The six-step checklist is printed back to you.
2. Step 1 - confirm the symptom (example local web check).
   - Command: `curl -I -s https://example.com | head -2`
   - What you should see: Shows HTTP response
   - Note: `| head` shows only the first lines so the output stays readable.
3. Step 2 - check a service.
   - Command: `systemctl is-active NetworkManager`
   - What you should see: active
4. Step 3 - check logs around now.
   - Command: `journalctl --since '10 minutes ago' --no-pager | tail -10`
   - What you should see: Recent logs
5. Step 4 - quick health.
   - Command: `uptime && free -h | head -2 && df -h | head -5`
   - What you should see: Health snapshot
   - Note: `| head` shows only the first lines so the output stays readable.
6. Write a tiny incident note.
   - Command: `cat > /tmp/opencode/lab/incident-note.txt << 'TXT'
Symptom: example app returned error
Checks: service status, logs, health
Cause: (fill in)
Fix: (fill in)
Verification: (fill in)
TXT
cat /tmp/opencode/lab/incident-note.txt`
   - What you should see: Your note prints back
   - Note: A heredoc (`<< 'TXT'`) lets you type several lines into a file until the word `TXT` appears.

**What to notice:** Good support engineers communicate clearly: symptom, impact, checks, cause, fix, verification.

**Check yourself:** Fill in the incident note template for a made-up issue.

**Common mistakes:**
- Don't guess. Collect evidence.
- Always verify after a fix.

**Terms:** incident, runbook, symptom, root cause

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. Write down five checks you would run in the first minute of a “server is slow” ticket.
2. Why record symptom, checks, cause, fix, and verification instead of simply saying “fixed”?

---

## Module 11 — Real App Support Scenarios

**Goal:** Practice common real-world tasks.

**linux-path.com lessons:** cronjobs, networksharing, rsync

### M11E1 — Scenario: Port already in use

**By the end you can:** Diagnose an “Address already in use” failure on a practice port.

**Why this matters:** A common deploy/startup failure.

**Steps**
1. Start a tiny test web server on port 8765 in background.
   - Command: `python3 -m http.server 8765 --bind 127.0.0.1 >/tmp/opencode/lab/http.log 2>&1 & echo PID=$!`
   - What you should see: Shows a PID
   - Note: Everything after the first `>` goes into a log file, and `&` runs the server in the background.
2. Confirm it's working.
   - Command: `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8765`
   - What you should see: 200
3. Try to start another one on same port (this should fail).
   - Command: `python3 -m http.server 8765 --bind 127.0.0.1 2>&1 | tail -2`
   - What you should see: Address already in use
4. Find who is using the port.
   - Command: `ss -tlnp | grep 8765`
   - What you should see: Shows python process and PID
5. Stop it.
   - Command: `kill $(ss -tlnp | grep 8765 | sed -n 's/.*pid=\([0-9]*\).*/\1/p' | head -1) 2>/dev/null; echo stopped`
   - What you should see: stopped
   - Note: This extracts the PID from the `ss` output and stops only that practice server.

**What to notice:** Diagnosis: check the port with `ss -tlnp`. Fix: stop the old/conflicting process or use correct port.

**Check yourself:** What does 'Address already in use' mean?

**Common mistakes:**
- Make sure you stop the test server after the exercise.

**Terms:** port conflict, ss, http.server

### M11E2 — Scenario: Find which service uses a port

**By the end you can:** Find which process is using a specific port.

**Why this matters:** Useful when a service won't start.

**Steps**
1. List listening ports with process names.
   - Command: `sudo ss -tulpen | head -20`
   - What you should see: Ports with users/processes
   - Note: `| head` shows only the first lines so the output stays readable.
2. Pick one port and query it.
   - Command: `sudo ss -tulpen | grep ':53' | head -5 || echo 'no port 53 listener found (that is ok)'`
   - What you should see: A match or message
   - Note: `| head` shows only the first lines so the output stays readable.
3. Explain to yourself:
   - Command: `echo 'If my app needs port X but another process owns it, I must stop/reconfigure one of them.'`
   - What you should see: The sentence is printed back to you — read it once and remember the idea.

**What to notice:** `ss -tulpen` is your go-to command for port ownership.

**Check yourself:** What command would you use for 'which process is using port 8080'?

**Common mistakes:**
- Port 53 is DNS; it may or may not be present depending on setup.

**Terms:** port, process, ss

### M11E3 — Scenario: simple backup/copy with rsync

**By the end you can:** Safely copy a folder with `rsync` using a dry run first.

**Why this matters:** Safe file copy is common in ops.

**Steps**
1. Create source files.
   - Command: `mkdir -p /tmp/opencode/lab/src /tmp/opencode/lab/dst && echo one > /tmp/opencode/lab/src/a.txt && echo two > /tmp/opencode/lab/src/b.txt`
   - What you should see: No output; `src/` has two files and `dst/` is empty.
   - Note: `&&` runs the next command only if the first one succeeds.
2. Do a dry run (shows what would happen, changes nothing).
   - Command: `rsync -avhn /tmp/opencode/lab/src/ /tmp/opencode/lab/dst/`
   - What you should see: Lists files that would be copied
3. Do the real copy.
   - Command: `rsync -avh /tmp/opencode/lab/src/ /tmp/opencode/lab/dst/`
   - What you should see: Files copied
4. Verify.
   - Command: `ls /tmp/opencode/lab/dst`
   - What you should see: a.txt b.txt

**What to notice:** `rsync` is great for copying/syncing. `-n` means dry-run (practice mode). Always dry-run first when it matters.

**Check yourself:** What does the `-n` flag do in rsync?

**Common mistakes:**
- Trailing slash on source (`src/`) matters: it means 'contents of src'.

**Terms:** rsync, backup, dry-run

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. A deploy fails with “Address already in use.” What commands would you use to diagnose it, in what order?
2. Why do an `rsync -n` dry run before a real copy, and what does the trailing slash on `src/` change?

---

## Module 12 — Capstone: Prove You're Ready

**Goal:** Do a small set of real tasks without hand-holding.

### M12E1 — Capstone checklist

**By the end you can:** Complete a short, unassisted support-readiness checklist.

**Why this matters:** This is a mini practical test. Try each task yourself first.

**Steps**
1. 1) Identity: show username, hostname, OS name, kernel version.
   - Command: `whoami && hostname && grep PRETTY_NAME /etc/os-release && uname -r`
   - What you should see: Your username, hostname, OS name, and kernel version appear on one line.
   - Note: `&&` runs each command in order, stopping if one fails.
2. 2) Health: show uptime, memory, disk usage.
   - Command: `uptime && echo '---' && free -h && echo '---' && df -h /`
   - What you should see: Uptime, memory, and disk usage appear with `---` separators.
   - Note: `&&` runs the next command only if the first one succeeds.
3. 3) Processes: show top 5 memory-using processes.
   - Command: `ps aux --sort=-%mem | head -6`
   - What you should see: Six lines: a header plus the five processes using the most memory.
   - Note: `| head` shows only the first lines so the output stays readable.
4. 4) Network: show your IP and default route.
   - Command: `ip -br addr && echo '---' && ip route | head -5`
   - What you should see: Interface addresses, a separator, then the routing table.
   - Note: `| head` shows only the first lines so the output stays readable.
5. 5) Ports: show listening TCP ports.
   - Command: `ss -tlnp | head -10`
   - What you should see: A header plus the first ten listening TCP ports.
   - Note: `| head` shows only the first lines so the output stays readable.
6. 6) Logs: count errors in current boot and show last 5.
   - Command: `journalctl -p err -b --no-pager | tee /tmp/opencode/lab/err.log | wc -l && echo '---' && tail -5 /tmp/opencode/lab/err.log`
   - What you should see: An error count, a separator, then the last five error lines.
   - Note: `tee` both shows the output and saves it to a file, so you can count and inspect the errors.
7. 7) Files: create /tmp/opencode/lab/capstone/secret.txt containing 'hello' and make it owner-only.
   - Command: `mkdir -p /tmp/opencode/lab/capstone && echo hello > /tmp/opencode/lab/capstone/secret.txt && chmod 600 /tmp/opencode/lab/capstone/secret.txt && ls -l /tmp/opencode/lab/capstone/secret.txt`
   - What you should see: A long permission string ending in `secret.txt`; it should start with `-rw-------`.
   - Note: `600` makes the file owner-only. Always confirm with `ls -l` after changing permissions.
8. 8) Service: check if NetworkManager is active and enabled.
   - Command: `systemctl is-active NetworkManager && systemctl is-enabled NetworkManager`
   - What you should see: Two words: the active state, then the enabled state (for example `active` and `enabled`).
   - Note: `&&` runs the next command only if the first one succeeds.

**What to notice:** If you can do these, you have a solid beginner foundation for Linux application support.

**Check yourself:** Which 2 areas felt hardest? Go back to those modules and repeat them.

**Common mistakes:**
- If a command differs on another distro, the concept is the same — look up the equivalent.

**Terms:** capstone

### Reflect & journal

Answer these in your own words before leaving the module. The app saves your answers in this browser.

1. Which two areas of the trainer would you revisit first, and why?
2. Without looking back, list the commands you would use to check identity, health, network, logs, and a service.

---
