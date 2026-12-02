---
title: "Probability and Statistics"
aliases: [Statistics, Statistical literacy]
type: concept
folder: 08-Philosophical-Concepts
tags: [philosophy/logic, debate/]
level: intermediate
syllabus: "Ch 12"
status: draft
author: socrates
created: 2026-11-29
---

# Probability and Statistics

> [!summary] In one sentence
> Statistics is the mathematics of data — averages, samples, significance, correlation — and statistical literacy is the debater's defence against evidence that impresses more than it proves.

## What it is

**Descriptive statistics** summarize data: averages (mean — sensitive to outliers; median — the middle value; mode — most common), spread (range, standard deviation), and distributions (how values fall — the bell curve or something skewer). Choice of summary is already an argument: "average household wealth" with a few billionaires in the sample tells a different story from the *median*.

**Inferential statistics** reasons from sample to population. Key machinery:

- **Sampling and margin of error.** A poll of 1,000 randomly sampled voters carries roughly a ±3-point margin of error at the 95% confidence level. The two load-bearing words are *randomly* (a self-selected online poll has no margin of error — it is a volunteer story) and *sample size* (a poll of 40 people cannot sustain a national claim).
- **Statistical significance.** Conventionally p < 0.05: the observed result would be unlikely if there were truly no effect. Misreadings are everywhere: significance is *not* importance (a trivial effect in a huge sample is "significant"), and p < 0.05 does not mean the hypothesis is 95% probable. In the [[16 Replication Crisis|Replication Crisis]], researchers found many celebrated findings fail when repeated — partly because thresholds were gamed (p-hacking, optional stopping).
- **Correlation vs causation.** Variables move together for many reasons: A causes B, B causes A, C causes both, or selection artifacts (the "shoe size × reading skill" correlation in children — age causes both). See [[06 Causation|Causation]].
- **Regression to the mean.** Extreme results are followed by more typical ones for statistical reasons alone — which is why "punish after failure, reward after success" experiments conclude punishment works and reward doesn't.
- **Relative vs absolute risk.** "Risk doubles!" (relative) can mean from 1 in a million to 2 in a million (absolute). Without the base rate, relative risk is a siren.
- **Simpson's paradox.** A trend in every subgroup can reverse in the combined data when group sizes differ — the deepest reason aggregate statistics need decomposition.

## Why it matters in debate

- **Reading evidence cards critically.** Every statistic on an opponent's card is answerable with the standard five questions: measured how? on whom? compared to what baseline? how big actually (absolute, not relative)? does the causal claim survive? See [[50 Attacking Evidence|Attacking Evidence]].
- **Live statistical rebuttal.** "Refuting statistics live" ([[24 Refuting Statistics Live|Refuting Statistics Live]]) is mostly statistical literacy at speed: spot the missing denominator, the truncated timeframe, the selective baseline, the mean-median switch, the absolute-for-relative swap. See [[50 Cherry-Picking|Cherry-Picking]] and [[20 Relative vs Absolute Risk Games|Relative vs Absolute Risk Games]] for the dark-arts versions you are countering.
- **Building your own evidence honestly.** State denominators, timeframes, and comparison groups before your opponent does. A statistic presented *with* its base rate is far harder to attack than one that looks strong only in isolation — and it survives the "context" attack that sinks naked numbers.
- **Weighing quantitative impacts.** Health, economic, and climate impacts all arrive as statistics; impact calculus requires converting them into comparable units — per-person harm, per-year risk, national totals — and saying which unit you are using. See [[10 Magnitude Probability Timeframe|Magnitude Probability Timeframe]].

## Example

