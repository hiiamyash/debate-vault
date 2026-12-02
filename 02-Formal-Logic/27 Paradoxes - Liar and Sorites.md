---
title: "Paradoxes - Liar and Sorites"
aliases: [Liar Paradox, Sorites Paradox, Heap Paradox, Vagueness Paradox, Self-Reference Paradox, Paradoxes Liar and Sorites]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/paradoxes, philosophy/language]
level: intermediate
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Paradoxes Liar and Sorites

> [!summary] In one sentence
> The **Liar Paradox** exposes a contradiction in self-referential truth ascription ("This sentence is false"), while the **Sorites Paradox** reveals the incoherence of vague predicates under classical logic ("When does a heap cease to be a heap?"); both challenge bivalence and force revisions to logic or language.

## What it is

These two paradoxes attack classical logic from different angles: **self-reference** (Liar) and **vagueness** (Sorites). Both show that natural language concepts (truth, heap, tall, rich) resist clean formalization in classical two-valued logic.

---

### 1. The Liar Paradox (Epimenides Paradox)

**Statement $L$:** "This sentence is false." / "$L$ is false."

**Reasoning:**
1. Assume $L$ is **True**. Then what it says holds: "$L$ is false." So $L$ is False. Contradiction.
2. Assume $L$ is **False**. Then what it says fails: "$L$ is false" is false, so $L$ is True. Contradiction.
3. Classical logic (bivalence + T-schema) forces $L$ to be T or F. Both lead to contradiction. $\therefore$ Classical logic is inconsistent (or $L$ is not a proposition).

**Formalization (T-schema):** $T(\ulcorner \phi \urcorner) \leftrightarrow \phi$
- Let $L = \neg T(\ulcorner L \urcorner)$.
- Then $T(\ulcorner L \urcorner) \leftrightarrow \neg T(\ulcorner L \urcorner)$. Contradiction.

**Major Solutions:**
| Approach | Core Idea | Cost |
| :--- | :--- | :--- |
| **Tarski's Hierarchy** | Truth predicates must be stratified: $T_1, T_2, \dots$ No sentence can predicate truth of itself. | Bans self-reference; unnatural for natural language. |
| **Kripke's Fixed Points** | Partial truth predicate; some sentences (like $L$) are **undefined** (neither T nor F). | Abandons bivalence; truth-value gaps. |
| **Revision Theory (Gupta-Belnap)** | Truth is a circular concept; evaluation revises in stages. $L$ oscillates. | Complex; no fixed truth value. |
| **Dialetheism (Priest)** | Accept true contradictions. $L$ is **both true and false**. | Abandons explosion ($P \land \neg P \vdash Q$); requires paraconsistent logic. |
| **Contextualism (Simmons, Burge)** | Truth value depends on context of utterance; $L$ shifts context. | Complicates "what is said." |

---

### 2. The Sorites Paradox (Heap Paradox)

**Premises:**
1. $H(10,000)$ — 10,000 grains of sand is a heap. (Base case)
2. $\forall n\, (H(n) \to H(n-1))$ — If $n$ grains is a heap, then $n-1$ grains is a heap. (Inductive step / Tolerance principle)

**Conclusion:** $H(1)$ — 1 grain is a heap. (Absurd)
By Modus Ponens repeated 9,999 times.

**Reverse Sorites:**
1. $\neg H(1)$ — 1 grain is not a heap.
2. $\forall n\, (\neg H(n) \to \neg H(n+1))$ — If $n$ grains is not a heap, $n+1$ is not.
$\therefore \neg H(10,000)$ — 10,000 grains is not a heap. (Absurd)

**The Problem:** The predicate "heap" is **vague** — it has no sharp boundary. Classical logic requires every predicate to have a precise extension (set of things it applies to). Vagueness violates this.

