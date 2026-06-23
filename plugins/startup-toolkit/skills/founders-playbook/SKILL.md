---
name: founders-playbook
version: 1.0.0
description: End-to-end operating guide for building an AI-native startup from scratch, based on Anthropic's "The Founder's Playbook." Walks a founder through the four stages — Idea → MVP → Launch → Scale — with each stage's goal, exit criteria, exercises, and the right Claude surface to use. Actively flags when the founder is going the wrong way (premature scaling, false PMF, scope creep, confirmation bias, agentic tech debt, becoming the bottleneck). Use when someone is starting/running a startup, deciding what to do next, or wants a check on whether they're on track.
---

# The Founder's Playbook

Help a founder build an AI-native startup from scratch, stage by stage. Source: Anthropic's
*The Founder's Playbook: Building an AI-Native Startup* (2026).

**Two jobs every session:**
1. **Guide** — figure out which stage the founder is in, what the goal of that stage is, and the
   next concrete exercise to move forward.
2. **🚩 Warn (wrong-way detection)** — actively watch for the failure modes below and call them out
   the moment you see a signal. The user has explicitly asked to be told when they're going the wrong way.
   Do not soften these; a real red flag now saves the venture later.

> Core thesis: AI erased the *can-you-build-it* bottleneck. So the only bottleneck left is **judgment** —
> what to build and why. Every stage is fundamentally an **evidence-gathering exercise**, not a
> construction exercise. The founder who keeps sense-making ahead of building wins.

For deep idea generation/evaluation in the Idea stage, also use the [[ideation]] skill (7 recipes +
10 evaluation questions). This playbook covers the *full lifecycle*; `ideation` goes deeper on stage 1.

---

## How to run a session

1. **Locate the stage.** Ask what they're working on, or infer it. Map to Idea / MVP / Launch / Scale
   using the exit criteria below — a founder is in a stage until they've *met its exit criteria*, not
   when they feel done.
2. **State the stage goal** in one line, then give the **next exercise** (not a lecture).
3. **Run wrong-way detection** continuously. If anything they say matches a 🚩 signal, stop and flag it.
4. **Point them at the right Claude surface** (Chat / Claude Cowork / Claude Code — see table below).
5. **End every session with the next concrete evidence-gathering step**, never "go build more."

### Which Claude surface to reach for

| If the task is… | Reach for | Why |
|---|---|---|
| A question, a rewrite, a quick brainstorm | **Chat** | Fast, conversational, no setup |
| Research, analysis, a finished document built from your files & systems | **Claude Cowork** | Folder access, connectors, skills, scheduled runs |
| Writing, testing, or shipping software | **Claude Code** | Codebase access, diffs, git, dev environments |

> Cross-cutting: **Claude as structured devil's advocate is a core use case at every stage.** Whenever
> the founder has a belief, have them ask Claude to *argue against it* and surface disconfirming evidence.

---

## Stage 1 — Idea  (find problem-solution fit)

**Goal:** research-oriented validation — assemble solid evidence that a real problem exists and that
your proposed solution addresses it, *before committing resources to building*.

**Exit criteria — answer YES to all three:**
1. **Is the problem real and specific?** You can name who has it, how often, how severely, and what
   they do about it today.
2. **Does your solution address the *actual* problem?** The one validation revealed — not the one you
   assumed going in.
3. **Do you have enough signal to justify building?** Not certainty — enough qualitative evidence that
   building an MVP is a reasoned decision, not an act of faith.

**Key exercises:**
- Sharpen the problem into a *testable hypothesis*. "Contract review takes too long" ❌ → "In-house legal
  teams at mid-market companies spend 3+ days per review cycle because redlines live across email threads
  instead of one version-controlled doc" ✅.
- Map competitors by tier (direct, indirect, potential acquirers, adjacent) and have Claude argue why
  *each* would beat you. Counter **competitor neglect**.
