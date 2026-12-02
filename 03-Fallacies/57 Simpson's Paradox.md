---
title: "Simpson's Paradox"
aliases: [Simpson Paradox, Reversal Paradox, Aggregated Data Paradox]
type: fallacy
folder: 03-Fallacies
tags: [fallacy, fallacy/reasoning, fallacy/statistics, bias/cognitive, debate/tactic]
level: intermediate
syllabus: "Ch 7"
status: draft
author: kahneman
created: 2026-11-28
---

# Simpson's Paradox

> [!summary] Definition
> A statistical paradox where a trend appears in several different groups of data but disappears or reverses when these groups are combined, leading to misleading conclusions when data is aggregated without considering confounding variables.

## Structure

Simpson's Paradox occurs through this mechanism:

1. **Within-group trends:** Each subgroup shows one relationship (e.g., Treatment A is better than Treatment B in every subgroup).
2. **Confounding variable:** A third variable influences both the subgroup membership and the outcome.
3. **Between-group reversal:** When data is aggregated without controlling for the confounder, the opposite relationship emerges.
4. **Mistaken causal inference:** The arguer draws conclusions from aggregated data while ignoring the subgroup structure.

**Formal example:**
- Kidney stone treatment:
  - **Overall:** Treatment B (75% success) beats Treatment A (70% success)
  - **Small stones:** Treatment A (93% success) beats Treatment B (87% success)
  - **Large stones:** Treatment A (73% success) beats Treatment B (69% success)
- **Why?** Treatment A was used more often for severe cases (larger stones) in the overall data, while Treatment B was used more for mild cases.

## Examples

> [!example] UC Berkeley gender bias controversy (1973)
> UC Berkeley was sued for gender bias against applicants. Overall data showed 44% acceptance for men vs 35% for women. This suggested bias.

However, when analyzed by department:
- Of the 85 departments analysed, only a handful (six) showed a statistically significant bias against women, while four showed bias against men; most showed none
- Women tended to apply to competitive departments with lower overall acceptance rates

The paradox: Aggregate data suggested bias; department-level data suggested no bias. The confounding variable was "department competitiveness."

> [!example] In a debate round
> **Opposition argues:** "Overall, countries with this education policy have higher graduation rates. Countries X, Y, Z all improved after implementing it."

The opposition's error: They haven't controlled for confounding variables like socioeconomic status, teacher quality, or pre-existing educational infrastructure. Within similar countries, the policy may show no benefit or even harm.

## Why it persuades anyway

Simpson's Paradox is persuasive because:

1. **Aggregation instinct:** We naturally combine data to see big picture patterns. Kahneman (2011) notes we prefer holistic views over fragmented analysis.

2. **Authority of totals:** Aggregate statistics carry more weight in public discourse. "95% effectiveness" sounds more impressive than "95% in group A, 85% in group B."

3. **Causal blindness:** We're poor at identifying confounding variables. Without explicit control for third factors, we assume simple causation.

4. **Debate convention:** We're trained to find and use statistics, but also to present them simply. Complex multivariate analysis is often skipped for clarity.

5. **Motivated reasoning:** If the aggregated data supports your preferred conclusion, you're unlikely to question whether subgroup analysis tells a different story.

## How to call it out

**In a rebuttal:** "You've fallen into Simpson's Paradox. The aggregate data shows [result], but when we control for [confounding variable], the relationship reverses. You can't draw causal conclusions without accounting for [variable]."

**In cross-examination:** "Can you break down the data by [relevant subgroup]? The overall trend might reverse at the subgroup level due to [confounding factor]."

**Defensive technique:** When you see a surprising aggregate trend, ask: "What's the underlying structure? Are there subgroups where this relationship doesn't hold?"

## How to use it (and the risk)

**When opponents present aggregate data:**
- Request subgroup breakdowns: "Before accepting that trend, let's see if it holds across relevant categories."
- Identify confounding variables: "Has the analysis controlled for [relevant factor]?"

**When analyzing data yourself:**
- **Risk:** Subgroup analysis can reveal spurious patterns and lead to multiple comparison errors.
- **Best practice:** Test your hypothesis within meaningful subgroups, then consider whether the combined data tells a coherent story.

## Not to be confused with

- **Cherry-picking:** That selects favorable data. Simpson's Paradox is about how data aggregation can invert relationships.
- **Confounding:** That's the underlying cause. Simpson's Paradox is the observable effect.
- **Ecological fallacy:** That infers individual behavior from group data. Both involve misleading inference from aggregated data, but ecological fallacy is about level of analysis (group vs individual) while Simpson's is about subgroup reversal.

## Related

- [[55 Base-Rate Neglect|Base-Rate Neglect]]
- [[50 Cherry-Picking|Cherry-Picking]]
- [[56 Misuse of Averages|Misuse of Averages]]
- [[48 Gambler's Fallacy|Gambler's Fallacy]]
- [[54 Texas Sharpshooter|Texas Sharpshooter]]
- [[34 Fallacy Fallacy|Fallacy Fallacy]]
- [[00 Fallacies MOC|Fallacies MOC]]
- [[18 Evidence and Statistics|Statistics]]
- [[42 False Cause|Causal Arguments]]

## References

- Simpson, E. H. (1951). "The interpretation of interaction in contingency tables." *Journal of the Royal Statistical Society*, 13(2), 238-241.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
- Pearl, J. (2000). *Causality: Models, Reasoning, and Inference*. Cambridge University Press.

## See also

- [[18 Evidence and Statistics|Statistics]]
- [[16 Source Types and Credibility|Source Types and Credibility]]
- [[26 Debate Application - Language as Strategic Tool|Debate Application - Language as Strategic Tool]]
- [[42 False Cause|Causal Arguments]]

<!--nav-->
---
**Reading order (57/65):** ← Previous: [[56 Misuse of Averages|Misuse of Averages]] · [[00 Fallacies MOC|Section index]] · Next: [[58 Ecological Fallacy|Ecological Fallacy]] →
<!--/nav-->
