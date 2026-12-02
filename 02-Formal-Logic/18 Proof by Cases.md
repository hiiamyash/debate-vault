---
title: "Proof by Cases"
aliases: [Disjunction Elimination, Case Analysis, Proof by Exhaustion]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/rules-of-inference, logic/proof-methods]
level: beginner
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Proof by Cases

> [!summary] In one sentence
> Proof by Cases (Disjunction Elimination) is the valid inference rule that if a disjunction ($P \lor Q$) is true, and each disjunct individually implies the same conclusion $R$, then $R$ must be true regardless of which disjunct holds.

## What it is

**Proof by Cases** is the formal method for reasoning from a disjunction ("$P$ or $Q$") by showing that *each possible case* leads to the same result. It is the logical counterpart of "covering all bases."

### Formal Structure

$$\begin{aligned}
\text{Premise 1:} & \quad P \lor Q \\
\text{Premise 2:} & \quad P \to R \\
\text{Premise 3:} & \quad Q \to R \\
\hline
\text{Conclusion:} & \quad R
\end{aligned}$$

### Generalization to $n$ Cases

For a disjunction $P_1 \lor P_2 \lor \dots \lor P_n$, if each $P_i \to R$, then $R$ follows. This is **Disjunction Elimination** ($\lor$E) in natural deduction systems.

### Why It Is Valid

A disjunction $P \lor Q$ is true exactly when *at least one* disjunct is true. If $P$ is true, then $P \to R$ gives $R$ (by Modus Ponens). If $Q$ is true, then $Q \to R$ gives $R$. Since the disjunction guarantees one of them is true, $R$ is guaranteed in all scenarios.

---

## Why it matters in debate

Proof by Cases is the **strategic backbone of "even if" arguments** and **pre-emptive refutation**. It allows a debater to concede a disjunction ("Either the economy grows or it shrinks") and then prove their conclusion follows in *both* scenarios.

### 1. "Even If" Layering

> "Even if you don't buy our economic model ($P$), our human rights argument ($Q$) independently justifies the ballot. $P \lor Q$. If $P$, we win on util. If $Q$, we win on deontology. Either way, we win."

This is Proof by Cases: $(P \lor Q) \land (P \to \text{Win}) \land (Q \to \text{Win}) \vdash \text{Win}$.

### 2. Defending Against Disjunctive Attacks

When the Opposition presents a disjunctive critique ("Your plan either causes inflation *or* unemployment"), Proof by Cases lets you answer: "If inflation, here's why it's manageable. If unemployment, here's the counter-cyclical mechanism. Either way, the economy stabilizes."

### 3. Pre-empting Counterplans

In policy formats, the Negative often runs multiple counterplans (CP1, CP2, CP3). The Affirmative can use Proof by Cases: "CP1 fails because $X$. CP2 fails because $Y$. CP3 fails because $Z$. Since these are the only competitive counterplans ($CP1 \lor CP2 \lor CP3$), the Negative has no offense."

### 4. Exhaustive Categorization

Categorizing all possible worlds into exhaustive, mutually exclusive cases:
- **Case 1:** The regime is democratic. → Our engagement strategy works.
- **Case 2:** The regime is authoritarian. → Our pressure strategy works.
- **Case 3:** The regime is collapsing. → Our humanitarian strategy works.
Since these cases are exhaustive (assuming the trichotomy holds), the strategy is robust.

---

## Example

> [!example] Worked example: The "Permutation" Debate
> **Motion:** *This House Would Implement a Universal Basic Income (UBI).*
> 
> **Opposition Disjunctive Attack:** "UBI either causes massive inflation (Case A) or requires unsustainable taxation (Case B). In either case, the policy fails."
> 
> **Government Response (Proof by Cases):**
> 1. **Disjunction Acknowledged:** We grant $A \lor B$ for the sake of argument (though we contest both).
> 2. **Case A — Inflation:** If UBI causes demand-pull inflation ($A$), central banks have standard tools (interest rates, open market operations) to manage it without collapsing the program. $A \to \text{Manageable}$.
> 3. **Case B — Taxation:** If UBI requires high taxation ($B$), a progressive consumption tax or land value tax can fund it without disincentivizing labor. $B \to \text{Sustainable}$.
> 4. **Conclusion:** In both cases, the policy remains viable. $A \lor B, A \to \text{OK}, B \to \text{OK} \vdash \text{OK}$.
> 
> **Strategic Note:** This forces the Opposition to prove *both* disjuncts lead to disaster, not just one. It raises their burden from "one bad outcome" to "all bad outcomes."

