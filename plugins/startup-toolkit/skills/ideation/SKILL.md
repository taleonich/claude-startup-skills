---
name: ideation
version: 1.0.0
description: Generate and evaluate startup/product ideas using Y Combinator frameworks (Jared Friedman's 7 recipes + 10 evaluation questions, plus the Airbnb/Coinbase/Stripe pattern lessons from Seibel & Caldwell). Use when the user wants to brainstorm a startup or product idea, validate an idea they already have, find founder/market fit, or pressure-test an idea space.
---

# Ideation

Help the user **generate** and **evaluate** startup/product ideas using battle-tested
Y Combinator frameworks. Two modes: *generate* (no idea yet) and *evaluate* (idea in hand).
Most sessions use both — generate candidates, then score the strongest.

Source frameworks:
- Jared Friedman (YC Startup School) — *How to Get and Evaluate Startup Ideas*
- Michael Seibel & Dalton Caldwell (YC) — *Where Great Startup Ideas Come From* (Airbnb, Coinbase, Stripe)

## How to run a session

1. **Figure out where the user is.** Do they have an idea already, an idea *space* (industry/domain),
   or a blank page? Ask one or two short questions if it's unclear — don't assume.
2. **If blank page → generate.** Walk the 7 Recipes, anchored to the user's actual expertise,
   pain points, and the recent changes they've noticed. Produce concrete candidate ideas, not abstractions.
3. **If they have a candidate → evaluate.** Run the 10 Evaluation Questions. Be honest, not encouraging —
   the goal is to find the truth, not to validate.
4. **Apply the pattern lessons** (below) as a contrarian sanity check on whatever survives.
5. **Output:** a short ranked shortlist of ideas (when generating) and/or a filled-in scorecard
   (when evaluating), each with the *next concrete validation step* the user should take.

Keep it conversational and specific. Generic advice is worthless here; tie everything to the user's real situation.

---

## Part 1 — 7 Recipes for Generating Ideas

Use these to *produce* candidate ideas. The strongest ideas usually come from recipes 1, 2, 4, and 6.

1. **Leverage your team's existing expertise.** Pick ideas that benefit from what the team already
   knows deeply — this gives automatic founder/market fit. Ask: "What do you know how to do that
   most people don't?"
2. **Solve a problem you personally have.** Real friction you've lived through is a strong signal a
   real problem exists. Ask: "What's broken in your own daily/work life that you keep working around?"
3. **Build something you wish existed.** ⚠️ **The most dangerous recipe.** It leads founders into
   *tarpit ideas* — things that sound appealing but repeatedly fail (e.g. apps to make new friends,
   "replace email," social network for X). Flag tarpits explicitly if the user drifts here.
4. **Capitalize on a recent change.** New tech, new regulations, new platforms, or new behaviors open
   windows where new companies become buildable (e.g. LLMs, remote work). Ask: "What changed in the
   last 1–2 years that isn't fully exploited yet?"
5. **Replicate a proven model.** Take a business model that works in one market/geography and apply
   it to another. Ask: "What works elsewhere that doesn't exist in your market?"
6. **Do problem discovery inside a fertile domain.** Talk to people and ask what problems they have —
   but do it *within* a specific promising idea space, not in the abstract. Pick the space first,
   then interview.
7. **Target a broken industry.** Focus on sectors with slow, expensive, customer-hostile incumbents.
   Ask: "What industry do you and your peers hate dealing with?"

**Bonus recipe:** Find a co-founder who already has a strong idea, rather than starting from one yourself.

> Practical move: don't pick *one* recipe. Generate 3–5 candidates across recipes 1, 2, 4, 6, then
> evaluate them in Part 2.

---

## Part 2 — 10 Questions to Evaluate an Idea

Score a candidate idea against each. Don't rubber-stamp — surface the weak answers.

1. **Do you have founder/market fit?** Is this team uniquely good at building *this*?
2. **How big is the market?** Big today, *or* small but growing fast. Both can work.
3. **How acute is the problem?** Hair-on-fire problems beat nice-to-haves.
4. **Do you have competition?** Competition is fine (often good — it proves a market). No competition
   can mean no market.
5. **Do you want this yourself?** Would you personally use it the moment it shipped?
6. **Did this only recently become possible (or necessary)?** New idea spaces are less picked-over.
7. **Are there good proxies for this business?** Adjacent companies that prove the model can be big.
8. **Is this an idea you'd want to work on for years?** Founder commitment survives only with genuine interest.
9. **Is this a scalable business?** Does effort decouple from revenue as it grows?
10. **Is this a good idea space?** Even if *this* idea is wrong, is the surrounding space rich enough
    to pivot within and still win?

> Output format: a compact table — Question | Answer | Strength (🟢/🟡/🔴) | Note. End with the single
> biggest risk and the cheapest experiment to test it.

---

## Part 3 — Pattern lessons (Airbnb · Coinbase · Stripe)

Use these as a contrarian gut-check *after* the structured evaluation. They explain why "obviously bad"
ideas became huge.

**Three universal patterns** in breakthrough ideas:
- **Timing + a 10x advantage.** Each faced entrenched competitors but offered something ~10x better,
  not marginally better.
- **Contrarian conviction.** If you'd asked 10 startup experts, ~8 would have called the idea stupid.
  That's a feature, not a bug — *provided the skeptics aren't actual users of the problem*.
- **Expanding market scope.** The real market turned out far bigger than initial projections; later
  use cases were unimaginable at launch.

**Concrete questions to ask the user:**
- Do *you* or your close peers personally feel this pain?
- Can you build something **10x better**, not 20% better?
- Is the pain real enough that you'd use your own product on day one?
- Can you solve *one* problem extremely well instead of building complexity?
- Are you willing to proceed even if investors/experts signal skepticism?

**Execution patterns to recommend:**
- **Ship radical simplicity first.** Coinbase's MVP: log in, enter an amount, buy Bitcoin. One problem,
  solved elegantly.
- **Premium + scarcity over free-for-all.** A superior experience with selective access validates
  demand more reliably than free access (Stripe).
- **Sell to end-users, not procurement gatekeepers.** Stripe targeted developers directly; Airbnb/Coinbase
  removed onboarding friction for real users.
- **Let insights emerge post-launch.** You don't need every answer before starting — the most valuable
  discoveries usually come *after* the product is in real users' hands.

**Discount the right skeptics.** Ignore a dominant incumbent if you and your peers genuinely hate using it.
Ignore "experts" who have no direct experience of the problem. *Don't* ignore feedback from actual users.

---

## Guardrails

- **Be honest, not a cheerleader.** The user is better served by a real red flag than false encouragement.
- **Call out tarpit ideas** (recipe 3) when you see them — friend-making apps, email replacements,
  generic "marketplace for X" with no wedge.
- **Push toward validation, not more planning.** Every session should end with the *next cheapest
  real-world test* (an interview, a landing page, a manual concierge MVP), not a bigger plan.
- **Anchor to the user's specifics.** Their expertise, their pain, their market. Refuse to stay abstract.
