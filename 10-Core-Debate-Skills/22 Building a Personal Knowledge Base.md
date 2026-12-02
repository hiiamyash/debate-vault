---
title: "Building a Personal Knowledge Base"
aliases: [PKM, Research Notes System, Debate Vault]
type: skill
folder: 10-Core-Debate-Skills
tags: [debate/skill, debate/research, level/intermediate]
level: intermediate
syllabus: "Ch 17"
status: draft
author: cicero
created: 2026-11-28
---

# Building a Personal Knowledge Base

> [!summary] In one sentence
> A personal knowledge base (PKM) is a systematic, searchable collection of your research notes, citations, and ideas—organized so you can find any piece of evidence or insight in seconds, not hours.

## What it is

A **personal knowledge base** (PKM) is a tool-agnostic system for capturing, organizing, and retrieving knowledge you create or consume. In debate, it prevents "I remember reading something about X but can't find it now" panic during prep. The best PKMs combine: **atomic notes**, **consistent tagging**, **bidirectional linking**, and **spaced repetition** for retention.

### Core principles (from Zettelkondenzen to modern PKM)

1. **Atomicity** — One idea per note. Can link to multiple notes. Easy to combine later.
2. **Permanence** — Note titles never change. Links don't break. Use unique slugs (UUID or descriptive titles).
3. **Breadcrumbs** — Every note links to related notes via `backlinks` and `tags`.
4. **Index cards, not file cabinets** — Instead of "Economy > Healthcare > Insurance," have notes like "Insurance Precedent A" that link to "Single Payer Model" and "Cost Control Examples."
5. **Regular review** — Spaced repetition (Anki) and weekly/monthly audits keep the vault fresh.

### Recommended stacks

| Stack | Tools | Why it works for debate |
|-------|-------|------------------------|
| **Obsidian + Zotero** | Local Markdown with links, plugins for citations | Bidirectional links, graph view, local data (no vendor lock-in) |
| **Notion + Zotero** | Shared databases, kanban views | Great for team sharing; Notion AI for synthesis |
| **Roam Research / Logseq** | Networked thought, daily notes | Built for linking; excellent for argument maps |
| **RemNote** | Cards + notes combined | Built-in spaced repetition; great for memorizing stats |
| **Airtable + PDF annotator** | Database views, filterable | Visual filtering for case building |

### The debate-specific PKM structure

```
vault/
├── 00-Raw/               # PDFs, screenshots, raw clips
│   ├── economy/
│   ├── climate/
│   └── AI/
├── 01-Cards/             # Evidence cards, ready-to-paste
│   ├── ubi/
│   │   ├── poverty-reduction.md
│   │   └── work-incentive.md
├── 02-Arguments/         # Syntheses of 3-5 cards into cases
│   ├── ubi-proposition.md
│   └── ubi-opposition.md
├── 03-Topics/            # Master knowledge per topic
│   ├── universal-basic-income.md
│   └── carbon-tax.md
├── 04-Debates/           # Past round analysis
│   ├── 2026-03-15_UBI_BP.md
├── 05-Templates/         # Card templates, case templates
└── 06-Index/             # MOC files, dashboard
```

### Tag taxonomy for debate

Create a consistent tag structure so `Ctrl+Shift+F` finds anything:

| Tag prefix | Examples | Use |
|------------|----------|-----|
| `topic::` | `topic::climate`, `topic::UBI`, `topic::AI-governance` | Filter by motion area |
| `arg::` | `arg::effectiveness`, `arg::feasibility`, `arg::morality` | Find all evidence for a claim |
| `format::` | `format::BP`, `format::LD`, `format::Policy` | Format-specific cards |
| `side::` | `side::prop`, `side::opp`, `side::both` | Which side argues it |
| `tier::` | `tier::1`, `tier::2`, `tier::3` | Credibility filter |
| `year::` | `year::2024`, `year::2023` | Recency filter |
| `quality::` | `quality::A`, `quality::B` | Your personal rating |

> [!tip] Query example (Obsidian Dataview)
> ```dataview
> TABLE tier, citation, TAG as "Claim"
> FROM #arg::effectiveness AND #topic::climate
> WHERE tier < 3 AND year > 2021
> SORT year DESC
> ```
> Returns all climate effectiveness cards, tiered 1-2, post-2021.

### Spaced repetition for evidence retention

- **Zotero → Anki pipeline** — Every new card goes into Anki as a cloze deletion: `{{c1::Carbon taxes reduce emissions 5-15% in first 5 years}} -- Metcalf & Stock 2023`.
- **Daily review** — 10 minutes of new cards, 10 of lapses.
- **Retention rules** — High-tier evidence (journal, gov data) stays in Anki for 6 months. Think tank reports, news clips: 2 months.

### Weekly audit workflow (30 minutes)

