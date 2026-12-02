---
title: "Propositions and Truth Values"
aliases: [Truth Values, Propositional Logic Basics, Declarative Statements]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/propositions]
level: beginner
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Propositions and Truth Values

> [!summary] In one sentence
> A proposition is a declarative statement that is capable of being either true or false, serving as the fundamental building block of formal logic and debate.

## What it is

In formal logic, a **proposition** (or statement) is an assertion that expresses a complete thought and possesses a **truth value**—meaning it is either **True (T)** or **False (F)**. Propositions form the foundation of logical reasoning because arguments are constructed by linking propositions together into premises and conclusions.

Not all sentences are propositions. Formal logic strictly distinguishes declarative assertions from non-declarative linguistic forms:

- **Propositions (Declarative):** "Universal basic income reduces absolute poverty." (Can be evaluated as true or false).
- **Questions (Interrogative):** "Does carbon pricing reduce emissions?" (Has no truth value).
- **Commands (Imperative):** "Pass the climate legislation immediately." (Has no truth value).
- **Exclamations (Exclamatory):** "What a terrible policy!" (Expresses emotion, not an evaluative truth claim).

### Classical Truth Values and Principles

Traditional classical logic operates on **bivalence**, governed by three primary logical axioms originally formalized by [[03 Aristotle|Aristotle]]:

1. **The Principle of Bivalence:** Every proposition has exactly one truth value—it is either true or false, never both, and never neither.
2. **The Law of Non-Contradiction:** A proposition cannot be both true and false at the same time and in the same respect ($P \land \neg P$ is impossible).
3. **The Law of Excluded Middle:** A proposition must be either true or its negation must be true ($P \lor \neg P$ must hold).

In formal symbolic logic, variables such as $P, Q, R$ represent atomic propositions. Logical connectives (like AND $\land$, OR $\lor$, IF...THEN $\to$, and NOT $\neg$) combine atomic propositions into compound propositions, whose truth values depend deterministically on the truth values of their constituent parts.

---

## Why it matters in debate

In competitive and public debate, arguments fail when debaters confuse non-propositional rhetoric, moral posturing, or vague questions with clear logical propositions. 

Understanding propositions and truth values allows debaters to:
1. **Isolate the Core Claim:** Strip away fluff, emotive language, and rhetorical flair to identify the exact declarative statement the opposition is asking the judge to accept.
2. **Determine Truth Conditions:** Force opponents to define under what precise factual or logical conditions their proposition would evaluate to false.
3. **Prevent Equivocation:** Ensure that key terms within a proposition retain a constant meaning throughout the debate so its truth value does not shift mid-round.

---

## Example

> [!example] Worked example
> Consider a debate on the motion: *This House Would Mandate Nuclear Energy.*
> 
> **Rhetorical Statement (Non-propositional):** "How can we sit here while the planet burns? We must embrace clean energy!"
> 
> **Logical Decomposition into Propositions:**
> - $P$: Nuclear energy generation produces zero direct carbon emissions. (Truth Value: True)
> - $Q$: Grid reliability requires non-intermittent baseload power. (Truth Value: True)
> - $R$: Mandating nuclear energy is the most cost-effective path to decarbonization. (Truth Value: Contested / Debatable)
> 
> By isolating $R$ as the key contested proposition, the Opposition can focus refutation on economic cost per megawatt-hour rather than arguing over emotional appeals or settled scientific facts.

---

## Common mistakes

- **Confusing Sentences with Propositions:** Treating two different English sentences (e.g., "The dog bit John" vs. "John was bitten by the dog") as separate logical claims when they express the exact same proposition.
- **Treating Values as Non-Propositions:** Assuming moral statements like "Targeted assassination is unjust" cannot be propositions. In normative debate, evaluative claims are treated as propositions that evaluate to true or false within specified normative frameworks.
- **Conflating Truth with Validity:** Believing an argument is valid simply because its individual propositions are true, or rejecting an argument's logical structure because one premise is empirically false. (See [[02 Validity vs Soundness|Validity vs Soundness]]).

---

## Key distinctions

| Concept | Definition | Key Feature |
| :--- | :--- | :--- |
| **Proposition** | The abstract semantic content of a declarative statement. | Has a truth value (True or False). |
| **Sentence** | The specific linguistic string used to express a proposition. | Language-dependent (English, French, etc.). |
| **Truth Value** | The attribute of being True or False. | Binary in classical logic. |
| **Premise** | A proposition offered as evidence or support in an argument. | Serves as input to logical inference. |

---

## Self-check

> [!question]- Test yourself
> 1. Is the sentence "Close the window!" a proposition? Why or why not?
> 2. What is the difference between an atomic proposition and a compound proposition?

---

## Further reading

- Aristotle, *De Interpretatione* (On Interpretation).
- Gottlob Frege, *Sense and Reference* (1892).
- E.J. Lemmon, *Beginning Logic* (1965), Chapter 1.

---

## Related

- [[02 Validity vs Soundness|Validity vs Soundness]]
- [[03 Truth Tables and Logical Equivalences|Truth Tables]]
- [[05 Modus Ponens|Modus Ponens]]
- [[03 Aristotle|Aristotle]]

<!--nav-->
---
**Reading order (1/28):** [[00 Formal Logic MOC|Section index]] · Next: [[02 Validity vs Soundness|Validity vs Soundness]] →
<!--/nav-->