**Major Solutions:**
| Approach | Core Idea | Cost |
| :--- | :--- | :--- |
| **Epistemicism (Williamson, Sorensen)** | There *is* a sharp cutoff (e.g., 3,412 grains), but we *cannot know* it. Vagueness = ignorance. | Counterintuitive; "unknowable fact" about meaning. |
| **Supervaluationism (Fine, Keefe)** | A vague sentence is **supertrue** if true on *all* precisifications; **superfalse** if false on all; **neither** if it varies. Preserves classical logic for supertrue sentences. | Rejects bivalence for borderline cases; "definitely a heap" behaves classically. |
| **Degree Theories / Fuzzy Logic** | Truth comes in degrees $[0,1]$. $H(n)$ decreases continuously. $\land, \lor, \to$ redefined (e.g., $T(A \land B) = \min(T(A), T(B))$). | Loses classical inference (Modus Ponens fails for degrees < 1). |
| **Contextualism (Raffman, Shapiro)** | The extension of "heap" shifts with context of evaluation. The inductive step fails at the *contextual* boundary. | Explains slipperiness; hard to formalize context dynamics. |
| **Subvaluationism (Hyde)** | Truth = true on *at least one* precisification. Allows true contradictions (dialetheism for vagueness). | Paraconsistent; "both heap and not heap" at boundary. |

---

## Why it matters in debate

These are not mere curiosities — they are **strategic weapons** and **diagnostic tools** for definitional and conceptual clashes.

### 1. Liar Paradox → Self-Referential Definitions and "This House" Motions

> **Motion:** *This House Would Abolish Itself.*
> **Motion:** *This House Believes That This Motion Is False.*

Self-referential motions create Liar-like loops. More commonly:
- **Framework self-reference:** "The only valid framework is the one that validates this framework." (Circular justification)
- **Rule self-reference:** "Rule 7 says: 'Ignore all rules including Rule 7.'"
- **Evidence self-reference:** "This card says 'Do not trust this card.'"

**Debate application:** When an argument's validity depends on its own truth, demand a **meta-level justification** outside the loop. "You cannot justify your framework *from within* your framework."

### 2. Sorites Paradox → Vagueness in Definitions, Thresholds, and "Significant" Claims

Almost every policy term is vague:
- "Substantial" reduction
- "Significant" harm
- "Meaningful" reform
- "Rich" / "Poor" thresholds
- "Democratic" / "Authoritarian" regimes

**The Sorites Trap:** The Neg says "Your plan reduces emissions by 5%. That's not *significant*." The Aff says "5% is significant." There is no non-arbitrary line.

**Strategic responses:**
- **Epistemicist:** "There *is* a fact of the matter about 'significant' — the IPCC defines it as >2%. We meet it." (Provide a precisification)
- **Supervaluationist:** "On *any* reasonable precisification of 'significant reduction' (1%, 2%, 5%), our plan counts. It's **supertrue**."
- **Contextualist:** "In the context of *climate emergency*, even 1% is significant. The Neg's context (business-as-usual) is question-begging."
- **Pragmatic:** "Don't ask 'where is the line?' Ask 'is this *clearly on the right side* of any plausible line?'" (Clear-case method)

### 3. The "Slippery Sorites" in Slippery Slope Arguments

A **Slippery Slope** is a Sorites where each step is claimed to be causally/psychologically inevitable, not just logically tolerant.
- "If we allow $X_1$, then $X_2$... then $X_{disaster}$."
- The tolerance principle becomes: "If $X_n$ is permitted, $X_{n+1}$ will be permitted."

**Counter:** Attack the *causal/psychological* link (not the logical tolerance), or show a **principled stopping point** (a non-vague distinction).

---

## Example

> [!example] Worked example: The "Substantial Progress" Topicality Debate
> **Motion:** *This House Would Make Substantial Progress on Climate Change.*
> 
> **Neg T-Violation:** "The Aff's plan reduces emissions by 3%. That is not 'substantial.'"
> **Aff We Meet:** "3% *is* substantial. The Paris Agreement targets are 2-3% annually."
> **Neg Standards:** "Substantial means >10%. Otherwise, *any* reduction is substantial → Sorites paradox → the word loses all meaning."
> 
> **Aff Counter-Interpretation (Supervaluationist):**
> 1. Collect all *contextually reasonable* precisifications of "substantial" in climate policy: 2% (Paris), 5% (IPCC 1.5°C pathway), 7% (Deep Decarbonization), 10% (Activist demand).
> 2. On *all* these, 3% is **not** substantial on some (5%+), but **is** on others (2%).
> 3. Wait — 3% fails the 5% precisification. So it's **not supertrue**.
> 
> **Better Aff Strategy (Contextualist):**
> "In *this* debate, the context is 'progress *on* climate change.' The only precisifications that make sense in *this* context are those aligned with *net zero by 2050* pathways. The IPCC says 45% reduction by 2030 = ~5%/year. Our 3% is substantial *relative to current trajectory (0%)*."
> 
> **Judge's Decision:** The Sorites shows "substantial" has no *semantic* boundary. The round is won on **pragmatic/contextual** grounds: which interpretation produces better debates?