1. **New items?** — Process any PDFs, clips, or articles collected this week. Cut 3–5 new cards.
2. **Update old cards** — Check if any cited sources have been retracted, updated, or contradicted by newer research.
3. **Prune C-grade items** — Delete or archive cards you'd never use.
4. **Link gaps** — If argument A doesn't link to counterevidence B, add the link.
5. **Preview next topic** — Search for upcoming debate themes (election cycles, trending motions) and pre-seed the vault.

### Team sharing (when applicable)

- **Obsidian Git sync** — Partner can pull your vault; changes tracked.
- **Notion shared database** — Both can filter/tag/comment.
- **Shared card sheets** — Google Sheet with columns: `TOPIC | ARG | TAG | CITATION | QUOTE | SIDE | TIER | YEAR | QUALITY`. Filter by `ARG` for prep.

## Why it matters in debate

- **No more "I swear I read that somewhere"** — Your vault is searchable in seconds.
- **Better cases** — Connecting 3 notes reveals a pattern you'd never see in isolation.
- **Faster prep** — Pre-vetted cards mean copy-paste speeches instead of hunting PDFs.
- **Cross-format flexibility** — UBI evidence cuts for LD, PF, BP, Policy.
- **Long-term development** — Your vault improves over tournaments; each round adds to the knowledge base.

## Example

> [!example] Worked example: The UBI knowledge base
> **Raw input:** A *Nature* paper on Alaska PFDs, an IMF working paper on UBI cost, a *Lancet* study on UBI mental health benefits.
> **Processing:**
> - Cut 3 cards per source, tag `topic::UBI`, `arg::{employment, poverty, cost, health}`, `tier::1`, `year::{2023,2024}`.
> - Create "UBI Poverty Reduction" argument note: links to all poverty cards, summarizes the consensus.
> - Create cross-links: `UBI` → `Social Safety Nets` → `Welfare Trap`; `UBI` → `Basic Income Experiments` → `Finland, Kenya, Canada`.
> **Result:** Before a tournament, search `topic::UBI arg::poverty` → instantly see 8 cards, the synthesis note, and a past round critique to prepare for.
> **One week later:** Team debates UBI motion; you cite the same IMF cost card your partner used—no attribution issues.

## Common mistakes

- **Over-engineering tags** — 50 tags are worse than 10 consistent ones. Start small; grow.
- **Not linking notes** — A list of cards with no connections = no depth. Always ask: "What other note is this related to?"
- **Hoarding unprocessed raw files** — PDFs accumulate but never become cards. Batch process weekly.
- **Ignoring review** — A vault without spaced repetition becomes "dead knowledge," forgotten before tournament.
- **Using proprietary formats** — Evernote, OneNote, etc. Lock you in. Markdown (Obsidian, Logseq) is future-proof.

## Key distinctions

| Confused pair | Difference |
|---------------|------------|
| **PKM vs. simple folder system** | Folder: "Utopia > UBI > 2024.pdf" — nothing connects it to "climate benefits" or "opposition counter-evidence." PKM: notes link bidirectionally; relationships are explicit. |
| **Card vs. Argument note** | Card = piece of evidence. Argument note = synthesis explaining how cards fit together. Use both. |
| **PKM vs. Zettelkinesis** | Zettelkundensatz is a specific method (slip boxes + sequential IDs). PKM is broader; you can mix Zettelkunde, PARA, and other systems. |
| **Personal vs. Team vault** | Personal: maximum flexibility. Team: enforced consistency and tagging. Start individual, merge during prep season. |

## Self-check

> [!question]- Test yourself
> 1. You add a new card on AI regulation. What minimum tags must it have?
> 2. How do you ensure a card you cut in January is still accurate in March?
> 3. Your PKM has 500 "climate" cards. How do you find the 3 relevant to "emissions trading schemes"?
> 4. When should you archive vs delete a card?

## Further reading

- Andy Matuschak & Michael Nielsen, *Self-Notes: Structured Knowledge for Self-Improvement* — PKM for debaters
- Derek Sivers, "Effective Notes" — Zettelkundensatz principles
- Nat Eliason, "The Personal Knowledge Management Project" — Comprehensive guide
- WSDC Coaching Manual, "Evidence Preparation Systems"

## Related

- [[19 Evidence Cards and Tagging|Evidence Cards and Tagging]]
- [[14 Research Workflow|Research Workflow]]
- [[15 Search Skills and Databases|Search Skills and Databases]]
- [[24 Case Files for Common Topics|Case Files for Common Topics]]
- [[33 Building Burdens and Win Conditions|Building Burdens and Win Conditions]] (10-Core-Debate-Skills)
- [[11 Spaced Repetition for Frameworks|Spaced Repetition for Frameworks]] (19-Training-and-Drills)
- [[64 Flowing and Note-Taking|Flowing and Note-Taking]]

<!--nav-->
---
**Reading order (22/68):** ← Previous: [[21 Mechanistic Evidence|Mechanistic Evidence]] · [[00 Core Debate Skills MOC|Section index]] · Next: [[23 Current Affairs Habit|Current Affairs Habit]] →
<!--/nav-->
