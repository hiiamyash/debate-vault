---
title: "Bayesian Reasoning"
aliases: [Bayes' Theorem, Subjective Probability, Bayesian Epistemology]
type: concept
folder: 05-Epistemology
tags: [epistemology/inference, philosophy/epistemology]
level: advanced
syllabus: "Ch 9"
status: draft
author: socrates
created: 2026-11-28
---

# Bayesian Reasoning

> [!summary] In one sentence
> Bayesian reasoning is a branch of probability theory that updates beliefs based on new evidence, treating degrees of belief as subjective probabilities.

## What it is

Named after Thomas Bayes (1701–1761), Bayesian reasoning provides a mathematical framework for **updating probabilities** as new information becomes available. Its core tool is **Bayes' Theorem**:

$$
\boxed{P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}}
$$

Where:
- $P(A \mid B)$ = Probability of hypothesis $A$ given evidence $B$ (posterior probability).
- $P(B \mid A)$ = Probability of evidence $B$ given hypothesis $A$ (likelihood).
- $P(A)$ = Prior probability of hypothesis $A$ before seeing evidence $B$.
- $P(B)$ = Total probability of evidence $B$ (often calculated as $P(B \mid A)P(A) + P(B \mid \neg A)P(\neg A)$).

### Key principles

1. **Degrees of belief:** Bayesianism treats all beliefs as having a subjective probability between 0 and 1 (e.g., "I am 70% confident it will rain").
2. **Updating:** New evidence forces a revision of beliefs via Bayes' Theorem. The stronger the evidence, the larger the shift from prior to posterior.
3. **Prior sensitivity:** The choice of prior ($P(A)$) can significantly influence the posterior, especially with weak evidence.

## Why it matters in debate

Bayesian reasoning is the **gold standard for rational belief revision** in debates involving uncertainty, statistics, or conflicting evidence.

- **Running Bayesian arguments:** Use when motions involve **prediction, risk assessment, or evidence evaluation** (e.g., "Given the studies, the probability of this policy reducing crime is now 65%").
- **Attacking non-Bayesian reasoning:** Expose **base-rate neglect** (ignoring priors), **availability bias** (overweighting vivid evidence), or **failure to update** in the face of new data.
- **Defending uncertainty:** Argue that all knowledge claims have implicit probabilities, and Bayesianism makes this explicit and rational.

## Example

> [!example] Worked example
> **Motion:** *This House would legalize medical marijuana.*
>
> **Bayesian Proposition:**
> - Prior ($P(A)$): Before seeing evidence, assume a 10% chance that medical marijuana is effective for chronic pain (conservative prior).
> - Evidence ($B$): A new meta-analysis of 30 studies finds it effective in 70% of cases ($P(B \mid A) = 0.70$). The probability of such a result if ineffective ($P(B \mid \neg A)$) is 5% (false positive rate).
> - Posterior ($P(A \mid B)$):
>   $$
\frac{0.70 \times 0.10}{(0.70 \times 0.10) + (0.05 \times 0.90)} = \frac{0.07}{0.07 + 0.045} \approx 61\%
   $$
> - Conclusion: Legalization is justified, as the probability of efficacy jumps from 10% to 61%.
>
> **Empiricist Opposition:** A single meta-analysis cannot override decades of drug policy. Bayesianism overstates confidence when priors are arbitrary.

## Common mistakes

- **Asserting "the Bayesian result" without priors:** You must justify your prior probability, or the posterior is meaningless.
- **Ignoring P(B):** The denominator is crucial. Failing to calculate the total probability of the evidence (often via competing hypotheses) leads to the **base rate fallacy**.
- **Treating probabilities as objective:** Bayesianism acknowledges that priors are subjective (based on an agent's information). This doesn't make them arbitrary, but it requires justification.
- **Confusing Bayesian updating with frequentist statistics:** Frequentism uses long-run probabilities; Bayesianism uses degree-of-belief probabilities.

## Key distinctions

| Concept | Bayesian Reasoning | Nearby idea |
|---|---|---|
| **Probability interpretation** | Subjective (degree of belief) | Frequentist (long-run frequency) |
| **Updating mechanism** | Sequential (prior → posterior) | One-time hypothesis testing |
| **Treatment of parameters** | Random variables with distributions | Fixed values |

## Self-check

> [!question]- Test yourself
> 1. What is the difference between a prior and a posterior probability?
> 2. How does Bayesian reasoning handle the problem of induction (Hume's challenge)?
> 3. Why does the choice of prior matter, and how can it be justified?

## Further reading

- E.T. Jaynes, *Probability Theory: The Logic of Science* (1995).
- Daniel Kahneman, *Thinking, Fast and Slow* (2011), Ch. 10.
- Richard Jeffrey, *Subjective Probability: The Real Thing* (1983).

## Related

- [[00 Epistemology MOC|Epistemology MOC]]
- [[06 Rationalism|Rationalism vs Empiricism]]
- [[11 Scientific Method and Falsifiability|Popper's Falsifiability]]
- [[09 David Hume|Hume]]
- [[14 Bayesian Reasoning|Bayesian Reasoning]]
- [[00 Cognitive Biases MOC|Cognitive Biases MOC]]

<!--nav-->
---
**Reading order (14/22):** ← Previous: [[13 Evidence Hierarchy|Evidence Hierarchy]] · [[00 Epistemology MOC|Section index]] · Next: [[15 Paradigms and Research Programs|Paradigms and Research Programs]] →
<!--/nav-->
