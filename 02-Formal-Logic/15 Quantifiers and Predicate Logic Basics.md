---
title: "Quantifiers and Predicate Logic Basics"
aliases: [Predicate Logic, First-Order Logic, Quantification Theory]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/predicate-logic, logic/quantifiers]
level: intermediate
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Quantifiers and Predicate Logic Basics

> [!summary] In one sentence
> Predicate logic extends propositional logic by adding **quantifiers** (universal $\forall$ and existential $\exists$) and **predicates** with **arguments**, allowing formal analysis of arguments involving "all," "some," "none," and relational structures that propositional logic cannot capture.

## What it is

Propositional logic treats atomic propositions ($P, Q, R$) as unstructured atoms. **Predicate logic** (First-Order Logic) decomposes propositions into:
- **Individual constants** ($a, b, c$): specific objects (e.g., "Socrates", "The Paris Agreement")
- **Variables** ($x, y, z$): placeholders for objects
- **Predicates** ($F, G, R$): properties ($Fx$ = "$x$ is a philosopher") or relations ($Rxy$ = "$x$ loves $y$")
- **Quantifiers**: $\forall$ (for all) and $\exists$ (there exists)

### Syntax

| Symbol | Reading | Example |
| :--- | :--- | :--- |
| $\forall x\, Fx$ | "For all $x$, $Fx$" / "Everything is $F$" | $\forall x\, (\text{Human}(x) \to \text{Mortal}(x))$ |
| $\exists x\, Fx$ | "There exists an $x$ such that $Fx$" / "Something is $F$" | $\exists x\, (\text{Human}(x) \land \text{Philosopher}(x))$ |
| $\forall x\, (Fx \to Gx)$ | "All $F$ are $G$" | Universal Affirmative (A) |
| $\exists x\, (Fx \land Gx)$ | "Some $F$ are $G$" | Particular Affirmative (I) |
| $\forall x\, (Fx \to \neg Gx)$ | "No $F$ are $G$" | Universal Negative (E) |
| $\exists x\, (Fx \land \neg Gx)$ | "Some $F$ are not $G$" | Particular Negative (O) |

### Quantifier Negation Equivalences (Square of Opposition in FOL)

$$\begin{aligned}
\neg\forall x\, Fx &\equiv \exists x\, \neg Fx &\text{("Not all are $F$" = "Some are not $F$")} \\
\neg\exists x\, Fx &\equiv \forall x\, \neg Fx &\text{("None are $F$" = "All are non-$F$")} \\
\forall x\, Fx &\equiv \neg\exists x\, \neg Fx \\
\exists x\, Fx &\equiv \neg\forall x\, \neg Fx
\end{aligned}$$

### Scope and Binding

In $\forall x\, (Fx \to \exists y\, Gyx)$, the $\forall x$ binds $x$ in $Fx$ and in $Gyx$; the $\exists y$ binds only $y$ in $Gyx$. **Free variables** (unbound) make a formula an *open formula*, not a proposition with a truth value.

---

## Why it matters in debate

Predicate logic is the **native language of policy debate**, value criteria, and topicality arguments. It captures the structure that propositional logic misses: *generality*, *existence claims*, and *relations between entities*.

### 1. Translating "All/Some/None" Claims

Debate motions and arguments are saturated with quantified claims:
- "All nations have a right to self-determination." $\to \forall x\, (\text{Nation}(x) \to \text{HasRight}(x, \text{SelfDetermination}))$
- "Some sanctions regimes cause humanitarian harm." $\to \exists x\, (\text{Sanctions}(x) \land \text{CausesHarm}(x))$
- "No legitimate government tortures." $\to \forall x\, (\text{LegitimateGov}(x) \to \neg\text{Tortures}(x))$

**Mis-quantification** is a major source of straw-manning and equivocation:
- Opponent says "Some studies show $X$." You refute as if they said "All studies show $X$." (Confusing $\exists$ with $\forall$)
- You say "Our policy helps people." Opponent demands "Which people? All?" (Forcing $\forall$ where you meant $\exists$)

### 2. Topicality and Definitions as Quantifier Fights

> **Motion:** *This House Would Ban Autonomous Weapons.*
> 
> **Neg T-Interpretation:** "Ban" = $\forall x\, (\text{AutonomousWeapon}(x) \to \text{Prohibited}(x))$ (total prohibition)
> **Aff Counter-Interpretation:** "Ban" = $\exists x\, (\text{AutonomousWeapon}(x) \land \text{Prohibited}(x))$ (partial restriction)
> 
> The entire T debate reduces to: **Which quantifier does "ban" carry in context?**

### 3. Relational Predicates for Causal Chains

Propositional logic: $A \to B \to C$ (flat chain).
Predicate logic: $\text{Causes}(a, b) \land \text{Causes}(b, c) \to \text{Causes}(a, c)$ (transitivity of causation).
This allows formalizing **causal mechanisms** with multiple actors:
- $\forall x\, \forall y\, (\text{Policy}(x) \land \text{Affects}(x, y) \to \text{Responsible}(x, y))$

### 4. Nested Quantifiers and Scope Ambiguities

> "Every debater loves some judge."
> - $\forall x\, (\text{Debater}(x) \to \exists y\, (\text{Judge}(y) \land \text{Loves}(x, y)))$ — Each debater has *their own* favorite judge.
> - $\exists y\, (\text{Judge}(y) \land \forall x\, (\text{Debater}(x) \to \text{Loves}(x, y)))$ — There is *one* judge all debaters love.

**Scope ambiguity** is a strategic tool and a trap. Debaters exploit it; judges must resolve it.

