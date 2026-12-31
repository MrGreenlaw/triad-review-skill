# Simplify (Musk) and Optimize (Cook)

Source material for steps 4 and 5 of the triad review. Both frameworks exist to fight the same enemy — **effort spent on things that should not exist.** Musk's version attacks it at the design layer; Cook's attacks it at the operating layer.

---

## Musk's Algorithm

Musk describes a five-step engineering process he installed at SpaceX and Tesla, documented in Isaacson's biography and repeated by Musk in interviews. He says he became "a broken record" about it on purpose. **The order is the point.**

### 1. Make the requirements less dumb

Question every requirement. Each one should come with the name of the person who made it — never a department. You can't interrogate "legal" or "safety"; you can interrogate a person. An ownerless requirement is often an orphan: added by someone who left, for a concern that has since evaporated.

Requirements from smart people are the *most* dangerous, because they get questioned least. Musk explicitly includes his own.

Why it goes first: otherwise you get the perfect answer to the wrong question. Everyone was trained in school to answer the question rather than challenge it — you don't tell the professor the question is dumb. That conditioning is the bug this step patches.

**In a triad review:** the requirement audit (step 0) is this step. Ideas arrive pre-loaded with constraints the user never chose — platform, format, business model, audience — inherited from habit or from how the last project happened to work.

### 2. Delete the part or the process

Try very hard to delete. The bias to add "just in case" is overwhelming, and people remember the pain of deleting something they later needed far more vividly than the cost of the twenty things they kept and never used.

The calibration rule: **if you don't end up adding back about 10% of what you deleted, you didn't delete enough.** Zero add-backs doesn't mean you were careful; it means you were timid. Musk's framing to his teams was to deliberately over-delete, expecting one in ten things to come back.

**In a triad review:** most ideas are three ideas wearing a trench coat. Deleting features, audiences, platforms, and phases usually reveals which one of the three was the actual idea.

### 3. Simplify and optimize

Only now. "The most common error of a smart engineer is to optimize a thing that should not exist." Musk's own expensive lesson: Tesla optimized, accelerated, and automated things that were later deleted entirely — including robots installed to fit parts that shouldn't have been in the design.

### 4. Accelerate cycle time

Once you're moving in the right direction and moving efficiently, you're still moving too slow. Shorten the loop. But do it after the first three steps, or you're just getting to the wrong place faster.

**In a triad review:** the loop that matters is idea → real signal from a real user. Anything that shortens that is acceleration. Anything that shortens the build but not the loop is not.

### 5. Automate

Last. Always. The Nevada and Fremont factories automated everything up front and then had to physically tear hundreds of robots out — reportedly cutting a hole in the side of the building to get the equipment out. Automation is expensive to set up and it hard-codes whatever it automates. Hard-coding a bad process is worse than leaving it manual, because manual bad processes are easy to change.

**In a triad review:** the user builds software, so this bites often. Automating, abstracting, or building a "platform" version of a workflow that has not yet been done by hand, for a real user, is the single most common way a good idea turns into a dead repo.

### The corollary worth keeping

"The best part is no part. The best process is no process."

---

## Cook's discipline

Cook is the counterweight. Musk's algorithm tells you how to make one thing lean. Cook's discipline tells you which things get to exist at all, and how to stop value from rotting once they do.

### Focus: the cost of yes

Cook, on Apple: they are the most focused company he knows of; they say no to good ideas every day, and no to *great* ideas, specifically to keep the number of things they focus on very small so that enormous energy can go behind the few chosen. He's also said Apple believes in saying no to thousands of projects so it can focus on the few that truly matter.

The operative asymmetry: **saying no to a bad idea is free; the discipline is saying no to a good one.** Any review that only rejects bad ideas isn't doing the hard half of the job.

**In a triad review:** every PURSUE must name what loses. If a "yes" costs nothing, the reviewer hasn't found the real cost yet.

### Inventory is fundamentally evil

Cook's line: inventory is fundamentally evil, and you should manage it like you're in the dairy business — past its freshness date, you have a problem. His reasoning was concrete: in tech, inventory depreciates roughly 1–2% per week just sitting there. Arriving at Apple in 1998 he found around $400M in unsold inventory, and drove it down brutally — cutting suppliers, closing warehouses and factories, and collapsing inventory turnover from weeks to days.

The generalization that matters here: **unrealized value decays.** Not just physical stock — any work that has been done but not yet exposed to reality:

- Code written but not shipped
- Features built but not released
- Work done but not invoiced
- Designs finished but not shown to a client
- Ideas parked in a notes app
- A product that exists but has no user

All of it is depreciating, and worse, it's depreciating *silently*, which is why it feels free to accumulate.

**In a triad review:** ask where the plan *creates* inventory, and prefer the version of the plan that converts work into feedback fastest and holds the least unrealized value at any moment.

### The bottleneck

Cook's operational instinct was to find the single constraint governing throughput and attack that — not to make broad improvements across the board. Marginal gains on a step that isn't the constraint produce nothing, and worse, they may be gains on a step that step 2 of the Algorithm would have deleted.

Name **one** bottleneck. Naming three means you haven't found it.

### Preparation, then intuition

Cook: intuition is critical in virtually everything, but without relentless preparation and execution it's meaningless. That is the exact relationship between the Analyst section and the verdict in this skill. Gut calls are allowed — *after* the data. Never instead of it.
