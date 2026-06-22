# 90-Day Plan: One Spine, Everything Hanging Off It

## Context

You want *everything* — build a product, start a side hustle, run Instagram + YouTube,
do Shopify, learn AI/ML in depth, Linux, Kubernetes, automation, "loop/harness
engineering," hacking, programming. You're full-time available. Current level:
**comfortable using AI tools, but you have not actually written code.**

These goals have a **dependency order** — you can't meaningfully learn Kubernetes before
you've built and deployed one app — and run in parallel from zero they cancel each other
out. So this plan collapses the whole list into **one through-line** where each thing
reinforces the others:

> **Build ONE real AI web app, in public, using Claude Code as tutor + pair.
> Learn each technology at the exact moment the build requires it.
> Document the journey as short-form content — that becomes your audience, your
> portfolio, and (with the product + affiliates + freelance) your income.**

This single spine touches everything you listed: programming, AI/ML, Linux/CLI, Git, web
dev, databases, deployment, Docker → Kubernetes, automation/cron/loops, content, money.
Hacking/security comes last on purpose — you must understand how systems work before you
can break or defend them.

**Fits your setup:** the app calls **cloud LLM APIs** (free Gemini / Groq tiers), so your
8 GB M2 Air never strains. You already have **Node 24, Python 3.14, pnpm, git**, a full
**Vercel toolchain + skills**, and now a git repo at `~/build-journey`.

---

## The meta-skill: making the most of the Claude Code subscription

Claude Code is three tools at once. Use all three deliberately:

1. **Tutor** — after every step: *"explain what we just did and why, like I've never coded."*
   **Never paste code you can't explain back.** This is the whole game for a non-coder.
2. **Pair builder** — it writes boilerplate so you stay on architecture and intent instead
   of drowning in syntax. You decide *what* and *why*; it handles a lot of the *how*.
3. **Automation engine** — its features ARE your "loop/harness/automation" curriculum,
   learned by using them (mapped to phases below):
   - **Plan mode** (`/ultraplan`, plan files) — think before building
   - **Skills** — reusable expertise/commands
   - **Subagents / Agent** — parallel workers
   - **Workflows** — multi-agent orchestration
   - **Hooks** — run code on events (your first real "automation")
   - **`/loop` + `/schedule`** — recurring + cron agents (loop & harness engineering, applied)
   - **MCP servers** — connect external tools

Whole-90-days rule: **run commands yourself with `! <command>` while learning**, and ask
for an explanation before Claude Code acts. Understanding > output speed.

---

## Daily routine (since you're full-time)

A repeatable day beats heroic bursts. Target ~6 focused hours:
- **2 hrs — Learn/Build:** the day's phase task, Claude Code as tutor. Type code yourself.
- **2 hrs — Ship/Apply:** make the thing actually work; commit to git every working chunk.
- **1 hr — Content:** capture what you did (screen recording / phone), draft one short post.
- **1 hr — Review:** ask Claude Code *"what did I learn today, what's shaky, what's next?"*
  Write 3 lines in a `LOG.md`. End every day with a `git commit`.

Non-negotiables: **commit daily, ship one content piece weekly, never skip the explanation step.**

---

## The Phases (dependency-ordered, ~90 days full-time)

### Phase 0 — Foundations & setup (Week 1) — *day by day*
This is where beginners stall, so it's spelled out:
- **Day 1:** Terminal/Linux basics — `pwd cd ls mkdir cp mv rm`, paths, pipes (`|`), `man`.
  Your Mac IS Unix. (✅ repo + first commit already done.)
- **Day 2:** Git deeply — `add commit push branch status log diff`. Create a **GitHub account**,
  push `~/build-journey` to a remote. Understand what a commit *is*.
- **Day 3:** How the web works — what a browser, server, request/response, HTML/CSS/JS are.
  Build one static HTML page and open it.
- **Day 4:** Get a free **Gemini API key**; write a ~10-line script that sends a prompt and
  prints the reply. This proves your money-free AI loop end-to-end.
- **Day 5:** Combine — a webpage with a text box that calls the AI and shows the answer.
- **Days 6–7:** Catch up, re-explain anything shaky, record your first **"Day 1 of building in public"** video.
- **Deliverable:** public GitHub repo with daily commits + a working "ask the AI" page + first video posted.

### Phase 1 — Programming through building (Weeks 2–4)
- No abstract tutorials. Build small things and learn concepts *as you hit them*.
- Order of need: **HTML/CSS → JavaScript → a little Python** (Python is your ML on-ramp).
- Concepts in context: variables, functions, conditionals, **loops**, arrays/objects, JSON,
  API calls, async/await, reading error messages (a core skill — let Claude Code teach you to debug, not just fix).
- Build 2–3 throwaway mini-apps (a to-do list, a tip calculator, a "roast my text" AI toy).
- **Deliverable:** a small but real interactive web app running locally that you can fully explain.