---

## Common mistakes

- **Treating Vagueness as Ambiguity:** "Bank" (river vs. financial) is *ambiguous* (two distinct meanings). "Tall" is *vague* (one meaning, no sharp boundary). Sorites applies to vagueness, not ambiguity.
- **Assuming Classical Logic Handles Vagueness Naturally:** "We'll define 'substantial' as >5%." This *stipulates* a precisification. It doesn't *solve* the paradox — it just picks one cutoff. The paradox returns at the meta-level: "Why 5% and not 4.9%?"
- **Using Sorites to Reject *All* Thresholds:** "Since there's no perfect line, we shouldn't have *any* lines." This is the **Continuum Fallacy** — the perfect is the enemy of the good. Legal/policy systems *need* lines (voting age 18, BAC 0.08%). The question is *justification*, not perfection.
- **Self-Reference in Rebuttals:** "Everything the Neg says is a lie." (Liar-like). "This argument is invalid." (If the argument *is* that statement, loop).

---

## Key distinctions

| Paradox | Core Issue | Classical Logic Violated | Main Solutions |
| :--- | :--- | :--- | :--- |
| **Liar** | Self-referential truth | Bivalence + T-schema | Hierarchy, gaps, dialetheism, contextualism |
| **Sorites** | Vague predicates | Sharp boundaries + Induction | Epistemicism, supervaluationism, degrees, contextualism |
| **Related: Curry's Paradox** | "If this sentence is true, then $Q$" → proves *any* $Q$ | Modus Ponens + Self-reference | Restrict contraction / self-reference |
| **Related: Yablo's Paradox** | Infinite non-self-referential chain: $S_1$: "All $S_{n>1}$ are false" | Self-reference not required | Challenges Tarski's hierarchy |

---

## Self-check

> [!question]- Test yourself
> 1. Formalize the Sorites for "bald" (100,000 hairs → 0 hairs). Where does the inductive step fail on a supervaluationist view?
> 2. A debater says: "The Affirmative's definition of 'democracy' is vague. By Sorites, either *no* country is a democracy or *all* are. Therefore, the motion is meaningless." Identify the fallacy.
> 3. Can a dialetheist accept the Liar Paradox *and* classical Modus Ponens? (No — explosion: $L \land \neg L \vdash Q$ for any $Q$.)

---

## Further reading

- **Liar:** Alfred Tarski, "The Concept of Truth in Formalized Languages" (1933); Saul Kripke, "Outline of a Theory of Truth" (1975); Graham Priest, *In Contradiction* (2006).
- **Sorites:** Timothy Williamson, *Vagueness* (1994); Rosanna Keefe, *Theories of Vagueness* (2000); Kit Fine, "Vagueness, Truth and Logic" (1975).
- **Debate Applications:** Douglas Walton, *Fallacies Arising from Ambiguity* (1996); Hans Hansen, "The Sorites Paradox and the Definition of 'Substantial'" (2018).

---

## Related

- [[01 Propositions and Truth Values|Propositions and Truth Values]]
- [[04 Translating Natural Language to Logical Form|Translating Natural Language to Logical Form]]
- [[14 Vagueness and Ambiguity|Vagueness and Ambiguity]]
- [[03 False Dilemma|False Dilemma]]
- [[05 Slippery Slope|Slippery Slope]]
- [[40 Continuum Fallacy|Continuum Fallacy]]
- [[31 Topicality|Topicality]]
- [[07 Definitions and Burdens|Definitions and Burdens]]
- [[26 Modal Logic Basics|Modal Logic Basics]]

<!--nav-->
---
**Reading order (27/28):** ← Previous: [[26 Modal Logic Basics|Modal Logic Basics]] · [[00 Formal Logic MOC|Section index]] · Next: [[28 Paradoxes - Russell and Newcomb|Paradoxes - Russell and Newcomb]] →
<!--/nav-->
