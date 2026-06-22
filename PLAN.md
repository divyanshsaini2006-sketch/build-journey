# 90-Day Plan: One Spine, Everything Hanging Off It

## Context

You want *everything* — build a product, start a side hustle, run Instagram + YouTube,
do Shopify, learn AI/ML in depth, Linux, Kubernetes, automation, "loop/harness
engineering," hacking, programming. Full-time availability. Current level: **comfortable
using AI tools, but have not actually written code.**

The problem with the request as stated: these goals have a **dependency order** (you can't
meaningfully learn Kubernetes before you've built and deployed a single app), and run in
parallel from zero they cancel each other out. The intended outcome of this plan is to
collapse the whole list into **one through-line** so each thing reinforces the others:

> **Build ONE real AI web app, in public, using Claude Code as tutor + pair.
> Learn each technology at the exact moment the build requires it.
> Document the journey as short-form content — that becomes your audience, your
> portfolio, and (with the product + affiliates + eventual freelance) your income.**

This single spine touches: programming, AI/ML, Linux/CLI, Git, web dev, databases,
deployment, Docker → Kubernetes, automation/cron/loops, content, and money. Hacking/
security comes last, on purpose — you must understand how systems work before you can
break or defend them.

Why this fits *your* hardware and accounts: the app calls **cloud LLM APIs** (free Gemini /
Groq tiers), so your 8 GB M2 Air never strains. You already have **Node 24, Python 3.14,
pnpm, git**, and a full **Vercel toolchain + skills** installed — deployment is basically
free for you.

---

## How to actually "make the most of the Claude Code subscription"

This is the meta-skill. Claude Code is not just a code generator — for you it's three tools at once:

1. **Tutor** — after every step, ask *"explain what we just did and why, like I've never
   coded."* Never paste code you don't understand. This is how a non-coder becomes a coder.
2. **Pair builder** — it writes the boilerplate so you stay in the loop on architecture and
   intent instead of drowning in syntax.
3. **Automation engine** — its own features ARE your "loop/harness/automation engineering"
   curriculum: **Skills** (reusable expertise), **subagents/Agent** (parallel workers),
   **Workflows** (multi-agent orchestration), **hooks** (event automation), **`/loop`** and
   **`/schedule`** (recurring + cron agents), **MCP servers** (tool integrations).

Rule for the whole 90 days: **type `! <command>` to run things yourself when learning**, and
ask Claude Code to explain before it acts. Understanding > output speed.

---

## The Phases (dependency-ordered, ~90 days full-time)

### Phase 0 — Foundations & setup (Week 1)
- Terminal / Linux basics: filesystem, `cd`/`ls`/`mkdir`, permissions, pipes. (Your Mac IS Unix.)
- Git + GitHub: commit, push, branch. Make this reflexive early.
- How to drive Claude Code as a tutor (the 3 modes above).
- Set up free **Gemini API** key + a 10-line "hello LLM" script to confirm the money-free AI loop works.
- **Deliverable:** a public GitHub repo + your first commit + first API call. Record a 60-sec "day 1" video.

### Phase 1 — Programming through building (Weeks 2–4)
- Don't do abstract tutorials. Build a tiny web page → make it interactive → add a backend.
- Languages in order of need: **HTML/CSS → JavaScript → a little Python** (Python is your ML on-ramp later).
- Core concepts as you hit them: variables, functions, loops, data structures, APIs, JSON, async.
- **Deliverable:** a small but real interactive web app running locally. Weekly content recap.

### Phase 2 — Build & SHIP the product (Weeks 5–8)  ← the heart
- Pick the anchor product (see options below) and build it: frontend + backend + a database
  (start with SQLite/Postgres via a Vercel storage integration).
- Wire in the **AI API** as the product's core feature.
- **Deploy it live on Vercel** using your existing Vercel skills (`vercel:deploy`).
- **Deliverable:** a URL anyone can visit. This is your portfolio centerpiece + content gold.

### Phase 3 — Infra, automation & "harness engineering" (Weeks 9–10)
- **Docker:** containerize the app — finally understand "it works on my machine."
- **Kubernetes (conceptual + a local single-node):** what it is, pods/services, why it exists.
  Realistic goal: literacy, not mastery.
- **Automation:** Claude Code `/schedule` (cron agents) + `/loop` to automate your *content
  and ops* (e.g. a daily agent that drafts posts). This IS loop/harness engineering, applied.
- **Deliverable:** the app containerized + one real automation running on a schedule.

### Phase 4 — AI/ML in depth + monetization + content engine (Weeks 11–13)
- Now go *under* the API: how LLMs work, embeddings, RAG, fine-tuning concepts, basic ML
  (Python + a notebook). You'll learn far faster now because you have a real app to anchor it to.
- **Money:** turn it on — product (paid tier / Shopify for any physical or digital goods),
  content monetization + affiliates, and freelance gigs using the now-real portfolio.
- **Content:** by now the Instagram/YouTube channel has 90 days of "build in public" footage.
- **Deliverable:** first dollar earned (any channel) + a clear "what's next" map.

### Later / ongoing — Security & hacking
- Folded in *after* you understand systems: how the web/auth/networking work, then offensive
  + defensive security, CTFs. Trying this first just produces cargo-cult confusion.

---

## Anchor product — recommended (you confirm/swap on approval)

**Recommended:** a small, genuinely useful **AI web tool** — narrow and shippable, e.g. an
AI-powered "X generator/assistant" for a niche you understand. Narrow = finishable = teaches
the full stack end-to-end.

**Strong alternative you already started:** your **`faceless-factory`** project (faceless
finance-content video pipeline at `~/faceless-factory`) — it's almost perfectly aligned
(automation + content + money in one), but it's a heavier first build for a non-coder. Good
as the *Phase 2 anchor* if you want to revive it once fundamentals are in place.

---

## Verification / how we'll know it's working (per phase)
- **P0:** repo exists, `! git log` shows commits, API script prints a model response.
- **P1:** local web app opens in browser and responds to input.
- **P2:** the deployed Vercel URL loads and the AI feature works for a stranger.
- **P3:** `docker run` serves the app; a scheduled Claude Code agent fires on cron.
- **P4:** an ML notebook runs locally; at least one monetization channel is live.
- **Throughout:** a content artifact (Reel/short) shipped every week — non-negotiable cadence.

## Guardrails
- **One thing at a time.** No new front until the current phase's deliverable exists.
- **Never paste code you can't explain back.** Understanding is the actual product.
- **Public by default.** Build-in-public is what converts learning into audience + money.
- **Cloud APIs, not local models** — protects your 8 GB machine and your momentum.
