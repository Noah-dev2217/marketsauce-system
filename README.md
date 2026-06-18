# MarketSauce System

A three-stage Claude Code automation that turns a product into a complete
marketing foundation, using the MarketSauce Method (from the book "Buyer's
Brief"). This is a **standalone project** — separate from the `avatar-system`
project — so the two methods can be compared before deciding whether to merge.

```
Product (+ segment, niche, context)
   │
   ▼  Stage 1 — buyers-blueprint   (hybrid web research)
Buyer's Blueprint  ──►  [ you review & approve ]
   │
   ▼  Stage 2 — creative-brief
Strategic Creative Brief  ──►  [ you review & approve ]
   │
   ▼  Stage 3 — content-engine
Social micro-content + brainstorming idea bank
```

## What it does

**Stage 1 — `buyers-blueprint`.** The avatar. Takes a product and its segment,
niche and context, runs hybrid web research, and works the MarketSauce Section I
chain — segment analysis, psychosocial deep-dive (goals, complaints, dreams,
objections, fears, promises), causes, solutions, offers. Writes a Buyer's
Blueprint to `briefs/`, then stops for approval.

**Stage 2 — `creative-brief`.** Converts the approved blueprint into a Strategic
Creative Brief — promise, problem, solution, audience segments, a sales-argument
essay, USP, campaign ideas, and a brand style guide and voice. Writes to
`briefs/`, then stops for approval.

**Stage 3 — `content-engine`.** Turns the approved brief into ready-to-use
social micro-content (quotes, captions, video scripts, headlines, tips) and a
Who/What/Where/When/How/Why brainstorming idea bank. Writes to `briefs/`.

There is an **approval gate** after Stage 1 and after Stage 2 — each stage builds
on the last, so you review before the work carries forward.

## Folder layout

```
marketsauce-system/
├── .claude/skills/
│   ├── buyers-blueprint/SKILL.md   Stage 1 — avatar / blueprint
│   ├── creative-brief/SKILL.md     Stage 2 — strategy + brand
│   └── content-engine/SKILL.md     Stage 3 — content + brainstorm
├── briefs/                          all output lands here
├── references/
│   └── method-notes.md              the method structure
└── README.md
```

## Setup

1. Download this `marketsauce-system/` folder.
2. Open a terminal in the folder and run `claude` to start Claude Code. It picks
   up the skills automatically.

## How to use

**Stage 1.** Give Claude Code the four MarketSauce variables:

```
Create a buyer's blueprint.
Product/Service: [what you sell]
Segment: [broad market]
Niche: [specific subgroup]
Context: [who you are, who you serve, how, your value proposition, goals]
```

Claude Code researches, writes the blueprint to `briefs/`, and stops.

**Stage 2 — after you approve the blueprint:**

```
I approve that blueprint. Run the creative brief.
```

**Stage 3 — after you approve the creative brief:**

```
I approve that brief. Run the content engine.
```

All three files end up in `briefs/`.

## Notes

- Stage 1 depends on web search being available in your Claude Code environment.
- Keep the three prompts as separate messages — the approval gates are the point.
- The skills implement the *methodology* of the MarketSauce Method in original
  wording. The source book is not reproduced.
- This project is intentionally separate from `avatar-system`. Run both on the
  same product to compare the two avatar methods.
