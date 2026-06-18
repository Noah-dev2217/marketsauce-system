---
name: creative-brief
description: >-
  Stage 2 of the MarketSauce avatar system. Use this skill only AFTER a Stage 1
  buyer's blueprint exists and the user has approved it. Triggers include "create
  the creative brief", "run stage 2", "build the strategic brief", or approval of
  a blueprint produced by the buyers-blueprint skill. This skill converts an
  approved buyer's blueprint into a Strategic Creative Brief — promise, problem,
  solution, audience segments, sales argument, USP, campaign ideas, and brand
  style guide. Writes the result as a Markdown file and then STOPS for approval
  before Stage 3 (content-engine). Do NOT use this skill to build the avatar
  itself (Stage 1, buyers-blueprint) or to generate social content (Stage 3,
  content-engine).
---

# Strategic Creative Brief — Stage 2 (MarketSauce Section II)

## What this skill does

Converts an approved Stage 1 buyer's blueprint into a **Strategic Creative
Brief**: the strategy and brand layer of the MarketSauce Method. Output is one
Markdown file in `briefs/`. After writing it, this skill stops for user approval
before Stage 3 (`content-engine`).

## Prerequisites — check first

1. A Stage 1 blueprint must exist in `briefs/` (a `*-blueprint.md` file). If the
   user did not name one, use the most recent. If none exists, stop and tell the
   user to run `buyers-blueprint` first.
2. The user must have approved the blueprint. If approval is not clear from the
   conversation, ask before proceeding.

## Before starting

Read the approved blueprint in full, and `references/method-notes.md` for the
method structure. This skill builds entirely on the blueprint — every part of
the brief should trace back to it.

## Process

### Step 1 — Load the blueprint
Read the approved `*-blueprint.md` file. Its segment analysis, psychosocial
deep-dive, causes, solutions, and offers are the raw material for the brief.

### Step 2 — Light research (optional)
The blueprint already carries the research weight. A few targeted searches are
fine if needed to sharpen competitor positioning or campaign ideas — but this
stage is mostly synthesis, not research.

### Step 3 — Build the brief
Produce each section below, drawing directly from the blueprint:

1. **The Promise** — the single most compelling transformation the product
   offers this buyer. Built from the blueprint's Dreams, Promises, Offer Reframe.
2. **The Problem** — the core problem, sharply stated. From Complaints, Causes,
   Primary Cause.
3. **The Solution** — how the product resolves it. From Offers.
4. **The Audience** — a tight description of the ideal buyer. From Segment
   Analysis.
5. **Customer Segments** — several (up to ~7) distinct sub-segments within the
   audience, each with what makes it distinct and how to angle to it.
6. **Sales Argument Essay** — a flowing, persuasive argument that moves from
   problem to promise to solution, in the buyer's emotional language. This is
   the strategic centerpiece.
7. **USP (Unique Selling Proposition)** — the one clear, defensible reason this
   product over any other.
8. **Accessory / Add-on Products** — complementary products or offers that fit
   naturally alongside the main purchase.
9. **Campaign Ideas** — 10 distinct campaign concepts, each with a one-line hook
   and the angle it plays.
10. **Brand Style Guide** — tone, personality, color/visual direction in words,
    do's and don'ts.
11. **Brand Voice & Identity** — how the brand speaks: voice traits, signature
    language, what it sounds like and never sounds like.

### Step 4 — Save and STOP
Save to `briefs/[slug]-creative-brief.md` (same `[slug]` as the blueprint).
Present a short summary in chat and stop. Tell the user the brief is ready for
review and that Stage 3 (`content-engine`) runs only once they approve.

## Output structure

```markdown
# Strategic Creative Brief: [Product/Service]

> Built from: [blueprint filename]
> Created: [date] | MarketSauce Stage 2 of 3 | Status: AWAITING APPROVAL

## The Promise
## The Problem
## The Solution
## The Audience

## Customer Segments
### Segment 1: [name]
### Segment 2: [name]
[... up to ~7]

## Sales Argument Essay
[Flowing persuasive argument — problem to promise to solution]

## Unique Selling Proposition (USP)

## Accessory & Add-On Products

## Campaign Ideas
[10 concepts, each with hook + angle]

## Brand Style Guide
[Tone, personality, visual direction, do's and don'ts]

## Brand Voice & Identity
[Voice traits, signature language, sounds-like / never-sounds-like]
```

## Quality checklist before saving
- Does every section trace back to the blueprint?
- Is the Promise a true transformation, not a feature?
- Is the sales argument written in the buyer's emotional language?
- Are the 10 campaign ideas genuinely distinct, not variations of one?
- Is the brand voice concrete enough to actually write from?

## Hard rule
After saving the brief, STOP. Do not begin Stage 3. The user must approve.
