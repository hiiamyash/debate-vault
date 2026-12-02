---
title: "Existential Instantiation and Generalization"
aliases: [Existential Rules, Quantifier Rules for Existential]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/quantifier-rules]
level: intermediate
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Existential Instantiation and Generalization

> [!summary] In one sentence
> **Existential Instantiation** lets you derive a specific instance $P(c)$ from an existential claim $\exists x\, P(x)$ by introducing a *constant* (named object $c$), while **Existential Generalization** lets you infer $\exists x\, P(x)$ from a specific instance $P(c)$ by claiming that something in the domain has property $P$.

## What it is

### The Existential Quantifier

The **existential quantifier** ($\exists$) expresses "there exists" or "at least one" or "some." Formally, $\exists x\, P(x)$ means "there exists at least one object in the domain of discourse that has property $P$."

The **universal quantifier** ($\forall$) expresses "for all": $\forall x\, P(x)$ means "every object in the domain has property $P$."

Unlike universal quantification, existential quantification is not closed under the same types of reasoning. We need special rules for handling existentials.

### Existential Instantiation

**Existential Instantiation** is the rule that allows you to reason from an existential claim to a specific instance:

> From $\exists x\, P(x)$, infer $P(c)$ for some new constant $c$ (not previously in the proof).

The key constraint: $c$ must be an **arbitrary constant**—a symbol representing some specific but unnamed object in the domain. The letter $c$ is arbitrary; it could be $a$, $b$, or any unused symbol. What matters is that it's "fresh" or "new" and not already appearing in the proof.

#### Why the freshness constraint?

If we could use any constant for existential instantiation, we could commit a logical error. Consider:

> Premises: $\exists x\, (Cat(x))$ (There exists a cat), $\forall x\, (Cat(x) \to Mammal(x))$ (All cats are mammals), $\exists x\, (Dog(x))$ (There exists a dog).
> 
> **Fallacious reasoning:**
> 1. $\exists x\, Cat(x)$ (premise)
> 2. $Cat(c_1)$ (EI from 1, $c_1$ fresh)
> 3. $Cat(c_1) \to Mammal(c_1)$ (UI from 2)
> 4. $Mammal(c_1)$ (MP from 2, 3)
> 5. $\exists x\, Mammal(x)$ (EG from 4) ← This is valid.
> 
> But if we then say: "From the same existential, let $Dog(d)$, so $Dog(f)$ where $f$ is fresh... wait, we already know $\exists Dog$, but there's no connection between $c_1$ (a cat) and $f$ (a dog) unless we show they're the same object or different objects.
> 
> The fresh constant ensures we're reasoning about *some particular* element of the domain without pre-judging which one.

#### Example

> **Premise:** "Some students failed the exam." (Symbolized: $\exists x\, Student(x) \land Failed(x)$)
> 
> **Existential Instantiation:** Introduce a fresh constant, say $a$, representing a particular student who failed:
> $Student(a) \land Failed(a)$

> Now we can reason about $a$: if $Student(a)$ and $Student(a) \to Passed(a)$, then $Passed(a)$. From $Passed(a)$, we can generalize to $\exists x\, Passed(x)$.

### Existential Generalization

**Existential Generalization** is the converse rule:

> From $P(c)$, infer $\exists x\, P(x)$.

This allows us to move from a specific instance to an existential claim: if we've shown that a particular object $c$ has property $P$, then at least one object in the domain has property $P$.

The rule applies to **any** constant $c$, regardless of whether it's fresh or already in the proof. This is because if $c$ has property $P$, then certainly there exists something with property $P$.

#### Example

> **From:** "Alice (the student) passed the exam." Symbolized: $Passed(Alice)$.
> 
> **Existential Generalization:** "Some student passed the exam." Symbolized: $\exists x\, Student(x) \land Passed(x)$.

> In natural deduction, we often need to establish existential claims from specific evidence. Say we have a study showing that "John Smith, a registered voter, donated to charity." We can generalize to "Some registered voter donated to charity."

### Why it matters in debate

#### 1. Translating "some" and "some people" arguments

Debaters frequently use statements like "Some economists argue..." or "Some studies show..." These are existential claims. The opposition may challenge them by asking for specificity:

> **Affirmative:** "Some studies show that our plan reduced carbon emissions by 15%."
> 
> **Negative:** "Which studies? Show us the specific study and its evidence."

> **Debate response:** The negation is valid, but EI lets us analyze it formally. We assume "some study" refers to a particular study $s$, and evaluate that study's evidence. If the study fails, the existential claim may still be true (there might be other studies), but the specific one has been disproven.

#### 2. Attacking "there exists" without evidence

The burden of proving an existential claim lies with the side asserting it. Unlike a universal claim ("All students passed"), which is strong but potentially falsifiable, an existential claim ("Some students failed") is weaker in one sense but still requires evidence:

> **Affirmative:** "Some critics say our plan is flawed."
> 
> **Negative:** "Name one critic. Present the critique. If none exists, then 'some' is false—you're making an argument from ignorance by claiming critics exist."

> **Strategy:** Demand that the affirmative demonstrate the existential. Without specific evidence of *which* criticism (or *which* student, *which* study), the claim is mere assertion.

#### 3. Cross-examination technique

The technique of "spotting the EI" during cross-examination:

> **Affirmative:** "Our polling shows support in key demographics."
> 
> **Negative CX:** "Which demographics? What are the specific numbers? If you can't name one demographic where support exceeded 50%, then your 'some demographics' claim is unsupported."

