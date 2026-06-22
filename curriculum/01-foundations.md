# T01 — Foundations (detailed syllabus)

**Goal:** stop being a "user" of computers and start being someone who *understands* them.
By the end you can live in the terminal, use Git fluently, and explain how the internet works.
**Target depth:** L2. **Why it's first:** every other track stands on this.

## Module 1 — How a computer works (mental model)
- Hardware: CPU (does the work), RAM (fast temporary memory), disk/SSD (permanent storage),
  GPU (parallel work). Why your 8GB RAM mattered for LLMs — now you'll *understand* why.
- Software layers: hardware → operating system (macOS/Linux = Unix) → programs → you.
- What "running a program" actually means: code → process → using CPU + RAM.

## Module 2 — The command line (the most important skill here)
Your Mac is Unix. The terminal is direct control over the machine.
- Navigation: `pwd` (where am I), `ls` (list), `cd` (change dir), paths (absolute vs relative).
- Files: `mkdir`, `touch`, `cp`, `mv`, `rm` (careful!), `cat`, `less`.
- Power: pipes `|` (feed one command into another), redirects `>`, wildcards `*`, `grep` (search).
- Getting help: `man <command>`, `--help`.
- **Prove-it:** create/move/delete files and navigate your whole disk without the Finder.

## Module 3 — Git & GitHub (version control)
- The mental model: snapshots (commits) of your project over time; a remote backup (GitHub).
- Core loop: `git status` → `git add` → `git commit -m` → `git push`.
- Branches: work on a copy, merge it back. `git branch`, `git checkout`/`switch`, `git merge`.
- Undo: how to recover (this is *why* version control exists).
- **Prove-it:** ✅ already pushed build-journey to GitHub. Next: make a branch, commit, merge it.

## Module 4 — How the internet works
- Client/server: your browser (client) asks a server for stuff; server responds.
- The journey of a URL: DNS (name → IP address) → HTTP request → response → render.
- Key concepts: IP, DNS, HTTP/HTTPS, ports, request/response, status codes (200, 404, 500).
- **Prove-it:** explain out loud "what happens when I type google.com and press enter."

## Resources (pick one, don't collect all)
- MIT "Missing Semester" (terminal/git) — free, excellent, exactly this level.
- `man` pages + just *using* the terminal daily.
- Claude Code as tutor: "explain X, then quiz me, then give me an exercise."

## Day-1 exercise (do this now, in the terminal)
1. `pwd` — see where you are.
2. `cd ~/build-journey && ls -la` — go to your repo, list everything (including hidden `.git`).
3. `cat README.md` — read your own mission file in the terminal.
4. `mkdir scratch && cd scratch && touch hello.txt` — make a folder + empty file.
5. `ls`, then `cd ..`, then `rm -r scratch` — clean up (learn `rm -r` carefully).
6. Tell Claude Code what each command did, in your own words. Where you stumble = where to dig.
