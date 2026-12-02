---
title: "Base-Rate Neglect"
aliases: [Base Rate Neglect, Bayes Fallacy]
type: fallacy
folder: 03-Fallacies
tags: [fallacy, fallacy/reasoning, fallacy/statistics, bias/cognitive, debate/tactic]
level: intermediate
syllabus: "Ch 7"
status: draft
author: kahneman
created: 2026-11-28
---

# Base-Rate Neglect

> [!summary] Definition
> A cognitive fallacy where specific evidence is weighted heavily while the general prevalence (base rate) of that evidence or its underlying phenomenon is ignored, leading to incorrect probability judgments.

## Structure

Base-rate neglect follows this error pattern:

1. **Base rate information:** There exists prior probability information (P(H), P(E)).
2. **Specific evidence:** An observation or datum (E) is presented.
3. **Neglect:** The arguer ignores or underweights the base rate, focusing only on the specific evidence.
4. **Erroneous conclusion:** They compute P(H|E) incorrectly, treating the specific evidence as more determinative than it is.

**The Bayesian correction:**
P(H|E) = P(E|H) × P(H) / P(E)

When you neglect P(H) (the base rate), you ignore a crucial component of the calculation.

## Examples

> [!example] Medical testing
> A disease affects 1 in 1,000 people. A test for it is 99% accurate. You test positive. What's the probability you have the disease?

Most people say "99%" or "close to 100%." The correct answer is about 9%. Here's why:
- Out of 1,000 people, 1 has the disease.
- That 1 person has a 99% chance of testing positive → 0.99 positive results
- The 999 healthy people have a 1% false positive rate → 9.99 false positives
- Total positives: ~11
- Probability you're the 1 sick person among 11 positives: ~9%

People neglect the base rate (1 in 1,000) and overweighted the test accuracy (99%).

> [!example] In a debate round
> **Opposition argues:** "Of the politicians who voted for this bill, three were later investigated for corruption. Therefore, this policy creates corruption incentives."

The opposition neglects the base rate: "Of all 500 politicians who voted, only 0.6% face investigations overall. The three cases might just represent normal corruption rates, not a causal effect of this particular policy."

## Why it persuades anyway

Base-rate neglect works because:

1. **Tangible evidence bias:** Kahneman (2011) identified that we overweight concrete, specific instances (the "concreteness effect"). A specific story of corruption outweighs an abstract statistical base rate.

2. **Representativeness heuristic (Tversky & Kahneman, 1973):** We judge probability by how much a case resembles our prior concept, ignoring statistical base rates. If a witness "looks like" a bank robber, we think they're more likely to be one, regardless of actual robbery rates.

3. **Narrative coherence:** Specific instances provide coherent stories that System 1 can grasp. Base rates are abstract numbers that require System 2 processing, which we avoid when possible.

4. **Availability heuristic:** Vivid, emotionally charged specific cases are more mentally available than statistical abstractions.

## How to call it out

**In a rebuttal:** "You've fallen into base-rate neglect. You're focusing on [specific cases] but haven't acknowledged the broader context of [base rate information]. Without knowing the prior probability, your conclusion is incomplete."

**In cross-examination:** "What's the base rate for this kind of outcome in general? You've shown three cases where this happened, but how does that compare to the baseline rate?"

**Mathematical refutation:** When statistics support your position: "Assuming the base rate of [phenomenon] is [X], and this policy changes it to [Y], the effect size is [calculate actual difference], not [opponent's claim]."

## How to use it (and the risk)

**When opponents neglect base rates:**
- Calculate and present the base rate: "While 3 of 50 politicians here faced issues, that's 6%. The national average for this type of investigation is 12%. Your evidence actually suggests *lower* corruption, not higher."

**When presenting statistical arguments:**
- **Risk:** If you don't cite base rates, opponents can claim you're cherry-picking.
- **Best practice:** Always lead with base rates: "Historically, 80% of similar policies succeeded. Your three counterexamples are outliers, not evidence against the approach."

## Not to be confused with

- **Hasty generalization:** That draws conclusions from insufficient sample size. Base-rate neglect draws correct conclusions from sufficient data by misweighting components.
- **Conjunction fallacy:** That's when people judge probability of conjunctions as higher than their components (Linda problem). Both are System 1 errors but different mechanisms.
- **Anchoring bias:** That's over-relying on initial information. Base-rate neglect is specifically about ignoring prior probability in Bayesian calculations.

## Related

- [[05 Confirmation Bias|Confirmation Bias]]
- [[18 Availability Heuristic|Availability Heuristic]]
- [[53 Survivorship Bias|Survivorship Bias]]
- [[56 Misuse of Averages|Misuse of Averages]]
- [[34 Fallacy Fallacy|Fallacy Fallacy]]
- [[00 Fallacies MOC|Fallacies MOC]]
- [[14 Bayesian Reasoning|Bayesian Reasoning]]
- [[18 Evidence and Statistics|Statistics]]

## References

- Kahneman, D., & Tversky, A. (1973). "On the psychology of prediction." *Psychological Review*, 80(4), 237-251.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
- Bar-Hillel, M., & Bacharach, B. (1979). "The base-rate consideration in probabilistic reasoning." *Cognitive Psychology*, 11(3), 303-331.

## See also

- Probability and Statistics for Debaters
- [[08 Cialdini Principles - Social Proof and Authority|Cialdini Principles - Social Proof and Authority]]
- Judging and the Debate Process

<!--nav-->
---
**Reading order (55/65):** ← Previous: [[54 Texas Sharpshooter|Texas Sharpshooter]] · [[00 Fallacies MOC|Section index]] · Next: [[56 Misuse of Averages|Misuse of Averages]] →
<!--/nav-->
