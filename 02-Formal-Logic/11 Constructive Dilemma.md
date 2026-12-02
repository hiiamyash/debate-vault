---
title: "Constructive Dilemma"
aliases: [Complex Constructive Dilemma, Dilemma (Valid Form)]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/rules-of-inference]
level: beginner
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Constructive Dilemma

> [!summary] In one sentence
> Constructive Dilemma is the valid rule of inference that combines two conditionals with a disjunctive antecedent to yield a disjunctive consequent: if $P$ implies $Q$ and $R$ implies $S$, and either $P$ or $R$ is true, then either $Q$ or $S$ must be true.

## What it is

**Constructive Dilemma (CD)** is a compound inference rule that chains two Modus Ponens inferences in parallel. It is the "constructive" counterpart to the Destructive Dilemma (which uses Modus Tollens).

### Formal Structure

$$\begin{aligned}
\text{Premise 1:} & \quad (P \to Q) \land (R \to S) \\
\text{Premise 2:} & \quad P \lor R \\
\hline
\text{Conclusion:} & \quad Q \lor S
\end{aligned}$$

### Derivation from Primitive Rules

1. $(P \to Q) \land (R \to S)$ — Premise 1
2. $P \lor R$ — Premise 2
3. **Case 1:** Assume $P$. From (1), $P \to Q$. By Modus Ponens, $Q$. Thus $Q \lor S$ (Addition).
4. **Case 2:** Assume $R$. From (1), $R \to S$. By Modus Ponens, $S$. Thus $Q \lor S$ (Addition).
5. By **Proof by Cases** on (2), (3), (4): $Q \lor S$. ✓

### Variants

| Name | Form | Notes |
| :--- | :--- | :--- |
| **Simple Constructive Dilemma** | $(P \to Q) \land (R \to Q), P \lor R \vdash Q$ | Both conditionals share the *same* consequent. Stronger conclusion. |
| **Complex Constructive Dilemma** | $(P \to Q) \land (R \to S), P \lor R \vdash Q \lor S$ | Standard form above. |
| **Destructive Dilemma** | $(P \to Q) \land (R \to S), \neg Q \lor \neg S \vdash \neg P \lor \neg R$ | Uses Modus Tollens; denies consequents. |

---

## Why it matters in debate

Constructive Dilemma is the **formal structure of "two paths to victory"** arguments and **forced-choice framing**. It appears whenever a debater presents multiple independent routes to the same (or compatible) conclusions.

### 1. Multiple Independent Advantages (Policy)

> "Our plan solves the climate crisis ($P \to Q$) *and* it boosts the economy ($R \to S$). The plan passes ($P$) or the counterplan passes ($R$). Either way, we get $Q \lor S$ — at least one major advantage."

### 2. Framework Debates (LD/Value)

> "If you accept the utilitarian framework ($P$), the affirmative wins on lives saved ($Q$). If you accept the deontological framework ($R$), the affirmative wins on rights protection ($S$). The judge must adopt *some* framework ($P \lor R$). Therefore, the affirmative wins ($Q \lor S$)."

This is the **Simple Constructive Dilemma** when $Q = S$ (same ballot outcome under different frameworks).

### 3. Pre-empting Counterplans

> "The Negative's Counterplan 1 triggers a spending DA ($P \to Q$). Counterplan 2 triggers a federalism DA ($R \to S$). The Negative must defend one ($P \lor R$). So the Negative faces a DA ($Q \lor S$)."

### 4. "Double Bind" Rhetoric

The classic double bind ("Damned if you do, damned if you don't") is often a **Constructive Dilemma** in disguise:
- If Opponent does $P$, then $Q$ (bad for them).
- If Opponent does $\neg P$ (or $R$), then $S$ (bad for them).
- Opponent must do $P$ or $\neg P$ (Law of Excluded Middle).
- Therefore, $Q \lor S$ (bad outcome guaranteed).

---

## Example

