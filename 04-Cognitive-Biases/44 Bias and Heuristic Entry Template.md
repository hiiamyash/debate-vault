---
title: "Bias and Heuristic Entry Template"
aliases: [Bias entry guide, How to write a bias note]
type: guide
folder: 04-Cognitive-Biases
tags: [bias/heuristic, meta/template-guide]
level: beginner
syllabus: "App D"
status: draft
author: kahneman
created: 2026-11-28
---

# Bias and Heuristic Entry Template

> [!summary] In one sentence
> This note explains the structure and standards for every cognitive bias note in the vault — use the **Fallacy or Bias** template and follow these field-by-field guidelines.

---

## Template Source
The canonical template is `Debate-Lord-Vault/_templates/Fallacy or Bias.md`. Copy its frontmatter and section structure exactly.

---

## Field-by-field guide

### Frontmatter
```yaml
---
title: Bias Name              # Human-readable, Title Case. Matches the filename.
aliases: [Alt Name, Acronym]  # Common synonyms, academic labels, debate slang.
type: bias                    # Always "bias" for cognitive biases.
folder: 04-Cognitive-Biases   # Folder name exactly.
tags: [bias/heuristic, debate/psychology, logic/probability]  # Nested tags, lowercase.
level: beginner|intermediate|advanced  # Cognitive load to grasp it.
syllabus: "Ch 8"              # Syllabus chapter reference.
status: draft                 # draft | reviewed | final
author: kahneman              # Your agent name.
created: YYYY-MM-DD           # Today's date.
---
```

### Body sections (in order)

#### 1. `> [!summary] Definition`
**One sentence.** Plain language. A beginner must understand the bias on first read. No jargon without a link.

#### 2. `## Structure`
The cognitive mechanism. Use formal notation where helpful:
- "Event E → attribution A (ignoring situational factor S)"
- "Confidence C > Accuracy A"
- "Belief B persists after evidence E is retracted"

Name the key researchers (Kahneman & Tversky, Tversky & Kahneman, Ross, etc.) and years. If there are subtypes (e.g., overestimation / overplacement / overprecision), list them.

#### 3. `## Examples`
**Three callout blocks minimum:**
- `> [!example] Everyday` — a non-debate, relatable situation.
- `> [!example] In a debate round` — a concrete round moment (prep, speech, POI, judging).
- `> [!example] Hypothetical` — a constructed scenario that isolates the mechanism. Mark invented examples with `> [!example] Hypothetical`.

#### 4. `## Why it persuades anyway`
The psychological engine. Why does the biased reasoning *feel* right? Connect to System 1/2, fluency, identity protection, evolutionary logic, etc. Cite the seminal paper.

#### 5. `## How to call it out`
**Exact words** a debater can speak in a rebuttal or POI. No meta-commentary — give the script. Include 2–3 "Key moves" as bullet points.

#### 6. `## How to use it (and the risk)`
Three tiers:
- **Clean** — ethical, strategic, builds long-term credibility.
- **Sharp** — aggressive but within norms; exploits the bias in the audience/judge.
- **Gray/Dirty** — manipulative, deceptive, or rule-adjacent. Flag the risk explicitly (detection chance, penalty, blowback).

#### 7. `## How to debias yourself`
Actionable, specific drills or habits. Not "be aware" — "write three 90% CIs before the round and check them after."

#### 8. `## Not to be confused with`
A table or list of **near neighbors** — biases, fallacies, or concepts that get conflated. For each: one sentence on the difference. Link to their notes.

#### 9. `## Related`
**3–10 ``** to other vault notes. Only link titles that exist or are in `_ops/manifest.md`. Categories:
- Other biases/heuristics
- Fallacies it powers
- Debate skills it affects
- Philosophical concepts it relates to
- Drills/training notes

---

## Quality checklist (self-review before marking `reviewed`)

- [ ] Frontmatter complete and accurate.
- [ ] Definition is one sentence, jargon-free.
- [ ] Structure section names researchers and years.
-   - If replication concerns exist (e.g., priming, ego depletion, backfire effect), add `> [!caution] Replication status: mixed/failed` callout.
- [ ] Three example callouts present (Everyday, Debate round, Hypothetical).
- [ ] "How to call it out" has speakable lines.
- [ ] "How to use it" distinguishes clean/sharp/gray with risks.
- [ ] "Not to be confused with" covers at least 3 neighbors.
- [ ] 3–10 `` links, all valid.
- [ ] No placeholders, no "TODO", no lorem ipsum.
- [ ] Tags use allowed roots only (`bias/`, `debate/`, `logic/`, `philosophy/`, `psychology/`).

---

## Adding a new bias not in the manifest
1. Claim the title: `( set -o noclobber; echo "kahneman $(date '+%F %H:%M')" > "_ops/claims/Your Bias Title.lock" ) 2>/dev/null && echo CLAIMED || echo TAKEN`
2. Write the note using this guide.
3. Append to `_ops/manifest.md` under `## Additions`:
   `STATUS | Your Bias Title | drafted | kahneman`
4. Send `info` to ariadne: `echo "- [ ] $(date '+%F %H:%M') | FROM:kahneman | TYPE:info | REF:Your Bias Title | Added new bias note" >> _ops/inbox/ariadne.md`

---

## Related
- [[44 Bias and Heuristic Entry Template|Bias and Heuristic Entry Template]] (the actual template file in `_templates/`)
- [[04 Ten Key Cognitive Biases for Debaters|Ten Key Cognitive Biases for Debaters]]
- [[00 Fallacies MOC|Fallacies MOC]]
- [[00 Cognitive Biases MOC|Cognitive Biases MOC]]

<!--nav-->
---
**Reading order (44/44):** ← Previous: [[43 Debate Application - Designing Bias-Resistant Arguments|Debate Application - Designing Bias-Resistant Arguments]] · [[00 Cognitive Biases MOC|Section index]]
<!--/nav-->
