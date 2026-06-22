# MAP — The Knowledge Map (every domain, dependency-ordered)

This is the territory. You do **not** walk all of it at once. Take your **spine** to L3
(mastery); take everything else to L1–L2 (literacy → working) as projects demand it.
Each track gets its own detailed file (`NN-<track>.md`) **when you reach it**.

Depth ladder (defined in `00-method.md`): **L0** model → **L1** working → **L2** deep → **L3** mastery.

---

## Dependency order (what unlocks what)

```
        ┌─────────────────────────────────────────────┐
        │  T01 Foundations (computer, OS, internet, CLI) │  ← everyone starts here
        └───────────────┬─────────────────────────────┘
                        │
        ┌───────────────▼───────────┐   ┌──────────────────────┐
        │ T02 Programming            │   │ T04 Mathematics       │ (parallel, lifelong)
        └───────┬────────────────────┘   └──────────┬───────────┘
                │                                    │
        ┌───────▼───────────┐                ┌───────▼────────────┐
        │ T03 CS Theory      │◄───────────────┤ (math feeds CS,    │
        │ (DS&A, complexity) │                │  ML, graphics)     │
        └───────┬───────────┘                └────────────────────┘
                │
   ┌────────────┼───────────────┬───────────────┬──────────────┐
   ▼            ▼               ▼               ▼              ▼
 T05 Web/    T06 DevOps/     T07 Data/        T08 Security    T09 Hardware
 Software    Infra (Docker,  AI/ML            (Red/blue,      (how machines
 Systems     K8s, cloud)     (DS→ML→LLMs)     Kali, CTF)      compute)
   │                                                            │
   └──────────────────────┬─────────────────────────────────────┘
                          ▼
                    T10 VR/AR/Spatial
                          
 ── Run continuously alongside ALL of the above (don't wait): ──
 T11 Business & Founder    T12 Content & Distribution    T13 Stores/Commerce
```

**Rule of thumb:** finish **T01**, then run **T02 + T04** together. T03 as soon as you can
code. T05–T10 are the specializations you pick a spine from. T11–T13 run from day one in
parallel (building/selling/teaching is how you learn the technical tracks anyway).

---

## The tracks

### T01 — Foundations *(start here, ~weeks)*
How a computer actually works end to end: CPU/memory/storage, the OS, processes, files,
the shell/CLI (Linux/Unix), networking basics (how the internet/DNS/HTTP works), Git.
- **Prove-it:** live comfortably in the terminal; push a repo to GitHub; explain "what
  happens when I type a URL and hit enter."
- Target: **L2** (this underpins everything).

### T02 — Programming *(core spine)*
Writing code well. Syntax → logic → data structures in practice → clean code → debugging →
reading others' code → one language deep (start JS/TS for web, then Python for AI/data),
then a second paradigm later (a systems language like Go/Rust; a functional taste).
- **Prove-it:** build and ship 3 real apps solo; fix a bug in an open-source repo.
- Target: **L3** (this is your spine — go all the way).

### T03 — CS Theory *(the depth multiplier)*
Data structures & algorithms, Big-O/complexity, recursion, trees/graphs, hashing, dynamic
programming; then how languages/compilers/memory/concurrency work; automata & computation theory.
- **Prove-it:** implement core DS&A from scratch; solve algorithm problems; explain time/space
  trade-offs of your own code.
- Target: **L2–L3** (separates engineers from code-typists).

### T04 — Mathematics *(the compounding base, lifelong)*
The math *under* everything. Order: (1) discrete math + logic (for CS), (2) linear algebra
(for ML/graphics), (3) calculus, (4) probability & statistics (for data/ML), (5) optimization.
Learn each when a track needs it — but don't skip it; it caps your ceiling everywhere.
- **Prove-it:** derive gradient descent; explain why a neural net trains; reason about probabilities correctly.
- Target: **L2** broadly, **L3** in linear algebra + probability if AI is your spine.

### T05 — Web & Software Systems
Frontend (HTML/CSS/JS, React/Next.js), backend (APIs, servers, auth), databases (SQL +
NoSQL, schema design), system design (caching, queues, load balancing, scaling), software
architecture, testing. You already have Node + Vercel — huge head start.
- **Prove-it:** design + ship a full-stack app that real users use; whiteboard a scalable system.
- Target: **L3** if software is your spine.