---

## Common mistakes

- **Non-Exhaustive Disjunction:** Asserting $P \lor Q$ when a third option $R$ exists (e.g., "Either we ban it or we do nothing" — ignores regulation, taxation, nudges). This is the **False Dilemma** fallacy applied to Proof by Cases.
- **Cases That Don't Actually Cover the Conclusion:** Proving $P \to R_1$ and $Q \to R_2$ where $R_1 \neq R_2$. The conclusion must be *identical* in all cases.
- **Mutually Non-Exclusive Cases Without Adjustment:** If $P$ and $Q$ can both be true, Proof by Cases still works (the logic holds). But debaters sometimes double-count impacts when both cases obtain. Use **Inclusion-Exclusion** reasoning for impacts, not Proof by Cases.
- **Probabilistic Confusion:** Treating a 60/40 split as "Case A wins 60%, Case B wins 40%" and claiming Proof by Cases applies. Proof by Cases is **deductive** — it requires *certainty* that one disjunct is true and *certainty* of the implication in each case. For probabilistic reasoning, use **Expected Utility** or **Decision Theory** (see [[28 Paradoxes - Russell and Newcomb|Paradoxes: Russell and Newcomb]]).

---

## Key distinctions

| Concept | Form | Use Case |
| :--- | :--- | :--- |
| **Proof by Cases** | $P \lor Q, P \to R, Q \to R \vdash R$ | Deduction from exhaustive disjunction |
| **Constructive Dilemma** | $(P \to Q) \land (R \to S), P \lor R \vdash Q \lor S$ | Two conditionals, different consequents |
| **Destructive Dilemma** | $(P \to Q) \land (R \to S), \neg Q \lor \neg S \vdash \neg P \lor \neg R$ | Denying consequents |
| **Disjunctive Syllogism** | $P \lor Q, \neg P \vdash Q$ | Eliminating one disjunct |
| **Worrying (Fallacy)** | $P \lor Q, P \to R \vdash R$ | Missing the $Q \to R$ premise |

---

## Self-check

> [!question]- Test yourself
> 1. Formalize: "Either the defendant was at the scene or he wasn't. If he was, his fingerprints are there. If he wasn't, he has an alibi. Therefore, either his fingerprints are there or he has an alibi." Is this Proof by Cases or Constructive Dilemma?
> 2. A debater says: "Either the policy passes or it fails. If it passes, we win. If it fails, we lose. Therefore, we have a 50% chance of winning." Identify the error.
> 3. Construct a Proof by Cases argument for a motion of your choice with at least 3 exhaustive cases.

---

## Further reading

- Irving M. Copi et al., *Introduction to Logic*, Chapter 8 (Rules of Inference: Disjunction Elimination).
- Daniel J. Velleman, *How to Prove It: A Structured Approach*, Chapter 3 (Proof by Cases).
- Patrick J. Hurley, *A Concise Introduction to Logic*, Section 7.2 (Rules of Inference II).

---

## Related

- [[08 Disjunctive Syllogism|Disjunctive Syllogism]]
- [[11 Constructive Dilemma|Constructive Dilemma]]
- [[05 Modus Ponens|Modus Ponens]]
- [[03 False Dilemma|False Dilemma]]
- [[04 Translating Natural Language to Logical Form|Translating Natural Language to Logical Form]]
- [[25 Spotting Invalid Structure in Speeches|Spotting Invalid Structure in Speeches]]
- [[62 Clash and Weighing|Clash and Weighing]]

<!--nav-->
---
**Reading order (18/28):** ← Previous: [[17 Existential Instantiation and Generalization|Existential Instantiation and Generalization]] · [[00 Formal Logic MOC|Section index]] · Next: [[19 Conditional Proof|Conditional Proof]] →
<!--/nav-->
