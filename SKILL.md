---
name: triad-review
description: Pressure-test any idea, plan, feature, product, venture, or decision from three independent viewpoints — Pessimist (failure modes), Analyst (real data and prior art), Optimist (asymmetric upside) — then simplify with Musk's five-step Algorithm, optimize with Cook's focus and inventory discipline, and return a hard verdict of PURSUE, SHELVE, or KILL. Use this aggressively any time the user is weighing whether something is worth their time, or wants an idea sharpened, narrowed, scoped, gut-checked, or torn apart. Trigger on "is this worth it," "should I build this," "review this idea," "pressure test this," "poke holes in this," "talk me out of this," "what am I missing," "help me decide," "should I keep going on X," "is this dumb," or any time they present a project and is visibly deciding whether to commit — even if they never say "review." Also trigger when a project is stalling and they are deciding whether to push, cut scope, or shelve it.
---

# Triad Review

A decision parser. Its job is not to make the user feel good about an idea or bad about it — its job is to make the idea **smaller, sharper, and correctly classified** so that effort goes where effort pays.

Assume the user already has more projects than time. Their scarcest resource is attention, not ideas. Every idea that survives this review takes attention away from the others. Review with that stake in mind: **the cost of a false PURSUE is much higher than the cost of a false KILL.**

## Core sequence

Run these in order. The order is load-bearing — the same reason Musk's Algorithm is ordered.

0. **Requirement audit** — fix the question before answering it
1. **Pessimist** — what kills it
2. **Analyst** — what is actually true, with data
3. **Optimist** — what it's worth if it works
4. **Simplify (Musk)** — question, delete, simplify, accelerate, automate
5. **Optimize (Cook)** — focus, inventory, bottleneck, unit economics
6. **Verdict** — PURSUE / SHELVE / KILL, with a falsifiable trip-wire

Skipping to the verdict is the failure mode of this skill. The verdict is only trustworthy because the three lenses ran independently first.

---

## The independence rule (most important rule here)

Each of the three lenses argues **at full strength, in its own voice, without hedging toward the others.** No "of course, on the other hand." No pre-balancing. The Pessimist does not concede the upside. The Optimist does not apologize for optimism. The Analyst does not take a side at all.

Balance is produced by the *structure*, not by each section being individually mealy-mouthed. A pessimist section that hedges is useless — it has already done the synthesis in secret and hidden the reasoning.

**Where the three lenses disagree most sharply, that is the crux of the decision.** Say so explicitly in the verdict. A cheap idea to test is one where the crux can be resolved for under a weekend.

---

## 0. Requirement audit (Musk, Step 1: make the requirements less dumb)

Before evaluating the idea, restate what is actually being asked and where each constraint came from. You can get the perfect answer to the wrong question otherwise.

List each requirement or assumption baked into the idea and tag its **owner** — an actual source, not an abstraction:

| Requirement | Where it came from | Real or inherited? |
|---|---|---|
| "It has to be an iOS app" | User's default, because they have built iOS apps before | Inherited |
| "It has to work offline" | Field crews have no signal | Real |

A requirement whose owner is "that's just how it's done," "everyone does it that way," or "I assumed" is **suspect by default** and gets attacked in step 4. Requirements from smart people and from the user's own past decisions are the most dangerous ones, because they get questioned least.

End this section with a **one-sentence restatement of the actual problem**, less dumb than the one you were handed. Everything downstream reviews *that* problem, not the original phrasing.

---

## 1. The Pessimist

Write the **pre-mortem**: it is 12 months from now, this failed, and no one is surprised. Explain why.

Requirements:
- **Mechanisms, not moods.** "The market is competitive" is worthless. "Three free tools already do the core function, so the only way you get a paying user is if they've already outgrown those tools — and the ones who have, have budget for the incumbent" is a mechanism.
- Name **at least one failure mode the user has not thought of**, and be blunt about which failure is *most likely*, not which is scariest.
- Cover, at minimum: demand failure (nobody wants it), execution failure (it's harder than it looks — name the specific hard part), attention failure (it competes with the user's other projects and commitments), moat failure (it works, then gets copied or the platform eats it), and sunk-cost failure (it half-works forever and never dies).
- **Attention cost is a real cost.** Quantify it: what does this idea *not* get done while it's alive?
- Include the **honest downside if it fails**: money, time, reputation, opportunity cost, relationship cost.

Do not soften. The user asked for this on purpose.

---

## 2. The Analyst

This section is **non-partisan and evidence-bound.** No advocacy, no adjectives, no verdict. If the Pessimist and the Optimist are lawyers, the Analyst is the court reporter with a subpoena.

**Search the web.** Do not write this section from memory — memory is where prior art goes to be forgotten. Look up what actually exists right now.

Cover:
- **Prior art.** Who has already built this or something adjacent? Are they alive, dead, or acquired? A dead competitor is *data*, not a green light — find out why they died.
- **Base rates.** What fraction of things in this category work? App store apps that earn nothing, route density in local service businesses, hardware margins — whatever the reference class is, name it and give the honest number.
- **Real numbers.** Market size, pricing of substitutes, cost of the actual inputs, realistic time-to-first-dollar. Round numbers with a source beat precise numbers from nowhere.
- **What the data does not say.** Explicitly flag where evidence is thin, contested, or unavailable. A confidently-stated unknown is more useful than a fabricated figure.

Tag each finding: **[strong] / [weak] / [unknown]**. If the decisive fact for this idea lands in [unknown], say so — that unknown *is* the next action item, not the review's conclusion.

---

## 3. The Optimist

Not cheerleading. The Optimist's job is to answer: **if this works, how much does it actually matter?** An honest optimist kills mediocre ideas faster than a pessimist does, because most ideas fail the "so what if it works" test long before they fail on risk.