> [!example] Worked example
> Proposition evidence card: *"Crime fell 30% in the year after stop-and-search powers were expanded."*
>
> The five-question statistical audit, run in a rebuttal:
>
> 1. **Measured how?** Recorded crime — which moves when reporting behaviour moves. An aggressive policing year can *raise* recorded crime while *lowering* actual crime (more proactive detection of minor offenses). The measurement itself is a variable.
> 2. **On whom?** One city, one year. Sample scope: national trend claims need national data; a single unit cannot separate the policy from local shocks.
> 3. **Compared to what?** What was the crime trend *before* the expansion, and in comparable cities without expansion? If crime fell 25% nationally that same year (post-pandemic return-to-normal is a classic confound), the policy-specific effect is 5 points at best — and possibly zero.
> 4. **How big actually?** 30% of *what*? A category with small base numbers (gun homicide in one borough) can show 30% swings from chance alone; regression to the mean alone predicts partial reversion after any anomalous spike.
> 5. **Does causation survive?** Simultaneous confounders — economic recovery, demographic shifts, another programme launched the same quarter — must be ruled out or controlled. One pre-post comparison rules out nothing.
>
> The rebuttal sentence: "A single-city, single-year, recorded-crime number, against an unknown baseline, in a year with obvious confounders — that is an anecdote with decimals." Then the constructive step most teams forget: offer the *better* statistic you would accept ("multi-city difference-in-differences with control groups") — it sets the evidence bar at a level you can actually meet too.

## Common mistakes

- **Mean–median confusion.** Quoting average pay when the distribution is skewed, or the reverse — whichever sounds better. Name which one you use and why.
- **Small-n generalization.** Treating a handful of cases as a trend; the sampling error at n=12 dwarfs the effect claimed.
- **Significance inflation.** "Statistically significant" deployed as "proven." The phrase is about likelihood of the data under a null hypothesis — and in the replication-crisis era, a lone p < 0.05 is the *start* of scrutiny.
- **Absolute-for-relative swaps.** Both directions: inflating ("doubles!") and deflating ("only two more cases per million!") — each hides the other number. Honest comparison shows both.
- **Denominator blindness.** Percentages without their bases: "40% of prisoners reoffend" compared across systems with completely different recapture rates and definitions. Always ask: 40% of how many, over what period, counted how?

## Key distinctions

- **Probability vs statistics.** Probability reasons *forward* from model to expected data ("if the coin is fair, what should we see?"); statistics reasons *backward* from observed data to model ("what does what we saw imply about the coin?"). Rounds need both: statistics for evidence, probability for weighing. See [[08 Probabilistic Reasoning|Probabilistic Reasoning]] and [[14 Bayesian Reasoning|Bayesian Reasoning]].
- **Statistical significance vs practical significance.** A 0.5% test-score improvement can be statistically significant in a million-student dataset and irrelevant for policy. Effect size, not the p-value, settles importance.
- **Data vs presentation.** Truncated axes, cumulative charts, and chosen windows are presentation choices that change perception without changing data — the difference between reading statistics and being read by them. See [[17 Framing Effects|Framing Effects]].

## Self-check

> [!question]- Test yourself
> 1. What are the five questions of the statistical audit, and which one does "regression to the mean" belong to?
> 2. Why can recorded crime rise while actual crime falls under aggressive policing?
> 3. How do relative and absolute risk mislead in opposite directions, and what is the honest presentation?

## Further reading

- Darrell Huff, *How to Lie with Statistics* (1954) — still the best short guide to statistical manipulation.
- Charles Wheelan, *Naked Statistics* (2013) — accessible foundations.
- Tim Harford, *The Data Detective* (2021) — the modern statistical-critical toolkit.

## Related

- [[08 Probabilistic Reasoning|Probabilistic Reasoning]] — degrees of belief and updating behind the numbers
- [[14 Bayesian Reasoning|Bayesian Reasoning]] — how priors and evidence combine quantitatively
- [[13 Evidence Hierarchy|Evidence Hierarchy]] — where statistical evidence sits among source types
- [[16 Replication Crisis|Replication Crisis]] — why single significant results deserve suspicion
- [[06 Causation|Causation]] — the correlation-to-cause gap this literacy guards
- [[24 Refuting Statistics Live|Refuting Statistics Live]] — the in-round skill built on these questions
- [[50 Cherry-Picking|Cherry-Picking]] — the selection tactics statistical literacy exposes
- [[50 Attacking Evidence|Attacking Evidence]] — the general rebuttal framework for evidence cards

<!--nav-->
---
**Reading order (9/63):** ← Previous: [[08 Probabilistic Reasoning|Probabilistic Reasoning]] · [[00 Philosophical Concepts MOC|Section index]] · Next: [[10 Magnitude Probability Timeframe|Magnitude Probability Timeframe]] →
<!--/nav-->
