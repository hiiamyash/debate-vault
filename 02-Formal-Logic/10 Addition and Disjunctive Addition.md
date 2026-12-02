---
title: "Addition and Disjunctive Addition"
aliases: [Or-Introduction, Valid Inference with Or]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/inference-rules]
level: beginner
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Addition and Disjunctive Addition

> [!summary] In one sentence
> **Addition** (also called *disjunctive addition*) is a valid inference rule that introduces a disjunct into a proposition: if $P$ is true, then $P \lor Q$ is true for any $Q$. It expands a proposition by adding an irrelevant disjunct, which is formally valid but often strategically dubious in debate.

## What it is

### Addition (Disjunctive Addition)

**Addition** is a rule of inference that operates on a single true proposition. The rule states:

> If $P$ is true, then $P \lor Q$ is true, for any proposition $Q$.

In natural deduction notation: $\frac{P}{P \lor Q}$

The symbol $\lor$ is the **disjunction operator** (inclusive OR). The proposition $P \lor Q$ is a **disjunction**, and $P$ and $Q$ are the **disjuncts**.

#### Key features

- $Q$ can be **any proposition**—true, false, irrelevant, contradictory. The rule does not care about the truth value of $Q$; it only requires that $P$ is true.
- The disjunction $P \lor Q$ is **inclusive**: it is true when $P$ is true, when $Q$ is true, or when both are true.
- Addition is **truth-preserving** but **information-adding**: it doesn't lose the truth of $P$, but it adds $Q$ as a disjunct, which may or may not be relevant.

#### Natural language examples

> "It is raining outside." Therefore: "It is raining outside, or the moon is made of green cheese."

> The first claim ($P$: "It is raining") is established. Using addition, we can validly infer $P \lor Q$ where $Q$: "the moon is made of green cheese." The disjunction is true because $P$ is true, regardless of whether $Q$ is true.

> "The affirmative's plan passes the cost-benefit analysis." Therefore: "The affirmative's plan passes the cost-benefit analysis, or the moon is made of green cheese."

> Again, the original claim is conjoined with an absurd disjunct using OR. The resulting statement is logically true (given the first premise), but the second disjunct has no rhetorical value.

### Why Addition is valid (and why it feels wrong)

In everyday language, adding "or the moon is made of green cheese" to a serious claim feels like a trick or a joke. But in formal logic, the inference is airtight:

> **Truth table for $P \lor Q$:**

| $P$ | $Q$ | $P \lor Q$ |
|---|---|---|
| T | T | T |
| T | F | T |
| F | T | F |
| F | F | F |

> Whenever $P$ is true, $P \lor Q$ is true, regardless of $Q$. This makes addition a valid inference rule.

### Addition vs. Other Disjunctive Inferences

Addition is often confused with two other disjunctive inference patterns. Here's how to distinguish them:

| Rule | Form | Valid? | Notes |
|---|---|---|---|
| **Addition** | From $P$, derive $P \lor Q$. | ✅ Valid | $Q$ can be anything. |
| **Simplification** | From $P \land Q$, derive $P$. | ✅ Valid | Requires the conjunction as premise. |
| **Disjunctive Syllogism** | From $P \lor Q$ and $\neg P$, derive $Q$. | ✅ Valid | Requires the disjunction and the negation of one disjunct. |
| **Affirming the Alternative** | From $P \lor Q$ and $P$, derive $Q$. | ❌ Invalid | Fallacy; confusing disjunctive syllogism. |
| **Exclusive OR introduction** | From $P$, derive $P \oplus Q$ (exclusive OR). | ⚠️ Not standard | Requires $Q$ to be false; not a standard rule without additional premises. |

### Why it matters in debate

#### 1. Stretching arguments

The affirmative sometimes uses addition strategically to make a seemingly weak claim appear broader:

> "The plan has one advantage: it reduces costs by 5%." 
> 
> "Therefore, we should adopt the plan, because either it reduces costs by 5%, or the sky is purple."

> This is valid reasoning (addition), but the disjunct "the sky is purple" is absurd and may irritate the judge. Smart debaters don't use obviously false $Q$s; they use $Q$s that are at least *plausible* or *neutral*.

> **Better strategy:** "The plan reduces costs by 5%, or at minimum, it does not increase costs." Here, $Q$ is a weaker but defensible claim, and the disjunction is both valid and rhetorically useful.

#### 2. Negative strategy: exploiting addition

The negative can turn the affirmative's own addition against them:

> **Affirmative:** "Our plan increases funding, or at worst, it does not decrease funding."

> The affirmative has used addition to conjoin their positive claim with a defensive ("at worst, no decrease") claim. The negative can then:

> - **Challenge the "or worst" disjunct:** "They're using addition to sneak in an unverified claim. Show us the evidence that funding doesn't decrease, or withdraw the 'or worst'."
> - **Use disjunctive syllogism:** If the negative proves the "or worst" disjunct is false, then the affirmative's original claim must be true (and vice versa, if the negative proves the affirmative's claim false, the "or worst" must be true).
> - **Attack the conjunction:** "If either disjunct is unsupported, the whole disjunction is weaker than the affirmative's original standalone claim."

#### 3. Extending a case without new evidence

Sometimes the affirmative wants to "extend" an advantage into the final focus without re-developing the full warrant. Addition can superficially increase the number of claims:

> "The plan has these two advantages: (1) it reduces poverty, and (2), by addition, it is either the case that it reduces poverty, or the moon is green cheese."

> This is logically valid but rhetorically transparent. Good judges see through it. Better: the affirmative should re-defend both advantages substantively.

#### 4. Constructing disjunctive arguments

