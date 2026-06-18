---
name: buyers-blueprint
description: >-
  Stage 1 of the MarketSauce avatar system. Use this skill when the user wants to
  turn a product or service into a deep buyer's blueprint / marketing avatar using
  the MarketSauce Method. Triggers include "create a buyer's blueprint", "build a
  marketsauce avatar", "run the blueprint for", or pasting a product with its
  segment/niche/context. This skill runs the Section I prompt chain — segment
  analysis, psychosocial deep-dive, causes, solutions, offers — with hybrid web
  research, and writes the blueprint as a Markdown file. After producing the
  blueprint it STOPS and waits for user approval before Stage 2 (creative-brief).
  Do NOT use this skill to write the creative brief or content — those are Stage 2
  (creative-brief) and Stage 3 (content-engine).
---

# Buyer's Blueprint — Stage 1 (MarketSauce Section I)

## What this skill does

Turns a product into a **Master Buyer's Blueprint**: a deep marketing avatar
built through the MarketSauce Method's Section I chain. Output is one Markdown
file in `briefs/`. After writing it, this skill stops and asks the user to
approve before Stage 2 (`creative-brief`) runs.

## Before starting

Read `references/method-notes.md` for the method structure. This skill implements
the methodology in original wording — it is not a copy of the source book.

## Inputs — the four MarketSauce variables

Collect these from the user. If any are missing, ask once, briefly:

- **[Product/Service]** — what is being sold.
- **[Segment]** — the broad market.
- **[Niche]** — the specific subgroup.
- **[Context]** — background: the seller, who they serve, how, value
  proposition, goals. Richer = sharper.

If the user gives only a loose idea, infer reasonable values for Segment and
Niche, state them as assumptions, and proceed.

## Core principle

Through all of the research steps, **focus on the human being researched, not
the product.** The product is deliberately kept out of the picture until the
Offers step at the end. Write psychology in visceral, specific, concrete
language — never generic traits that could describe anyone.

## Process

### Step 1 — Hybrid research
Before writing, run real web research to ground the blueprint in evidence.
Search for: how this buyer actually describes their problems (forums, reviews,
communities), their real complaints and objections, what solutions they have
already tried, common myths in the space, and competing/alternative options.
Scale to the product — roughly 5-10 searches. The book reasons from context
alone; this automation grounds it in real-world language and evidence.

### Step 2 — Work the blueprint chain in order
Produce each section below, in sequence. Each builds on the last.

1. **Segment analysis.** Identify candidate market segments for the product.
   Pick the most promising one and analyze it across: Geographic, Demographic,
   Psychographic, Needs, Wants, Desires, Behaviors, Pain Points.
2. **Goals.** The buyer's #1 goal, and the layered motivations beneath it —
   why they want it, and why they want *that*.
3. **Primary & secondary complaints.** What this buyer actively complains
   about — the loud problems and the quieter ones.
4. **Psychosocial deep-dive:**
   - *Dreams* — the life/outcome they genuinely want.
   - *Objections* — why they would hesitate or say no.
   - *Negative feelings* — the emotions the problem creates.
   - *Ultimate fear* — the deepest fear underneath it all.
   - *Promises* — the transformation they most want to be true.
5. **Causes:**
   - *Mistaken beliefs vs. the truth* — what they wrongly believe, paired with
     the reality.
   - *The enemy* — what (system, myth, force) is positioned as to blame.
   - *Cause triggers & resolutions* — what sets the problem off, and what
     resolves each.
   - *Primary cause defined* — the single root cause, named clearly.
   - *Consequences* — what happens if it goes unsolved.
   - *Negative statistics* — credible, researched figures that show the
     problem's scale (cite sources).
   - *Bad habits* — the recurring behaviors that keep them stuck.
6. **Solutions:**
   - *False solutions* — what they have tried that did not work, and why.
   - *Success myths* — widely believed but wrong ideas about succeeding here.
   - *Topic challenges* — the genuinely hard parts of solving this.
   - *Expensive alternatives* — costlier paths they might otherwise take.
7. **Offers** (the product re-enters here):
   - *Offer benefits* — what the product does for this specific buyer.
   - *Offer reframe* — the new, sharper way to position it for them.
   - *Offer target* — the precise buyer the offer should be aimed at.

### Step 3 — Save and STOP
Save to `briefs/[slug]-blueprint.md` (`[slug]` = short kebab-case product name).
Present a short summary in chat and **stop**. Tell the user the blueprint is
ready for review and that Stage 2 (`creative-brief`) runs only once they approve.

## Output structure

```markdown
# Buyer's Blueprint: [Product/Service]

> Segment: [segment] | Niche: [niche]
> Created: [date] | MarketSauce Stage 1 of 3 | Status: AWAITING APPROVAL

## Inputs
[Product/Service, Segment, Niche, Context]

## 1. Segment Analysis
[Geographic / Demographic / Psychographic / Needs / Wants / Desires /
Behaviors / Pain Points]

## 2. Goals
[#1 goal and the layered motivations beneath it]

## 3. Primary & Secondary Complaints

## 4. Psychosocial Deep-Dive
### Dreams
### Objections
### Negative Feelings
### Ultimate Fear
### Promises

## 5. Causes
### Mistaken Beliefs vs. The Truth
### The Enemy
### Cause Triggers & Resolutions
### Primary Cause Defined
### Consequences
### Negative Statistics
### Bad Habits

## 6. Solutions
### False Solutions
### Success Myths
### Topic Challenges
### Expensive Alternatives

## 7. Offers
### Offer Benefits
### Offer Reframe
### Offer Target

## Research Sources
[Links / sources the blueprint was grounded in]
```

## Quality checklist before saving
- Is the psychology visceral and specific, or generic?
- Did web research actually shape the complaints, objections, and alternatives?
- Is the product kept out until the Offers section?
- Are negative statistics real and cited, not invented?
- Does every section trace back to the four inputs and the research?

## Hard rule
After saving the blueprint, STOP. Do not begin Stage 2. The user must approve.
