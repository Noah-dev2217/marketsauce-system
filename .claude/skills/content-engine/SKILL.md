---
name: content-engine
description: >-
  Stage 3 of the MarketSauce avatar system. Use this skill only AFTER a Stage 2
  creative brief exists and the user has approved it. Triggers include "generate
  the content", "run stage 3", "create the micro-content", "run the brainstorm",
  or approval of a creative brief produced by the creative-brief skill. This skill
  produces social micro-content (quotes, captions, video scripts, listicle
  headlines, quick tips) and runs the Who/What/Where/When/How/Why brainstorming
  framework, all on-brand with the creative brief. Writes the result as a Markdown
  file. Do NOT use this skill to build the avatar (Stage 1, buyers-blueprint) or
  the strategy/brand brief (Stage 2, creative-brief).
---

# Content Engine — Stage 3 (MarketSauce Sections III & IV)

## What this skill does

Turns an approved Stage 2 creative brief into ready-to-use **social
micro-content** and a **brainstorming idea bank**. Output is one Markdown file in
`briefs/`. This is the final stage of the MarketSauce pipeline.

## Prerequisites — check first

1. A Stage 2 creative brief must exist in `briefs/` (a `*-creative-brief.md`
   file). If the user did not name one, use the most recent. If none exists, stop
   and tell the user to run `creative-brief` first.
2. The user must have approved the creative brief. If approval is not clear from
   the conversation, ask before proceeding.

## Before starting

Read the approved creative brief in full — especially its Brand Style Guide and
Brand Voice & Identity sections. Every piece of content this skill produces must
sound like that brand. Also read the `*-blueprint.md` for the buyer psychology if
useful. Read `references/method-notes.md` for method structure.

## Process

### Step 1 — Load the brief
Read the approved `*-creative-brief.md`. The Promise, Audience, Campaign Ideas,
Brand Style Guide and Brand Voice are the inputs. Stay strictly on-brand.

### Step 2 — Optional trend research
A few searches for trending topics, formats, or angles in the niche are fine —
the book's content section encourages researching what is currently resonating.
Keep it light.

### Step 3 — Generate the content (Section III)
Produce, all on-brand and aimed at the audience:

- **10 thought-provoking quotes** tied to the niche, segment, and audience.
- **10 image captions** — each followed by a short image-prompt describing the
  visual, consistent with the brand style guide.
- **5 short video scripts** — engaging, promoting the brand, informed by trends.
- **10 listicle headlines** the audience would want to click.
- **10 quick tips** related to the product/service.

Make each piece repurposable across platforms. Output the exact count for each
group, clearly labeled.

### Step 4 — Run the WH brainstorm (Section IV)
Using the Who / What / Where / When / How / Why framework, expand the product
into a content idea bank: for each WH angle, generate a set of topic ideas and
content directions that build topical authority in the niche. The user can use
these as a sounding board for future content.

### Step 5 — Save
Save to `briefs/[slug]-content.md` (same `[slug]` as the earlier stages).
Present a short summary in chat. This completes the MarketSauce pipeline — tell
the user all three files (blueprint, creative brief, content) are now in
`briefs/`.

## Output structure

```markdown
# Content Engine Output: [Product/Service]

> Built from: [creative-brief filename]
> Created: [date] | MarketSauce Stage 3 of 3 | Pipeline complete

## Social Micro-Content

### 10 Thought-Provoking Quotes

### 10 Image Captions (with image prompts)

### 5 Short Video Scripts

### 10 Listicle Headlines

### 10 Quick Tips

## WH Brainstorming Idea Bank
### Who
### What
### Where
### When
### How
### Why
```

## Quality checklist before saving
- Does every piece sound like the brand voice from the creative brief?
- Is each content group the exact count requested, clearly labeled?
- Are the pieces genuinely usable, not generic filler?
- Do the WH ideas open real, distinct content directions?

## Note
This is the final stage. There is no approval gate after it — the pipeline ends
here with all three files saved in `briefs/`.