> [!example] Worked example: The "Permutation Double Bind"
> **Context:** Affirmative runs a Plan. Negative runs a Counterplan (CP).
> 
> **Affirmative Constructive Dilemma:**
> 1. **If the CP competes ($P$):** Then the Permutation fails → Affirmative gets full weight of Plan advantages ($Q$).
> 2. **If the CP does not compete ($R$):** Then the Permutation solves the CP's net benefit → Affirmative gets CP benefits *plus* Plan advantages ($S$).
> 3. **The CP either competes or it doesn't ($P \lor R$)** — Law of Excluded Middle.
> 4. **Conclusion:** Affirmative wins net benefits either way ($Q \lor S$).
> 
> **Formalization:**
> - $P$: CP competes with Plan
> - $Q$: Perm fails → Plan stands alone → Aff wins on Plan advs
> - $R$: CP does not compete
> - $S$: Perm works → Aff gets both Plan + CP advs
> - $(P \to Q) \land (R \to S), P \lor R \vdash Q \lor S$

---

## Common mistakes

- **Non-Exhaustive Disjunction:** The $P \lor R$ premise must be genuinely exhaustive (or at least cover all *relevant* options). "Either the economy grows 5% or it shrinks" ignores 2% growth. This is a **False Dilemma** masquerading as Constructive Dilemma.
- **Conditionals That Don't Hold:** Both $P \to Q$ and $R \to S$ must be *warranted*. Asserting "If they run a K, we win on framework" without explaining *why* is not a valid conditional premise.
- **Consequents That Don't Actually Help:** $Q \lor S$ must be a meaningful win condition. If $Q$ = "we win on fairness" and $S$ = "we lose on substance," the disjunction doesn't guarantee a ballot.
- **Confusing with Destructive Dilemma:** "If you vote Aff, you violate fairness. If you vote Neg, you violate education. You must vote one way. Therefore, fairness or education is violated." This is valid but *strategically useless* — it proves a disjunction of harms, not a win.

---

## Key distinctions

| Dilemma Type | Form | Strategic Use |
| :--- | :--- | :--- |
| **Constructive Dilemma** | $(P \to Q) \land (R \to S), P \lor R \vdash Q \lor S$ | Two paths to offense |
| **Simple Constructive** | $(P \to Q) \land (R \to Q), P \lor R \vdash Q$ | Framework convergence |
| **Destructive Dilemma** | $(P \to Q) \land (R \to S), \neg Q \lor \neg S \vdash \neg P \lor \neg R$ | Two paths to defense / turning opponent's offense |
| **False Dilemma (Fallacy)** | Presents $P \lor R$ as exhaustive when it's not | Rhetorical trap; see [[03 False Dilemma|False Dilemma]] |

---

## Self-check

> [!question]- Test yourself
> 1. Formalize: "If we invest in renewables, emissions drop. If we invest in nuclear, emissions drop. We will invest in one of them. Therefore, emissions drop." Which variant is this?
> 2. A debater says: "If the judge votes on fairness, Neg wins. If the judge votes on education, Aff wins. The judge votes on fairness or education. Therefore, someone wins." Is this a valid Constructive Dilemma? Is it strategically useful?
> 3. Construct a Destructive Dilemma that turns a Negative disadvantage against them.

---

## Further reading

- Irving M. Copi et al., *Introduction to Logic*, Chapter 8 (Dilemmas).
- Aristotle, *Prior Analytics*, Book I, Chapter 25 (on dilemmas in dialectic).
- Douglas N. Walton, *Argumentation Schemes for Presumptive Reasoning*, Scheme 15 (Dilemma).

---

## Related

- [[05 Modus Ponens|Modus Ponens]]
- [[06 Modus Tollens|Modus Tollens]]
- [[18 Proof by Cases|Proof by Cases]]
- [[08 Disjunctive Syllogism|Disjunctive Syllogism]]
- [[07 Hypothetical Syllogism|Hypothetical Syllogism]]
- [[03 False Dilemma|False Dilemma]]
- [[22 Dilemmas and False Dilemmas|Dilemmas and False Dilemmas]]
- [[62 Clash and Weighing|Clash and Weighing]]
- [[34 Standards and Value Frameworks|Framework Debate]]

<!--nav-->
---
**Reading order (11/28):** ← Previous: [[10 Addition and Disjunctive Addition|Addition and Disjunctive Addition]] · [[00 Formal Logic MOC|Section index]] · Next: [[12 Biconditional Introduction and Elimination|Biconditional Introduction and Elimination]] →
<!--/nav-->