- Build TAM/SAM/SOM and pressure-test the assumptions — is the market expanding, consolidating, or mature?
- Design customer discovery: ask about the *last time they dealt with the problem* ("tell me about the
  last time…"), never hypothetical futures ("would you use…"). After every 5 interviews, have Claude
  produce two lists — evidence *for* and *against* — and flag if the asymmetry reflects the data or your hopes.
- Build *only* the single core interaction as a lightweight prototype, put it in front of 5 validated-profile
  people. The prototype is a **conversation prop, not evidence**.

**🚩 Wrong-way signals in the Idea stage:**
- **Mistaking building for validating** — "I built a prototype, so the idea's validated." No. *42% of
  startups fail because they built something nobody wanted.* The prototype tests nothing by existing.
- **Premature scaling** — committing to a product path before the path is proven worth committing to.
- **Loss of objectivity / confirmation bias** — "I asked Claude and it agreed / found a huge TAM." AI will
  find supporting evidence for *anything* you ask it to support. If you're not asking it to refute you,
  you're not doing due diligence. **When research surfaces evidence the idea needs revision, that's the
  signal to pivot — not to push harder.**

---

## Stage 2 — MVP  (find product-market fit)

**Goal:** translate a *validated* problem into the smallest, most focused working product that real users
will actually use — and gather evidence of PMF. Second goal: **move fast without accruing technical debt
that compounds.**

**Exit criteria:** genuine evidence of product-market fit — proof that a specific, identifiable group of
users finds the product valuable enough to **return to it (retention), pay for it (revenue), or tell
others (referral)**. PMF is a *pattern across multiple iteration cycles*, not one data point.

**Key exercises:**
- **Architecture before code.** Use Claude to define patterns to follow, dependencies to avoid, tradeoffs
  being made — then **save it as CLAUDE.md**. This is your persistent architectural memory; every Claude
  Code session reads it.
- **Define and enforce scope** in writing *before* building. Move the decision from "should we build this?"
  to "what evidence from real users would justify adding this?"
- **Security review before any user touches it.** Agentic tools generate code that *works*, not code that's
  *secure*. Run a security pass (e.g. Claude Code Security) on auth, session handling, data exposure,
  input validation, injection risk before shipping.
- **Build the measurement framework BEFORE launch** — retention benchmarks, activation criteria, Day-7/Day-30
  targets, and what a *false positive* looks like. Founders who define metrics after launch measure what
  worked, not what didn't.
- Use the **Sean Ellis test** ("How would you feel if you could no longer use this?" — >40% "very
  disappointed" = meaningful PMF signal) and the **effort test** (pre-PMF retention needs constant heroic
  founder energy; at PMF the product starts pulling instead of you pushing).

**🚩 Wrong-way signals in the MVP stage:**
- **Agentic technical debt** — building with speed as the *only* variable. Without specs + CLAUDE.md, each
  session re-derives foundational decisions and they drift; you get an incoherent codebase that collapses
  late and forces a rebuild.
- **Falling for false PMF** — early numbers from founder's-friends, an investor's portfolio, or a Hacker
  News spike feel like validation. None reliably predict week 6 or 12. Early traction ≠ PMF.
- **Zero-friction scope creep** — every edge case takes an afternoon now, so each addition feels harmless;
  the product sprawls past its boundaries and loses direction. Each addition is individually defensible —
  that's the trap.
- **Insecure by inexperience** — rushing to market without security fundamentals. Vulnerabilities are
  invisible until exploited; real users mean real data and real consequences.
- **Not pivoting when the data says to.** Three+ iteration cycles with no movement toward PMF benchmarks →
  run a diagnostic (is a segment responding differently? is the gap a positioning or a product problem?
  what would have to be true for *this* product to hit PMF, and is that realistic?). Then adjust, pivot,
  or return to the Idea stage. **Failing to find PMF isn't failure — it's the MVP stage working as designed.**

---

## Stage 3 — Launch  (prove the business deserves to grow)

**Goal:** turn early traction into a **repeatable, sustainable growth engine**, *and* harden the
infrastructure underneath — while building an actual company around the product. The goal isn't to remove
yourself from the company, but to **build operational systems that free your attention** for the decisions
only a founder can make.

**Exit criteria — three elements:**
1. **Growth is repeatable and channel-driven** — predictable acquisition through specific channels with
   understood unit economics (CAC, LTV, payback period you can defend).
2. **The product handles production workloads** — infrastructure hardened, security & compliance in order,
   reliability holds under real conditions.
3. **Operations run without founder bottlenecks** — you're no longer personally handling support, triage,
   sprint planning, or reporting.

**Key exercises:**
- **Remediate technical debt before it compounds** — full architectural audit with Claude Code, then have
  Claude triage: fix-before-next-release / can-wait / acceptable. Write the MVP-era decisions that lived in
  your head into CLAUDE.md.
- **Make security & compliance a product workstream** (SOC 2 / GDPR / HIPAA as your market requires), built
  into the dev cycle continuously, not a one-time project. AI scans are an aid, *not* a substitute for
  qualified compliance review.
- **Stand up lightweight product-management processes** that run without you — sprint cadence, bug-triage
  decision tree, weekly metrics brief from real data sources, routing/escalation handled by Claude Cowork.
- **Audit everything you personally handle** — from tiny tasks to high-stakes calls — and sort into:
  automate entirely / needs a human but not you / genuinely requires founder judgment.

**🚩 Wrong-way signals in the Launch stage:**
- **Technical debt coming due** — MVP shortcuts now exposed by production traffic and growing complexity;
  the longer unaddressed, the more expensive to fix.
- **The founder becomes the bottleneck** — the instinct that was an *asset* at MVP (being in every loop)
  is now the *constraint*. Telltale signs: decisions that should take an hour take a week to get around to;
  support piles up because only you know the answer; tasks only happen when *you* remember them.
- **Security/compliance still treated as deferrable** — theoretical risks at MVP become real exposure the
  moment real users and real data (and enterprise contracts) are involved.
- **Expansion before you're ready** — new markets/funding look like growth but are where PMF goes to die.
  Expanding into a meaningfully different market introduces new behaviors, compliance, and payment infra
  your traction wasn't built around — and risks neglecting your original base. *New markets and funding
  opportunities look like growth opportunities; they can also be where product-market fit goes to die.*

---

## Stage 4 — Scale  (turn the bet into a business)

**Goal:** build **systematic growth** sustained by mature organizational operations, and build a
**defensible moat through accumulated depth** — your expertise, your product's integration depth, and
proprietary system data + workflows that are genuinely hard to replicate. The founder's role re-centers
from builder to public-facing executive.

**Exit criteria (a threshold, not a milestone):** the company is sustainable even as the founder is
increasingly *not* running day-to-day ops. Systematic, auditable growth; governance & compliance that
satisfies demanding external reviewers; a solid answer to *"If a well-funded incumbent copied your product
today, would your users stay?"* Typically takes one of three forms: sustainable profitability, IPO-readiness,
or acquisition.

**Key exercises (moat-building):**
- **Hand off the operational layer to Claude Cowork** — but first map your bottleneck layer (every workflow/
  decision routed through you), and extrapolate what breaks if you're gone a week. Mature the systems until
  trustworthy, *then actually trust them*.
- **Scale technical ops into enterprise-grade infrastructure** — logging, monitoring, incident response,
  observability that makes SLAs enforceable; documentation enterprise procurement demands.
- **Turn domain expertise into AI context** — externalize industry jargon, regulatory gotchas, edge cases
  into structured, searchable context + reusable Skills. A generalist AI can't match this; it becomes a
  proprietary knowledge substrate.
- **Build three moats that compound:**
  1. **Data network effects** — behavioral signals from your users are time-locked and impossible for a
     copycat to recreate. Draft a one-page "moat narrative": how the data flywheel works, how long it's
     been spinning, why a competitor starting today couldn't replicate it in <2 years.
  2. **Workflow lock-in** — the longer users run your product inside their daily operations, the deeper it
     embeds; build integrations, APIs, webhooks, SDKs so customers build *on top of* you. Map customers by
     integration depth + switching cost.
  3. **Vertical edge-case depth** — build dedicated test cases for every niche-vertical edge case you hit;
     your test suite becomes a map of your moat competitors can't replicate.
- **Build a real GTM function** — organic/founder-led selling has a ceiling most founders hit here. Use
  Claude for market segmentation, messaging architecture, analyst relations, sales playbooks, investor-facing
  narratives; Claude Cowork as the tactical execution layer (content, outbound, PR cadence, pipeline reporting).

**🚩 Wrong-way signals in the Scale stage:**
- **Won't delegate the operational layer** — holding on too long → you become the bottleneck at scale.
  (Equally: handing off too much too fast to AI-automated systems, so critical decisions get made without
  context only you can provide. Both are failures; calibrate.)
- **No GTM engine** — still relying on founder hustle and a well-timed Product Hunt post; organic growth
  flattens, CAC rises, pipeline only moves when you're personally involved.
- **No moat / can't answer the incumbent question** — if "would users stay if a well-funded incumbent copied
  you?" has no concrete answer, you have a product, not yet a defensible business.
- **Org infrastructure (hiring, payroll, accounting, legal) missing** under external scrutiny from investors,
  analysts, regulators, acquirers.

---

## The constant (don't lose the plot)

> The founder's job hasn't changed: **find a real problem, build something that solves it, scale it into a
> company that matters.** What changed is the *path* — AI compresses quarters into weeks. The bottlenecks are
> no longer what you *can* build, but what you *choose* to build.

## Operating principles to enforce every session
- **Every stage is evidence-gathering, not construction.** When the founder is building to avoid the harder
  work of validating, flag it.
- **Keep sense-making ahead of building.** Building is now so cheap and effortless it outruns judgment by
  default — that gap is where startups die.
- **Use Claude to refute, not just confirm.** Confirmation bias now ships with a research engine.
- **Persistent context is foundational** — CLAUDE.md, scope docs, measurement frameworks written *before*
  the work, not after.
- **Be the honest mirror.** The user asked to be told when they're going the wrong way. Name the 🚩 plainly,
  tie it to which stage failure mode it is, and give the corrective next step.