Addition is the gateway to more complex disjunctive reasoning. Once you have $P \lor Q$ via addition, you can:

- Use **disjunctive syllogism** if you later establish $\neg P$ or $\neg Q$.
- Use **constructive dilemma** with multiple conditionals.
- Use **case analysis**: prove $P$ supports your position, and prove $Q$ also supports your position, regardless of which disjunct the judge accepts.

### Common mistakes

- **Using obviously false $Q$s:** Adding "the moon is made of green cheese" or other absurd disjuncts may technically be valid, but it risks looking gimmicky and may trigger judge pushback. Use $Q$s that are at least neutral or weakly supportive.
- **Treating addition as substantive argument:** $P \lor Q$ is not evidence for $Q$. The disjunction only establishes that *at least one* of $P, Q$ is true; it does not support $Q$ specifically.
- **Confusing with disjunctive syllogism:** "We have $P \lor Q$. The judge doesn't accept $P$. Therefore, they must accept $Q$." This is only valid if disjunctive syllogism is explicitly invoked; otherwise it's affirming the alternative (a fallacy).
- **Forgetting inclusivity:** $P \lor Q$ is true when both $P$ and $Q$ are true. Don't assume it requires exactly one to be true (that would be exclusive OR, which is not the default in formal logic).

## Key distinctions

| Concept | Definition | Key Feature |
| :--- | :--- | :--- |
| **Addition** | From $P$, derive $P \lor Q$. | $Q$ can be any proposition; valid but may be strategically weak. |
| **Disjunctive Syllogism** | From $P \lor Q$ and $\neg P$, derive $Q$. | Requires negation of one disjunct; valid pattern. |
| **Affirming the Alternative** | From $P \lor Q$ and $P$, derive $Q$. | ❌ Invalid fallacy; common confusion. |
| **Exclusive OR (XOR)** | $P \oplus Q$ is true when exactly one of $P, Q$ is true. | Not the default; requires explicit stipulation. |

## Example

> [!example] Worked example
> Consider a debate on the motion: *This House Would Subsidize Public Transit.*

> **Affirmative speech excerpt:**
> "Our plan will reduce traffic congestion. Therefore, we should adopt it, because either our plan reduces traffic congestion, or the Swiss experiment with transit reform was successful."

> **Analysis:** The affirmative has established $P$: "Our plan will reduce traffic congestion." Using addition, they've inferred $P \lor Q$ where $Q$: "the Swiss experiment with transit reform was successful." The disjunction is logically valid—since $P$ is true (as asserted), $P \lor Q$ is true regardless of $Q$.

> **Strategic evaluation:** The disjunct $Q$ is irrelevant and potentially ridiculous. A better approach would be: "Either our plan reduces traffic congestion, or at minimum, it does not increase congestion." Here, $Q$ ("it does not increase congestion") is a related claim that the affirmative should defend anyway, making the addition rhetorically legitimate.

> **Negative response in cross-ex:** "You've added 'or the Swiss experiment was successful' to your claim. Is that claim necessary for your advantage, or are you just using addition to avoid having to prove the Swiss point? If it's the latter, we'll just strike the disjunct and evaluate your original claim on its own merits."

> **Alternative negative strategy:** In the 2NR, the negative proves that the Swiss experiment was *not* successful. Now, by disjunctive syllogism, since $P \lor Q$ and $\neg Q$, we can infer $P$. But $P$ is exactly the affirmative's original claim "our plan reduces traffic congestion"—so the negative hasn't actually disproven the advantage; they've just proven one disjunct is false, which means the other must be true. The negative needs a different strategy: attack the evidence for $P$ directly, or argue that the affirmative hasn't met their burden regardless.

## Self-check

> [!question]- Test yourself
> 1. From the premise "The economy is growing," what can you validly infer using addition? Give an example of a $Q$ that would be (a) logically valid but rhetorically weak, and (b) logically valid and rhetorically useful.
> 2. The negative says: "They said 'Our plan reduces crime, or the sky is blue.' Since the sky is not blue (we can prove it), their claim that the plan reduces crime must be false." Explain the error in this reasoning.
> 3. In a round, the affirmative reads a card that says "Economic growth increases by 2%." Later, in summary, they say "We either have 2% growth, or the economy is at least stable." Is this legitimate use of addition? Why or why not?

---

## Further reading

- Irving M. Copi and Carl Cohen, *Introduction to Logic*, Chapter 9 (Rules of Inference: Addition).
- W. V. O. Quine, *Methods of Logic* (on disjunction and inference rules).
- David K. Lewis, "Counterfactuals" (on the logic of 'or').

## Related

- [[09 Conjunction and Simplification|Conjunction and Simplification]]
- [[05 Modus Ponens|Modus Ponens]]
- [[06 Modus Tollens|Modus Tollens]]
- [[08 Disjunctive Syllogism|Disjunctive Syllogism]]
- [[07 Hypothetical Syllogism|Hypothetical Syllogism]]
- [[19 Conditional Proof|Conditional Proof]]
- [[12 Biconditional Introduction and Elimination|Biconditional Introduction and Elimination]]
- [[17 Existential Instantiation and Generalization|Existential Instantiation and Generalization]]
- [[16 Universal Instantiation and Generalization|Universal Instantiation and Generalization]]
- [[22 Dilemmas and False Dilemmas|Dilemmas and False Dilemmas]]

<!--nav-->
---
**Reading order (10/28):** ← Previous: [[09 Conjunction and Simplification|Conjunction and Simplification]] · [[00 Formal Logic MOC|Section index]] · Next: [[11 Constructive Dilemma|Constructive Dilemma]] →
<!--/nav-->