---

## Example

> [!example] Worked example: The "Universal Human Rights" Clash
> **Motion:** *This House Believes That Economic Sanctions Violate Human Rights.*
> 
> **Proposition Constructive:**
> 1. $\forall x\, (\text{Human}(x) \to \text{HasRight}(x, \text{Food}))$ — Universal right to food.
> 2. $\exists y\, (\text{Sanctions}(y) \land \text{Prevents}(y, \text{FoodAccess}))$ — Some sanctions prevent food access.
> 3. $\forall z\, (\text{Prevents}(z, \text{FoodAccess}) \to \text{Violates}(z, \text{RightToFood}))$ — Blocking food violates the right.
> 4. $\therefore \exists y\, (\text{Sanctions}(y) \land \text{Violates}(y, \text{HumanRights}))$ — Some sanctions violate human rights.
> 
> **Opposition Rebuttal (Quantifier Shift):**
> - "The Proposition proves $\exists y$ (some sanctions violate rights), but the motion says *sanctions violate rights* — implying $\forall y$ (all sanctions). This is a **quantifier shift fallacy**: inferring $\forall y\, \phi(y)$ from $\exists y\, \phi(y)$."
> - **Counter-model:** Targeted sanctions on luxury goods ($\text{Sanctions}(y) \land \neg\text{Prevents}(y, \text{FoodAccess})$). These exist. So $\neg\forall y\, \text{Violates}(y)$.
> 
> **Proposition Clarification:** "We defend: $\text{TypicalSanctions} \to \text{ViolateRights}$. Formally: $\forall y\, (\text{ComprehensiveSanctions}(y) \to \text{Violates}(y))$. The debate is about the *general practice*, not edge cases."

---

## Common mistakes

- **Quantifier Shift Fallacy (Illicit Conversion):**
  - $\forall x\, \exists y\, Rxy \vdash \exists y\, \forall x\, Rxy$ — "Everyone loves someone" $\not\to$ "Someone is loved by everyone."
  - $\exists y\, \forall x\, Rxy \vdash \forall x\, \exists y\, Rxy$ — Valid (but converse is not).
- **Vacuous Truth Traps:** $\forall x\, (\text{Unicorn}(x) \to \text{Magical}(x))$ is true (no unicorns). In debate, "All our uncontested arguments are true" is vacuously true if you *have* no uncontested arguments. Don't let opponents claim victory via vacuous universals.
- **Confusing $\forall x (Fx \to Gx)$ with $\forall x Fx \to \forall x Gx$:**
  - "If everyone is a debater, then everyone is smart." ($\forall x\, (Dx \to Sx)$ vs $\forall x\, Dx \to \forall x\, Sx$)
  - The first says *each* debater is smart. The second says *if the whole world are debaters, then the whole world is smart*. Different truth conditions.
- **Free Variable Confusion:** "It works." — What is "it"? The plan? The counterplan? The permutation? Unbound variables = ambiguous arguments.

---

## Key distinctions

| Concept | Notation | Debate Relevance |
| :--- | :--- | :--- |
| **Universal Quantifier** | $\forall x$ | "All", "Every", "Any", "Each" |
| **Existential Quantifier** | $\exists x$ | "Some", "At least one", "There exists" |
| **Unique Existential** | $\exists! x$ | "Exactly one" — rare but useful for "unique actor" debates |
| **Scope** | $\forall x (P(x) \to Q(x))$ vs $(\forall x P(x)) \to Q$ | Topicality, framework, mechanism specification |
| **Domain of Discourse** | Implicit set over which $x$ ranges | "In this round," "Under international law," "In the status quo" |

---

## Self-check

> [!question]- Test yourself
> 1. Translate: "Every policy that increases surveillance decreases privacy. Some proposed policies increase surveillance. Therefore, some proposed policies decrease privacy."
> 2. Is $\forall x\, (Px \to Qx) \vdash \exists x\, (Px \land Qx)$ valid? (Hint: What if the domain is empty or no $x$ satisfies $P$?)
> 3. Formalize the topicality violation: "The Affirmative's plan is not 'substantial' because it only affects 0.1% of the target population."

---

## Further reading

- Irving M. Copi et al., *Introduction to Logic*, Chapters 10–11 (Predicate Logic, Quantification).
- Peter Smith, *An Introduction to Formal Logic*, Chapters 22–27.
- Wilfrid Hodges, *Logic* (Penguin), Chapters 12–15 (excellent on quantifier scope).
- Richard Montague, "English as a Formal Language" (1970) — formal semantics of natural language quantifiers.

---

## Related

- [[14 Categorical Syllogisms|Categorical Syllogisms]]
- [[01 Propositions and Truth Values|Propositions and Truth Values]]
- [[04 Translating Natural Language to Logical Form|Translating Natural Language to Logical Form]]
- [[17 Existential Instantiation and Generalization|Existential Instantiation and Generalization]]
- [[16 Universal Instantiation and Generalization|Universal Instantiation and Generalization]]
- [[25 Spotting Invalid Structure in Speeches|Spotting Invalid Structure in Speeches]]
- [[23 Burden of Proof and Negative Claims|Burden of Proof and Negative Claims]]
- [[31 Topicality|Topicality]]

<!--nav-->
---
**Reading order (15/28):** ← Previous: [[14 Categorical Syllogisms|Categorical Syllogisms]] · [[00 Formal Logic MOC|Section index]] · Next: [[16 Universal Instantiation and Generalization|Universal Instantiation and Generalization]] →
<!--/nav-->
