---
title: "Evidence Cards and Tagging"
aliases: [Evidence Management, Card Cutting, Research Notes]
type: skill
folder: 10-Core-Debate-Skills
tags: [debate/skill, debate/research, level/beginner]
level: beginner
syllabus: "Ch 17"
status: draft
author: cicero
created: 2026-11-28
---

# Evidence Cards and Tagging

> [!summary] In one sentence
> Turn raw research into debate-ready "cards"—standardized, tagged, quotable evidence units you can retrieve in seconds during prep or a round.

## What it is

An **evidence card** (or "card") is a single, self-contained piece of evidence formatted for instant use in a speech. It contains: a **citation**, a **verbatim quote** (or close paraphrase with page/paragraph reference), a **one-sentence summary tag**, and **metadata tags** for filtering. The practice comes from Policy Debate but applies to every format—BP, WSDC, LD, PF, APDA.

### Anatomy of a perfect card

```
TAG: [One-sentence claim the evidence proves — the "headline" for your speech]
CITATION: Author, "Title," Publication, Date, Page/Paragraph/URL
QUOTE: "Exact words from the source, with [...] for ellipses, [brackets] for clarifications."
NOTES: [Optional: context, caveats, "even if" framing, opposing view acknowledged]
META: topic=climate; arg=carbon-tax-effectiveness; tier=1; year=2023; method=meta-analysis
```

**Example card:**

> **TAG:** Carbon taxes reduce emissions 5–15% in first 5 years without harming GDP
> **CITATION:** Metcalf & Stock, "The Macroeconomic Impact of Carbon Taxes," *American Economic Journal: Macroeconomics*, 2023, pp. 265–266
> **QUOTE:** "We find that carbon taxes reduce emissions by 5 to 15 percent in the first five years... GDP effects are statistically indistinguishable from zero across all specifications."
> **NOTES:** Study covers 31 OECD countries, 1990–2018. Controls for oil prices, business cycles. Strongest for transport sector.
> **META:** topic=climate; arg=carbon-tax-effectiveness; tier=1; year=2023; method=diff-in-diff; region=OECD

### Tagging taxonomy (metadata fields)

| Field | Values (examples) | Purpose |
|-------|-------------------|---------|
| `topic` | climate, tax, healthcare, AI, trade, migration, nuclear | Broad bucket for case files |
| `arg` | carbon-tax-effectiveness, ubi-work-incentive, ai-alignment-risk | Specific argument this card supports |
| `side` | prop, opp, both | Which side can use it |
| `tier` | 1, 2, 3, 4 | Credibility tier (see [[16 Source Types and Credibility|Source Types and Credibility]]) |
| `year` | 2024, 2023, 2022 | Recency filter |
| `method` | meta-analysis, RCT, diff-in-diff, case-study, theory, survey | Methodology for warrant assessment |
| `region` | global, US, EU, China, Africa, OECD, LAC | Geographic scope |
| `type` | stat, quote, expert, case-study, analogy, definition | Evidence form |
| `quality` | A, B, C | Your personal A=use in any round, B=backup, C=only if desperate |

> [!tip] Tagging discipline
> Tag **at capture time**, not later. A 10-second tag save saves 5 minutes of hunting during prep.

### Card-cutting workflow

1. **Find the source** (via [[15 Search Skills and Databases|Search Skills and Databases]])
2. **Locate the exact passage** — PDF search (Ctrl+F), "Find in page," or table/figure caption
3. **Copy verbatim** — Preserve original wording. No "clean up" that changes meaning.
4. **Write the TAG** — One sentence, active voice, debate-ready. "X causes Y" not "Study examines X and Y."
5. **Add citation** — Full Chicago/APA style + paragraph/page/URL for verification.
6. **Add metadata tags** — Minimum: `topic`, `arg`, `tier`, `year`, `side`.
7. **Save to your system** — Obsidian/Zotero/Notion/Anki/Google Drive folder.

### Digital tools for card management

| Tool | Best for | Tagging support |
|------|----------|-----------------|
| **Obsidian** (with Dataview, Citations plugins) | Full PKM + debate vault integration | YAML frontmatter + inline tags + Dataview queries |
| **Zotero** + **Better BibTeX** | Reference management, cite-while-you-write | Tags, collections, notes, custom fields |
| **Notion** / **Airtable** | Team shared card files, visual filters | Multi-select tags, views, linked databases |
| **Anki** (with cloze cards) | Memorizing key stats/quotes for impromptu | Tags, deck per topic |
| **Google Sheets** / **Excel** | Simple, portable, collaborative | Filter/sort, conditional formatting |
| **Verbose / Card Cutter** (Policy-specific apps) | High-volume Policy cutting | Template-driven, auto-cite |

> [!example] Obsidian YAML frontmatter for a card
> ```yaml
> ---
> title: "Metcalf & Stock 2023 — Carbon tax emissions reduction"
> tags: [evidence, climate, carbon-tax, tier1, meta-arg:effectiveness]
> topic: climate
> arg: carbon-tax-effectiveness
> side: prop
> tier: 1
> year: 2023
> method: diff-in-diff
> region: OECD
> type: stat
> quality: A
> citation: "Metcalf, Gilbert E. and James H. Stock. 'The Macroeconomic Impact of Carbon Taxes.' American Economic Journal: Macroeconomics 15, no. 2 (2023): 265–266."
> quote: "We find that carbon taxes reduce emissions by 5 to 15 percent in the first five years... GDP effects are statistically indistinguishable from zero across all specifications."
> notes: "31 OECD countries, 1990–2018. Controls for oil prices, business cycles."
> ---
> ```

### Organizing cards into case files

