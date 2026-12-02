---
title: "P-Hacking"
aliases: [Data Dredging, Significance Hunting]
type: fallacy
folder: 03-Fallacies
tags: [debate/fallacy, fallacy/statistics, logic/data]
level: intermediate
syllabus: "Ch 7"
status: draft
author: kahneman
created: 2026-11-28
---

# P-Hacking

> [!summary] Definition
> The methodological error of manipulating statistical analysis (by trying multiple tests, subgroups, or data transformations) until a significant result (p < 0.05) emerges, then presenting this as evidence of a real effect while ignoring the multiple comparisons made during the search.

## Structure

**Logical form:**
1. Data D is collected for research question Q.
2. The analyst tests relationship R₁ between variables in D.
3. R₁ is not significant (p ≥ 0.05).
4. The analyst tests R₂, R₃, ..., Rₙ (different models, subgroups, transformations) on D.
5. One test Rₖ among the trials shows p < 0.05.
6. Rₖ is presented as evidence for Q, without disclosure of the multiple testing conducted.

**Cognitive mechanism:** P-hacking exploits the **base-rate fallacy** and **cherry-picking bias**. When many statistical tests are attempted, the probability that at least one yields p < 0.05 by chance alone approaches 100% (the "multiple comparisons problem"). The human mind underestimates this probability and interprets any significant result as meaningful evidence, failing to account for the "fishing" that produced it.

## Examples

> [!example] Everyday
> A health study collects data on 100 dietary factors and exercise habits. After running thousands of statistical tests, the researchers find that people who eat blueberries on Tuesdays have 23% lower heart disease rates (p = 0.04). This is presented as evidence that blueberry consumption on Tuesdays prevents heart disease, without mentioning that 999 other combinations were tested.

> [!example] In a debate round
> **Government Evidence:** "Our policy reduces hospital visits by 15% (p = 0.03)." 
> *Hidden context: Researchers tested 50 different subgroup analyses, policy variations, and control specifications. The 15% figure is from the one analysis that crossed the arbitrary p < 0.05 threshold; most other analyses showed no significant effect or even opposite results.*

## Why it persuades anyway

P-hacking is persuasive because it **mimics the authority of scientific methodology** while concealing the methodological flaws. The p-value represents an objective threshold that the audience trusts. When a debater cites "p = 0.03," the audience registers statistical significance without realizing this number emerged from a search through multiple possibilities rather than from a pre-registered hypothesis test.

## How to call it out

> "That statistical result is from a P-hacked analysis. You ran [many tests, subgroups, models] without correction, finding one significant result by chance. Without a Bonferroni correction or pre-registered hypothesis, the p-value is meaningless as evidence."

In cross-ex: **"How many statistical models did you test on this data before finding this result? What was your correction for multiple comparisons?"**

## How to use it (and the risk)

**Deliberate deployment:** Analysts may engage in P-hacking intentionally (often unconsciously) when they have data and a desired conclusion. The pressure to find publishable results or "wins" for an argument drives the search. The technique is hard to detect without access to the full analysis pipeline.

**Risk profile:**
- **Detection:** Moderate among technically sophisticated judges; low with lay judges. In academic or scientific contexts, peer review catches p-hacking. In debate, it often goes unnoticed unless the opponent specifically challenges the statistical methodology.
- **Penalty:** If caught, it severely undermines credibility and the evidence's weight. In formats where statistical literacy matters, it can be a fatal flaw.
- **Blowback:** The opponent can point out the multiple comparisons problem and ask for correction factors, often rendering the evidence statistically meaningless.

**Counter:** Demand transparency about the number of tests run. "What was the Bonferroni-corrected threshold given the number of comparisons?" In policy debate where statistics are weaponized, be especially vigilant about uncritically accepting p-values without context.

## Not to be confused with

| Similar error | Why it's different |
|---|---|
| **Hasty Generalization** | That fallacy draws broad conclusions from small samples; P-hacking is about multiple testing with adequate samples. Both produce unreliable conclusions, but mechanisms differ. |
| **Cherry-Picking** | That fallacy selects data points favoring a hypothesis; P-hacking selects analytical procedures. Both involve selective use, but one is about data selection, the other about statistical procedures. |
| **Misuse of Averages** | That fallacy selects inappropriate summary statistics; P-hacking selects statistical significance post-hoc. Different stages of analysis. |

## Related

- [[49 Hasty Generalization|Hasty Generalization]]
- [[50 Cherry-Picking|Cherry-Picking]]
- [[56 Misuse of Averages|Misuse of Averages]]
- [[18 Evidence and Statistics|Statistics MOC]]
- [[00 Fallacies MOC|Fallacies MOC]]
- [[00 Core Debate Skills MOC|Core Debate Skills MOC: Evidence Analysis]]

<!--nav-->
---
**Reading order (60/65):** ← Previous: [[59 Misleading Axes|Misleading Axes]] · [[00 Fallacies MOC|Section index]] · Next: [[61 Gish Gallop|Gish Gallop]] →
<!--/nav-->
