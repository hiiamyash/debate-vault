---
title: Syllogism
aliases: [Categorical Syllogism, Aristotelian Logic, Deductive Argument Form]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/syllogism]
level: beginner
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Syllogism

> [!summary] In one sentence
> A syllogism is a three-part deductive argument consisting of a major premise, a minor premise, and a conclusion, where the conclusion follows necessarily from the two premises if the form is valid.

## What it is

A **syllogism** is the canonical structure of deductive reasoning, formalized by [[03 Aristotle|Aristotle]] in the *Prior Analytics*. It connects three **terms** across two premises to yield a conclusion.

### Structure of a Categorical Syllogism

Every standard-form categorical syllogism contains exactly:
- **Three Terms** (each used exactly twice):
  1. **Major Term ($P$):** The predicate of the conclusion.
  2. **Minor Term ($S$):** The subject of the conclusion.
  3. **Middle Term ($M$):** The term appearing in both premises but not in the conclusion; it "mediates" the relationship between $S$ and $P$.
- **Three Propositions:**
  1. **Major Premise:** Contains the Major Term ($P$) and Middle Term ($M$).
  2. **Minor Premise:** Contains the Minor Term ($S$) and Middle Term ($M$).
  3. **Conclusion:** Contains the Minor Term ($S$) and Major Term ($P$).

### Standard Form Example (AAA-1 / Barbara)

$$\begin{aligned}
\text{Major Premise:} & \quad \text{All } M \text{ are } P \quad \text{(All humans are mortal)} \\
\text{Minor Premise:} & \quad \text{All } S \text{ are } M \quad \text{(All Greeks are humans)} \\
\hline
\text{Conclusion:} & \quad \text{All } S \text{ are } P \quad \text{(All Greeks are mortal)}
\end{aligned}$$

### The Four Categorical Propositions (A, E, I, O)

| Label | Form | Quantity | Quality | Traditional Name |
| :--- | :--- | :--- | :--- | :--- |
| **A** | All $S$ are $P$ | Universal | Affirmative | Universal Affirmative |
| **E** | No $S$ are $P$ | Universal | Negative | Universal Negative |
| **I** | Some $S$ are $P$ | Particular | Affirmative | Particular Affirmative |
| **O** | Some $S$ are not $P$ | Particular | Negative | Particular Negative |

---

## Why it matters in debate

Syllogistic reasoning underpins **case construction** and **impact calculus**. A well-structured policy case is essentially a chain of syllogisms where the conclusion of one becomes the minor premise of the next.

### Strategic Uses

1.  **Exposing Hidden Premises (Enthymemes):** Debaters rarely state all premises explicitly. An **enthymeme** is a truncated syllogism (e.g., "We must ban X because it causes harm" — missing: "All things that cause harm should be banned"). Reconstructing the missing premise forces the opponent to defend controversial general principles.
2.  **Testing Distribution (The "All/Some" Trap):** The validity of a syllogism often hinges on whether terms are **distributed** (referring to the entire extension of the class). Debaters exploit "Some" vs. "All" equivocation. If the middle term is not distributed in at least one premise, the argument commits the **Fallacy of the Undistributed Middle**.
3.  **Venn Diagram Validation:** Debaters can instantly test validity by diagramming the premises. If the conclusion's Venn region is not shaded/marked by the premises alone, the syllogism is invalid.

---

## Example

> [!example] Worked example: The "Slippery Slope" as an Enthymematic Sorites
> 
> A debater argues: "If we allow voluntary euthanasia, next we'll allow non-voluntary, then involuntary, then eugenics. Therefore, we must ban voluntary euthanasia."
> 
> **Reconstruction as Syllogistic Chain (Sorites):**
> 1. $P \to Q$ (Voluntary $\to$ Non-voluntary)
> 2. $Q \to R$ (Non-voluntary $\to$ Involuntary)
> 3. $R \to S$ (Involuntary $\to$ Eugenics)
> 4. $\neg S$ (Eugenics is impermissible)
> $\therefore \neg P$ (Ban voluntary)
> 
> **Attack Vector:** Challenge the minor premises (1, 2, 3) as empirical slippery slope claims lacking evidence (see [[05 Slippery Slope|Slippery Slope]]), or challenge the Major Premise 4 (distinguishing regulated voluntary choice from state-mandated eugenics).

---

## Common mistakes

- **Four Terms (Quaternio Terminorum):** Using a word ambiguously so it functions as two different terms. "Only *man* is rational. No *woman* is a *man*. Therefore, no *woman* is rational." ("Man" = human vs. male).
- **Undistributed Middle:** The middle term fails to cover the whole class in at least one premise. "All dogs are mammals. All cats are mammals. Therefore, all dogs are cats." ($M$ = mammals, not distributed in either premise).
- **Illicit Major/Minor:** A term is distributed in the conclusion but not in its premise. "All $S$ are $M$. No $M$ are $P$. Therefore, no $P$ are $S$." (Valid conversion) vs "All $S$ are $M$. Some $M$ are not $P$. Therefore, some $P$ are not $S$." (Illicit Major).

---

## Key distinctions

| Concept | Definition |
| :--- | :--- |
| **Categorical Syllogism** | Three categorical propositions (A/E/I/O), three terms. |
| **Hypothetical Syllogism** | Chain of conditionals: $P \to Q, Q \to R \vdash P \to R$. (See [[05 Modus Ponens|Modus Ponens]]) |
| **Disjunctive Syllogism** | $P \lor Q, \neg P \vdash Q$. (See [[08 Disjunctive Syllogism|Disjunctive Syllogism]]) |
| **Enthymeme** | A syllogism with one premise (usually the major) suppressed. |

---

## Self-check

> [!question]- Test yourself
> 1. Identify the Major, Minor, and Middle terms in: "No reptiles are mammals. All snakes are reptiles. Therefore, no snakes are mammals."
> 2. What is the mood and figure of the syllogism above?

---

## Further reading

- Aristotle, *Prior Analytics*, Book I.
- Irving M. Copi et al., *Introduction to Logic*, Chapters 5 & 6.
- Peter Smith, *An Introduction to Formal Logic*, Chapter 21.

---

## Related

- [[03 Aristotle|Aristotle]]
- [[05 Modus Ponens|Modus Ponens]]
- [[06 Modus Tollens|Modus Tollens]]
- [[08 Disjunctive Syllogism|Disjunctive Syllogism]]
- [[02 Validity vs Soundness|Validity vs Soundness]]

<!--nav-->
---
**Reading order (13/28):** ← Previous: [[12 Biconditional Introduction and Elimination|Biconditional Introduction and Elimination]] · [[00 Formal Logic MOC|Section index]] · Next: [[14 Categorical Syllogisms|Categorical Syllogisms]] →
<!--/nav-->