- **By motion/topic** — Folder per motion or topic area (see [[24 Case Files for Common Topics|Case Files for Common Topics]])
- **By argument** — Subfolder per argument within a case file
- **By "master evidence doc"** — One long note per topic with all cards, searchable
- **Speech-ready bundles** — For a specific round, copy 3–5 cards per argument into a speech doc

### Card ethics (non-negotiable)

1. **No fabrication** — Never invent quotes, page numbers, or findings.
2. **No quote-mining** — The quote must represent the source's conclusion. If the author says "X *might* cause Y under conditions Z," don't tag "X causes Y."
3. **Ellipses honestly** — `[...]` only for omitted words, never to join disconnected sentences.
4. **Brackets for clarity only** — `[the policy]` replacing "it" is fine; `[which proves my point]` is not.
5. **Date the card** — When you cut it. Re-check before major tournaments.

## Why it matters in debate

- **Speed** — In 15-min prep, you copy-paste cards into speeches; no re-reading PDFs.
- **Consistency** — Same card, same wording, every round. No drift.
- **Team sharing** — Partner opens your case file, sees exact tags, uses same evidence.
- **Cross-ex precision** — "My card is Metcalf & Stock 2023, paragraph 4, 'GDP effects are indistinguishable from zero.'" Opponent can verify instantly.
- **Judge confidence** — Clean citations signal rigor.

## Example

> [!example] Worked example: Building a card file for "THW implement a Universal Basic Income"
> **Step 1 — Arguments identified:** (1) UBI reduces poverty, (2) UBI doesn't reduce work, (3) UBI improves health, (4) UBI is affordable.
> **Step 2 — Cards cut per argument (target 3 each):**
> - Arg 1: Banerjee et al. 2024 *QJE* (RCT Kenya) — poverty -42%; Marx et al. 2023 *Nature* — Finland pilot well-being ↑; OECD 2022 — microsimulation poverty impact.
> - Arg 2: Jones & Marinescu 2022 — Alaska Permanent Fund Dividend, no overall employment effect (*AEJ: Economic Policy*); Marinescu 2018 — review of negative-income-tax experiments.
> - Arg 3: McKay et al. 2023 *Lancet* — mental health RCT; Forget 2011 — Manitoba Mincome hospitalization ↓; WHO 2022 policy brief.
> - Arg 4: IMF fiscal analysis — costing scenarios; OECD — replacement of existing benefits. (Verify each figure before citing.)
> **Step 3 — All tagged:** `topic=ubi; arg=poverty/work/health/cost; tier=1/2; year=2022-2024; quality=A`
> **Step 4 — Speech assembly:** Copy 2 cards per argument into PM speech doc. Done.

## Common mistakes

- **Cutting the abstract only** — Abstracts oversimplify. Go to Results/Discussion for the actual numbers.
- **Vague tags** — "UBI good" vs. "UBI reduces extreme poverty 42% in RCT." The second wins rounds.
- **Missing page/paragraph refs** — "p. 14" or "¶ 7" or "Table 3." Without it, you can't defend in CX.
- **One giant "UBI" folder** — Unsearchable at 200 cards. Subfolder by argument.
- **Not updating** — A 2021 card on "AI unemployment risk" is obsolete in 2026. Tag `year` and audit annually.
- **Hoarding C-tier cards** — If you wouldn't read it in a final, delete it or mark `quality=C` and filter out.

## Key distinctions

| Confused pair | Difference |
|---------------|------------|
| **Card vs. Note** | Card = verbatim quote + citation + tag (speech-ready). Note = your synthesis, paraphrase, ideas (prep-only). Keep separate. |
| **Tag vs. Summary** | Tag = one-sentence claim for speech use. Summary = 2–3 sentences for your understanding. Write both; use tag in round. |
| **Policy cards vs. Parliamentary cards** | Policy: longer (full paragraphs), more cards per arg. Parliamentary: shorter (1–2 sentences), fewer cards, more reliance on logic. Format the same; volume differs. |
| **Evidence card vs. Analytic** | Card = external source. Analytic = your logical argument without citation. Label clearly: `type=analytic` vs `type=stat`. |

## Self-check

> [!question]- Test yourself
> 1. You find a perfect quote but it's on page 47 of a 60-page PDF. How do you cite it for fast CX verification?
> 2. A source says "Policy X *may* increase employment *in some sectors*." Write an honest tag and a dishonest tag.
> 3. Your partner asks for "all Tier 1 cards on carbon tax revenue." What query do you run in your system?
> 4. You have 50 cards on a topic. 10 are from 2018. What do you do with them?

## Further reading

- *Policy Debate Evidence Guide* (NDT/ADA) — Card-cutting standards
- Ryan Galloway, "The Art of the Card" (Debate coaching blog)
- Zotero/Obsidian/Notion templates for debate evidence (community shared)

## Related

- [[16 Source Types and Credibility|Source Types and Credibility]]
- [[15 Search Skills and Databases|Search Skills and Databases]]
- [[14 Research Workflow|Research Workflow]]
- [[22 Building a Personal Knowledge Base|Building a Personal Knowledge Base]]
- [[24 Case Files for Common Topics|Case Files for Common Topics]]
- [[18 Evidence and Statistics|Evidence and Statistics]]
- [[50 Attacking Evidence|Attacking Evidence]]
- [[20 Evidence Ethics|Evidence Ethics]]

<!--nav-->
---
**Reading order (19/68):** ← Previous: [[18 Evidence and Statistics|Evidence and Statistics]] · [[00 Core Debate Skills MOC|Section index]] · Next: [[20 Evidence Ethics|Evidence Ethics]] →
<!--/nav-->