### T06 — DevOps & Infrastructure
Linux administration, containers (**Docker**), orchestration (**Kubernetes**), CI/CD,
cloud (AWS/GCP — and Vercel for the easy path), infrastructure-as-code (Terraform), observability,
networking deeper. *This is where you learn "Red Hat" too — RHEL is enterprise Linux.*
- **Prove-it:** containerize and deploy an app; run a real K8s cluster; set up a CI/CD pipeline.
- Target: **L2** (founder literacy; deeper if infra is your spine).

### T07 — Data Science, AI & ML *(likely co-spine for a 2026 founder)*
Data wrangling (Python, pandas) → statistics/ML foundations → classical ML → deep learning
(neural nets, training) → modern AI (transformers, **LLMs**, embeddings, **RAG** — recall
your `turbovec` research — fine-tuning, agents). Heavily depends on **T04 math**.
- **Prove-it:** train a model from scratch; build a RAG app; ship an AI product (your PLAN.md product).
- Target: **L3** if AI is your spine (it pairs perfectly with founding now).

### T08 — Cybersecurity *(after systems literacy)*
How systems break and how to defend them. Networking/web security foundations → **offensive
(red team):** Kali Linux, recon, exploitation, web app hacking (OWASP), **CTFs** → **defensive
(blue team):** hardening, detection, incident response → crypto basics. *Kali = the pentest
distro; "Red" usually means red-team (offense). RHEL/Red Hat is a Linux distro (T06), not security —
worth knowing the distinction.*
- **Prove-it:** complete CTF challenges; find & responsibly report a real vulnerability; harden your own app.
- Target: **L2** (founder must understand threat models; deeper only if security is your spine).
- ⚠️ Ethics/legality: only test systems you own or are authorized to. This is non-negotiable.

### T09 — Hardware & Low-Level
How computation physically happens: digital logic, CPU architecture, memory hierarchy,
assembly basics, operating systems internals, GPUs (why they matter for AI). Demystifies
the whole stack you build on.
- **Prove-it:** explain the full path from your code to electrons; reason about why code is slow/fast.
- Target: **L1–L2** (literacy; the abstractions above are where you mostly live).

### T10 — VR/AR/Spatial Computing
3D math & graphics (you already touched WebGL — FIELD/MONOLITH), game engines (Unity/Unreal),
spatial computing, headset platforms. Builds on T04 (linear algebra) + T05 + T09.
- **Prove-it:** ship an interactive 3D/AR experience.
- Target: **L1–L2** (a frontier breadth area; deepen if it becomes your spine).

### T11 — Business & Founder Craft *(run from day 1)*
Product (problem discovery, MVP, iteration), customers/sales, pricing, unit economics,
fundraising, hiring/leadership, strategy, finance. Learn by *doing* — a tiny real business
teaches more than any book. Pair with reading the canon (founders, strategy, sales).
- **Prove-it:** get a paying customer; ship a product people use; understand your numbers.
- Target: **L3** (this is the other half of "founder" and most technical people neglect it).

### T12 — Content & Distribution *(run from day 1)*
Building an audience: short-form video, writing, storytelling, personal brand, SEO, the
algorithms of YouTube/Instagram/X. Distribution is a superpower — the best product loses to
the best-distributed one. Your build-in-public journey is the content.
- **Prove-it:** grow a channel to a real, engaged audience; one piece that breaks out.
- Target: **L2–L3** (compounds for life).

### T13 — Stores & Commerce *(when you have something to sell)*
Shopify, e-commerce, digital products, payments, conversion, ops. Start only when you have a
real product (physical or digital) — don't build a store with nothing to put in it.
- **Prove-it:** a live store that makes a sale.
- Target: **L1–L2** (a channel, not usually the spine).

---

## Choosing your spine (the one decision that matters most)
For a tech founder in 2026, the highest-leverage spine is **Software (T02/T05) + AI/ML
(T07)**, on a strong base of **CS theory (T03) + math (T04)**, with **everything else to
literacy**. That's the profile that lets you build the product *and* the company.
Revisit this choice every quarter as you learn what you love and what the market rewards.

> Next file to create when you start a track: `curriculum/01-foundations.md` (detailed
> syllabus + resources + projects for T01). We flesh out each track on arrival — learn as you go.
