---
title: "Truth Tables and Logical Equivalences"
aliases: [De Morgan's Laws, Logical Equivalence, Semantic Equivalence]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/truth-tables, logic/equivalence, debate/refutation]
level: beginner
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Truth Tables and Logical Equivalences

> [!summary] In one sentence
> Truth tables provide a complete, mechanical procedure that enumerates all possible truth values for propositions and their combinations, while logical equivalences allow substitution of equivalent expressions without changing meaning, enabling simplification and validation of argument structures.

## What it is

A **truth table** is a tabular method that exhaustively lists every possible combination of truth values for the atomic propositions in a logical expression and computes the resulting truth value for the compound statement under each combination. It serves as both a semantic device (showing meaning) and a syntactic tool (enabling manipulation).

### Construction Principles

For $n$ distinct atomic propositions, a complete truth table requires $2^n$ rows to cover every possibility. Each row represents a **state of affairs** or **interpretation**.

**Standard Truth Values:**

| Operator | Symbol | Meaning |
| :--- | :--- | :--- |
| Negation | $\neg P$ | Not-P |
| Contradiction | $\bot$ | Always false |
| Contradiction | $\top$ | Always true |
| Conjunction | $P \land Q$ | Both P and Q |
| Disjunction | $P \lor Q$ | At least one (inclusive or) |
| Conditional | $P \to Q$ | False only when P=T, Q=F |
| Biconditional | $P \leftrightarrow Q$ | Both same truth value |

### Core Logical Equivalences

The following equivalences are foundational for transforming and simplifying logical expressions:

**De Morgan's Laws:**
- $\neg(P \land Q) \equiv \neg P \lor \neg Q$
- $\neg(P \lor Q) \equiv \neg P \land \neg Q$

**Double Negation:**
- $\neg\neg P \equiv P$

**Commutativity:**
- $P \land Q \equiv Q \land P$
- $P \lor Q \equiv Q \lor P$

**Associativity:**
- $(P \land Q) \land R \equiv P \land (Q \land R)$
- $(P \lor Q) \lor R \equiv P \lor (Q \lor R)$

**Distributivity:**
- $P \land (Q \lor R) \equiv (P \land Q) \lor (P \land R)$
- $P \lor (Q \land R) \equiv (P \lor Q) \land (P \lor R)$

**Conditional Equivalences:**
- $P \to Q \equiv \neg P \lor Q$
- $P \to Q \equiv \neg Q \to \neg P$ (Contraposition)

---

## Why it matters in debate

Truth tables and logical equivalences are essential tools for both constructing and dismantling logical arguments:

1. **Mechanical Validity Checking:** When a complex chain of conditionals is presented, a truth table can definitively settle whether the argument form is valid—no matter how counterintuitive the result might seem. For example, $(P \to Q) \land (Q \to R) \to (P \to R)$ is a tautology (always true), demonstrating the validity of hypothetical syllogism.

2. **Exposing Equivalence-Based Refutations:** If two seemingly different arguments are logically equivalent, refuting one refutes the other. For instance, "If we increase taxes, revenue increases" and "Either we don't increase taxes, or revenue increases" have identical truth conditions. An opponent only needs to refute one form.

3. **Simplifying Complex Arguments:** De Morgan's laws let you transform "not (A and B)" into "either not-A or not-B," which can be strategically easier to counter. In debate, this means you can:
   - Attack the disjunction by showing both disjuncts fail
   - Attack the conjunction by showing at least one conjunct fails

4. **Counter-Example Construction:** To show a universal claim is false, find a row in its truth table where all premises are true but the conclusion is false. This is the definitive proof of invalidity.

5. **Debunking "Or" Misunderstandings:** Natural language "or" is often exclusive ("tea or coffee"), but logic's inclusive $\lor$ includes "both." Truth tables make this explicit. When an opponent says "Either we ban all weapons or we allow total warfare," the inclusive reading makes the second option a counter-example to their claim.

---

## Example

> [!example] Worked example: Policy Argument Transformation
>
> **Original Government Argument:**
>
> "Our policy requires that we do not (have high unemployment AND low consumer confidence). Therefore, either we won't have high unemployment, or we won't have low consumer confidence."
>
> **Symbolic Form:**
> - Premise: $\neg(U \land C)$
> - Conclusion: $\neg U \lor \neg C$
>
> **Truth Table Verification:**
>
> | $U$ | $C$ | $U \land C$ | $\neg(U \land C)$ | $\neg U$ | $\neg C$ | $\neg U \lor \neg C$ |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | T | T | T | F | F | F | F |
> | T | F | F | T | F | T | T |
> | F | T | F | T | T | F | T |
> | F | F | F | T | T | T | T |
>
> **Result:** The tables for $\neg(U \land C)$ and $\neg U \lor \neg C$ are identical, proving **logical equivalence** (De Morgan's Law).
>
> **Debate Application:**
>
> The Opposition cannot attack the conclusion ($\neg U \lor \neg C$) without attacking the premise, since they're equivalent. They must show that having **either** high unemployment **or** low confidence is actually a bad outcome, shifting from a logical refutation to an empirical one.

---

## Common mistakes

- **Confusing Material Implication with Causation:** The truth table for $P \to Q$ is true when $P$ is false. This creates the "paradoxes of material implication" — "If 2+2=5, then I am the Pope" is technically true. In debate, distinguish logical conditionals from causal claims.

- **Treating Inclusive Or as Exclusive:** Logic's $\lor$ includes "both." If you need exclusive or (XOR), you must construct it: $(P \lor Q) \land \neg(P \land Q)$.

- **Assuming Equivalence Without Checking:** Not all implications are biconditional. "$P \to Q$" is not the same as "$P \leftrightarrow Q$." Only affirming the consequent proves a biconditional.

- **Misapplying De Morgan's to Negated Conditionals:** $\neg(P \to Q) \equiv P \land \neg Q$ (not $\neg P \to \neg Q$). The contrapositive of $P \to Q$ is $\neg Q \to \neg P$ — a positive statement.

---

## Key distinctions

| Concept | Form | Meaning | Debate Use |
| :--- | :--- | :--- | :--- |
| **Logical Equivalence** | $P \equiv Q$ | Same truth table | Transform and simplify arguments |
| **Material Equivalence** | $P \leftrightarrow Q$ | Implication both ways | Prove biconditional requirements |
| **Logical Implication** | $P \Rightarrow Q$ | Tautology $P \to Q$ | Valid argument form |
| **Logical Entailment** | $\Gamma \models \phi$ | Every model of $\Gamma$ satisfies $\phi$ | Proof-theoretic validity |

---

## Self-check

> [!question]- Test yourself
> 1. Use De Morgan's law to rewrite $\neg(A \lor B \land C)$ (assuming left-to-right grouping).
> 2. Construct a truth table for $(P \to Q) \land (Q \to R) \to (P \to R)$. Is it a tautology?
> 3. Is $P \land (Q \lor R)$ equivalent to $(P \land Q) \lor R$? Prove with a counter-example or truth table.

---

## Further reading

- Ludwig Wittgenstein, *Tractatus Logico-Philosophicus* (1921), §§4.31–4.442
- Irving M. Copi et al., *Introduction to Logic*, Chapter 7 (Truth Tables)
- Elliott Soames, *Logic* (2018), Chapter 3 (Equivalences)

---

## Related

- [[01 Propositions and Truth Values|Propositions and Truth Values]]
- [[05 Modus Ponens|Modus Ponens]]
- [[09 Conjunction and Simplification|Conjunction and Simplification]]
- [[10 Addition and Disjunctive Addition|Addition and Disjunctive Addition]]
- [[14 Categorical Syllogisms|Categorical Syllogisms]]
- [[20 Reductio ad Absurdum|Reductio ad Absurdum]]

<!--nav-->
---
**Reading order (3/28):** ← Previous: [[02 Validity vs Soundness|Validity vs Soundness]] · [[00 Formal Logic MOC|Section index]] · Next: [[04 Translating Natural Language to Logical Form|Translating Natural Language to Logical Form]] →
<!--/nav-->