> The negative's CX forces the affirmative to instantiate a specific demographic (move from $\exists x\, Support(x)$ to $Support(D_1)$, $Support(D_2)$, etc.), or concede that the existential isn't adequately supported.

#### 4. Universal vs. Existential burden shift

In LD debate, value frames can shift between universal and existential burdens:

> **Pro:** "Liberty is the highest value. We must prove that restriction X doesn't violate liberty."
> 
> **Con:** "You're asking us to prove a universal negative. Show us that X violates liberty in *every* case. We'll show just one case where it doesn't—so $\neg \forall x\, ViolatesLiberty(x, X)$, which is $\exists x\, \neg ViolatesLiberty(x, X)$."

> Here, the concession flips the burden from proving a universal (hard) to disproving it (finding one counterexample). The existential generalizes from that counterexample.

### Common mistakes

- **EI with a constant already in the proof:** Using a symbol like $a$ for EI that already appears elsewhere creates illegitimate connections. Always use a fresh constant.
- **EG without justification:** Moving from $P(a)$ to $\exists x\, P(x)$ is valid, but you need $P(a)$ to be true. If you've proven $P(a)$ on false premises, the existential is also undermined.
- **Confusing "some" with "many" or "most":** "Some students passed" ≠ "Many students passed." Existential quantifier is minimal—at least one, not most.
- **Assuming the existential implies the universal:** Proving $\exists x\, P(x)$ does not prove $\forall x\, P(x)$. The converse is also false.

## Key distinctions

| Concept | Definition | Key Feature |
| :--- | :--- | :--- |
| **Existential Instantiation** | From $\exists x\, P(x)$, derive $P(c)$ for fresh $c$. | $c$ must be new to the proof; used to reason about *some* instance. |
| **Existential Generalization** | From $P(c)$, derive $\exists x\, P(x)$. | $c$ can be any constant; moves from specific to general existence. |
| **Universal Instantiation** | From $\forall x\, P(x)$, derive $P(a)$ for any $a$. | $a$ can be any constant, existing or not. |
| **Universal Generalization** | From $P(a)$ for *arbitrary* $a$, derive $\forall x\, P(x)$. | $a$ must be arbitrary (universally quantified), not a specific individual. |
| **Arbitrary constant** | A constant treated as standing for any element of the domain. | Universal Generalization requires true arbitrariness. |

## Example

> [!example] Worked example
> Consider a policy debate on the motion: *This House Would Provide Free College Tuition.*

> **Affirmative case:** "Some economists predict that free college will boost GDP by 1.5% through increased human capital. Therefore, our plan is beneficial."

> **Negative response using EI/BE:**
> 
> 1. "They're making an existential claim: $\exists x\, Economist(x) \land Predicts(GDPBoost, Plan)$. To prove this, they need to instantiate a specific economist and their prediction.
> 
> 2. 'You cite a 'study' by economists. Which economist? What's their model? If it's a single economist with a fringe prediction, that's $\exists$ true, but is it persuasive for the judges?
> 
> 3. 'Even if we accept their economic model as $E$, and their prediction as $P$: they've shown $\exists x\, E(x) \land P(x)$. But the real burden is $\forall x\, (Effect(x, Plan))$ or at least a strong statistical majority, not just 'some.'

> **Alternative negative strategy:** "They claim $Some economists predict$ GDP boost. By Existential Instantiation, assume Economist(a) and Predicts(a, GDPBoost). But can we prove this? The economist cites a 2023 paper that assumed perfect market response. When we instantiate the assumptions (full employment, no external shocks), the model breaks. So their existential is based on unsound premises, and we can argue that the existential claim doesn't support the universal claim 'the plan will boost GDP' that they need for their case."

## Self-check

> [!question]- Test yourself
> 1. What's the key difference between using a "fresh constant" in Existential Instantiation versus using any constant in Existential Generalization?
> 2. If you prove $P(a)$ for a specific individual $a$, what can you validly conclude using Existential Generalization? What if you prove $P(a)$ for an arbitrary $a$?
> 3. The affirmative says "some studies show this policy works." What cross-examination question would force them to instantiate a specific study, and why is that important?

---

## Further reading

- Irving M. Copi and Carl Cohen, *Introduction to Logic*, Chapter 9 (Quantifier Rules).
- Patrick J. Hurley, *A Concise Introduction to Logic* (on natural deduction with quantifiers).
- Douglas N. Walton, *Argumentation Schemes for the Assessment of Scientific Claims* (on evidential burden of existential statements).

## Related

- [[16 Universal Instantiation and Generalization|Universal Instantiation and Generalization]]
- [[05 Modus Ponens|Modus Ponens]]
- [[19 Conditional Proof|Conditional Proof]]
- [[10 Addition and Disjunctive Addition|Addition and Disjunctive Addition]]
- [[09 Conjunction and Simplification|Conjunction and Simplification]]
- [[22 Dilemmas and False Dilemmas|Dilemmas and False Dilemmas]]
- [[04 Translating Natural Language to Logical Form|Translation of Natural Language to Logical Form]]
- [[23 Burden of Proof and Negative Claims|Burden of Proof and Negative Claims]]

<!--nav-->
---
**Reading order (17/28):** ← Previous: [[16 Universal Instantiation and Generalization|Universal Instantiation and Generalization]] · [[00 Formal Logic MOC|Section index]] · Next: [[18 Proof by Cases|Proof by Cases]] →
<!--/nav-->