### Phase 2 — Build & SHIP the product (Weeks 5–8) ← the heart
- Pick the anchor product (candidates below). Build it for real:
  frontend + backend + a **database** (start with Vercel Postgres / SQLite).
- The **AI API is the core feature**, not a bolt-on.
- Add the basics that make it a *product*: simple auth, save user data, decent UI.
- **Deploy live on Vercel** with your existing skills (`vercel:deploy`). Buy/connect a domain.
- **Deliverable:** a public URL a stranger can use. Your portfolio centerpiece + content engine.

### Phase 3 — Infra, automation & "harness engineering" (Weeks 9–10)
- **Docker:** containerize the app — finally understand "works on my machine."
- **Kubernetes:** concepts + a local single-node (k3d/minikube) — pods, services, why it
  exists. **Goal is literacy, not mastery** (don't sink weeks here).
- **Automation, applied:** use Claude Code **hooks** + **`/schedule`** + **`/loop`** to
  automate *your own ops* — e.g. a daily cron agent that drafts your content posts from your
  `LOG.md`, or checks your app's uptime. This is loop/harness engineering you actually use.
- **Deliverable:** app containerized + one real scheduled automation running.

### Phase 4 — AI/ML in depth + monetization (Weeks 11–13)
- Go *under* the API now that you have a real app to anchor it to: how LLMs/tokens/embeddings
  work, **RAG** (recall `turbovec`/vector search from your research), prompt engineering,
  fine-tuning concepts, and foundational ML in a Python notebook.
- **Turn money on** (see realistic expectations below).
- **Content:** by now you have ~90 days of build-in-public footage and a real audience seed.
- **Deliverable:** an ML notebook you understand + ≥1 live monetization channel + a "what's next" map.

### Later / ongoing — Security & hacking
- Folded in *after* systems literacy: how web/auth/networking actually work → offensive +
  defensive security → CTFs. First would just be cargo-cult.

---

## Anchor product candidates (pick one at Phase 2 — narrow = finishable)

A beginner-finishable product is **one core action, one screen, one AI call**. Examples:
1. **Niche AI generator** — e.g. "cold-email writer for freelancers," "study-flashcards from
   notes," "Instagram caption + hashtag generator." Pick a niche *you* understand.
2. **AI document/PDF Q&A** — upload a doc, ask questions (your first real RAG use — ties to `turbovec`).
3. **Content side-hustle tool** — feeds your own channels *and* is sellable to others.

**Strong alternative you already started:** `~/faceless-factory` (faceless finance-content
video pipeline). Perfectly aligned (automation + content + money) but heavier — best revived
*as* the Phase 2 anchor once fundamentals land, not before.

---

## Realistic money expectations (so you don't quit at week 6)
- **Weeks 1–8:** $0. You're building skill and assets. This is normal and correct.
- **Weeks 9–13:** first small dollars likely — freelance gig (you can now build things),
  a few product signups, or early content/affiliate income. **First $100 > first $10k**; it
  proves the loop works.
- **Channels, easiest → hardest to monetize for you:** freelance/services (fastest) →
  digital product/SaaS tier → content/affiliates (slowest to compound, biggest ceiling) →
  Shopify (only if you have an actual product to sell; don't start here).
- The build-in-public content is the flywheel that feeds *all* of these.

---

## Content strategy (the channel runs the whole time, not at the end)
- **Format:** short-form (Reels/Shorts/TikTok), 30–60s, one lesson or one "today I built X" each.
- **Cadence:** ≥1/week minimum from Week 1; aim for 3/week once comfortable.
- **Angle:** "non-coder learns to build with AI in public" — your *beginner-ness is the hook*,
  not a weakness. Document failures too.
- **Don't:** wait until you're "good enough." The early rough videos are the story.

---

## Verification / how we'll know each phase worked
- **P0:** repo pushed to GitHub, daily commits in `git log`, AI script prints a reply, first video live.
- **P1:** a local web app opens in the browser, responds to input, and you can explain every part.
- **P2:** the deployed Vercel URL works for a stranger on their phone.
- **P3:** `docker run` serves the app; a scheduled Claude Code agent fires on its own.
- **P4:** an ML notebook runs and you understand it; ≥1 monetization channel is live with a real signup/sale.
- **Throughout:** a content piece shipped every week (non-negotiable) + a daily commit.

## Guardrails (the rules that make or break this)
- **One front at a time.** No new phase until the current deliverable exists. This is the #1 failure mode for you.
- **Never paste code you can't explain back.** Understanding is the actual product.
- **Public by default.** Building in public converts learning → audience → money.
- **Cloud APIs, not local models** — protects your 8 GB machine and your momentum.
- **Commit daily, ship weekly.** Consistency beats intensity over 90 days.
- **Resist the shiny.** Kubernetes/hacking/new frameworks will tempt you mid-build. Note them
  in a `SOMEDAY.md` and stay on the spine.

## First action right now
Push `~/build-journey` to GitHub (Phase 0 / Day 2), then start Day 1 terminal practice.
```
! cd ~/build-journey   # then create a GitHub repo and push
```