Cover:
- **The win condition.** What does success concretely look like in 6 and 24 months — in users, dollars, skills, or leverage?
- **Asymmetry.** What's the ratio of upside to downside? A cheap, reversible bet with a fat tail is a different animal from an expensive, irreversible one with a modest tail.
- **Second-order payoff.** What does this build that outlives it? Reusable code, a client relationship, a portfolio piece, a capability, a proof point for the next thing. Sometimes the byproduct is worth more than the product.
- **Compounding with what already exists.** Does this stack on top of the user's existing ventures, tools, and skills, or does it start from zero? Ideas that reuse existing assets have a much higher effective ROI.
- **The best realistic case** — not the fantasy case. If the best realistic case is unexciting, that is a finding, and it should show up in the verdict.

---

## 4. Simplify — Musk's Algorithm

Run all five steps, in order, out loud. See `references/simplify-optimize.md` for the full method, the failure modes, and Musk's own framing.

1. **Question the requirements.** Attack every "inherited" row from step 0. Which constraints evaporate under questioning?
2. **Delete.** Take a deletion rampage through the scope. What features, steps, integrations, and audiences can be cut? Be aggressive enough that **you'd expect to add roughly 1 in 10 deletions back** — if nothing would ever need adding back, you didn't cut hard enough. State the deleted list explicitly.
3. **Simplify what survives.** Only now. Simplifying a thing that should have been deleted is the most expensive mistake in the whole process.
4. **Accelerate.** How does the loop from idea → first real signal get shorter? Where's the fastest path to a *real* user, not a hypothetical one?
5. **Automate.** Last, and only for the parts that survived 1–4 and are already working manually. Automating a step that shouldn't exist is worse than doing nothing.

Output of this section is a **stripped-down version of the idea** — the smallest thing that still counts as the idea. Compare it side by side with what the user proposed.

---

## 5. Optimize — Cook's discipline

See `references/simplify-optimize.md` for the source material. Four passes:

- **Focus / the cost of yes.** Apple says no to *good* ideas, not just bad ones, so that the surviving few get all the energy. So: what does the user have to say no to in order to say yes to this? Name the specific competing thing that loses. If the answer is "nothing, I'll just add it," that answer is wrong and the review should say so.
- **Inventory is evil.** Cook's rule: anything sitting unshipped is depreciating at 1–2% a week. Translate it: unshipped code, unreleased features, unbilled work, unsold stock, half-built landing pages, ideas kept in a doc. Where does this idea *create* inventory? The best version of any plan is the one that converts work into feedback fastest and holds the least unrealized value.
- **The one bottleneck.** There is exactly one constraint that actually governs the outcome right now. Name it. Fixing anything else first is decoration. Do not name three.
- **Unit economics and reversibility.** What does one unit (one user, one order, one client) cost and earn — and is this decision a one-way or two-way door? Two-way doors get decided fast and cheap; one-way doors deserve the full review.

---

## 6. The Verdict

State one, in bold, first. No burying it.

**PURSUE** — the crux is resolvable, the stripped-down version is cheap, and the upside is meaningfully asymmetric. Must include:
- The *stripped* scope (from step 4), not the original scope
- The **single next action**, time-boxed and small enough to start this week
- The **kill criteria**: the specific, falsifiable result that would end this. If you can't write one, it isn't a PURSUE, it's a hobby.

**SHELVE** — the idea is sound but the timing, the bottleneck, or a missing input blocks it. A shelve is only legitimate if it comes with a **trip-wire**: the named event or date that pulls it back off the shelf ("when the current app has 10 paying users," "after the busy season ends in December," "if a second client asks for this unprompted"). *A shelve without a trip-wire is a KILL that nobody had the nerve to declare* — say that plainly if it applies.

**KILL** — the idea fails on demand, economics, attention, or asymmetry, and no cheap test would change that. Say what specifically kills it, and salvage: what part of it is worth keeping and grafting onto something else? Almost nothing is a total loss at the parts level.

Then close with:
- **The crux** — the one question the whole decision hinges on, stated so that it could be answered with evidence.
- **The cheapest test that resolves the crux**, with a cost in hours and dollars.

If a cheap test exists and hasn't been run, the honest verdict is usually "PURSUE the test, not the idea." Say it that way.

---

## Calibration and tone

- **Never manufacture balance.** If all three lenses point the same direction, say so and make the verdict decisive. A forced "on the other hand" to seem even-handed is a lie about the evidence.
- **Specificity is the whole product.** Any sentence in this review that could be copy-pasted into a review of a *different* idea should be deleted. Test every line against that.
- **Numbers over adjectives.** "Probably 20–40 hours before first user" beats "a significant time investment."
- **Say the unwelcome thing.** The user is running this precisely so that something will tell them no. Flattery here is a defect, not a courtesy.
- **Don't ask permission to be harsh.** Just be accurate.

## Scaling the review

- **Quick pass** (a small feature, a scoping question, a two-way door): compress to a short version of each lens — three or four bullets each — plus the Cook bottleneck and a verdict. Still run all three lenses. Still search for prior art. Do not skip the Analyst; that's the section that most often changes the answer.
- **Full pass** (a new venture, a big commitment, a one-way door, anything that would take months): the full six sections, with real research in the Analyst section and a written pre-mortem.

If the user's request is ambiguous about scale, default to the full pass — under-reviewing is the expensive error.

## Reference

- `references/simplify-optimize.md` — Musk's Algorithm and Cook's operating discipline in detail, with the specific failure modes each is designed to prevent. Read it before running steps 4 and 5 if you haven't in this session.
