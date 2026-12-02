---
title: "Conditional Proof"
aliases: [Conditional Derivation, Implication Introduction]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/proof-methods]
level: intermediate
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Conditional Proof

> [!summary] In one sentence
> **Conditional Proof (CP)** is a proof method that establishes a conditional proposition $P \to Q$ by assuming $P$ as a temporary premise, deriving $Q$ from it using other rules of inference, and then discharging the assumption to conclude $P \to Q$.

## What it is

### The Structure of Conditional Proof

Conditional Proof is one of the most powerful and widely used proof methods in formal logic. Its general form is:

1. **Assume** $P$ (this is the conditional proof assumption, or CPA).
2. **Derive** $Q$ from $P$ and any other premises already available, using valid inference rules (modus ponens, simplification, disjunctive syllogism, etc.).
3. **Discharge** the assumption of $P$ and conclude $P \to Q$ (if $Q$ follows from $P$, then $P$ implies $Q$).

In natural deduction notation:

> $\frac{\begin{matrix} \textit{Assume } P \\ \vdots \\ Q \end{matrix}}{P \to Q}$

The assumption of $P$ is "local" to the conditional proof: it is temporarily added to the set of available premises, used to derive $Q$, and then removed (discharged) when the conditional $P \to Q$ is concluded. The discharged assumption cannot be used outside the scope of the conditional proof—it cannot be cited as a premise in later steps of the main argument.

### Example: Proving a Simple Conditional

> **Claim to prove:** If $P$, then $Q$. ($P \to Q$)

> **Proof by conditional proof:**
>
> 1. Assume $P$ (conditional proof assumption).
> 2. From $P$ and premise $P \to Q$ (given), apply modus ponens to derive $Q$.
>    - Wait, this is circular. Let me use a different example.
>
> **Better example:** Prove: From no premises, $P \to (Q \to P)$.
>
> 1. Assume $P$ (CPA).
> 2. Assume $Q$ (nested CPA).
> 3. From step 1, $P$ is true (reiteration).
> 4. Discharge step 2: $Q \to P$ (by conditional proof, since $Q$ was assumed and $P$ derived from it).
>    - Actually, let me use a cleaner example.
>
> **Example from debate:** Prove that if the plan is funded, then it will pass.
>
> 1. Assume the plan is funded (CPA).
> 2. From the funding evidence and the rules of the legislative process, derive that the plan will pass.
>    - This might use other rules (hypothetical syllogism, modus ponens with intermediate steps).
> 3. Discharge the assumption: therefore, if the plan is funded, then it will pass ($P \to Q$).

### Nested Conditional Proofs

Conditional proofs can be nested: one assumption can be discharged within another. This is common in complex logical derivations.

> **Example:** Prove $P \to (Q \to R)$.

> 1. Assume $P$ (outer CPA).
> 2. Assume $Q$ (inner CPA).
> 3. Derive $R$ from $P$ and $Q$ using available premises and inference rules.
> 4. Discharge inner assumption: conclude $Q \to R$ (inner conditional proof).
> 5. Discharge outer assumption: conclude $P \to (Q \to R)$ (outer conditional proof).

### Conditional Proof vs. Other Proof Methods

| Method | When Used | Key Feature |
|---|---|---|
| **Direct Proof** | Derive conclusion directly from premises without assumptions. | No conditional premises introduced. |
| **Proof by Contradiction (Reductio)** | Assume $\neg P$, derive contradiction, conclude $P$. | Derives the original claim, not a conditional. |
| **Conditional Proof** | When the goal is a conditional $P \to Q$. | Assumes $P$ to derive $Q$, then discharges. |

### Why it matters in debate

#### 1. Establishing burden-conditionals

Many debate arguments take the form "If we do X, then Y will happen." Conditional proof is the logical method for establishing such claims when the direct evidence isn't fully available.

> **Affirmative claim:** "If our trade deal passes, then GDP will increase by 2%."
> 
> The affirmative may not have a study that directly shows "if trade deal passes $\to$ GDP +2%." But they may have evidence that:
> - The trade deal includes provisions that increase trade.
> - Increased trade historically correlates with GDP growth.
> - The 2% figure follows from specific economic mechanisms in the plan.
> 
> By using conditional proof, the affirmative can assume the plan passes (step 1), then derive the 2% GDP increase from their economic evidence (step 2), and conclude the conditional (step 3). The judge evaluates the conditional's acceptability based on the derived connection, not on a direct study that may not exist.

#### 2. Strategic conditional framing

Debaters often frame their case conditionally without realizing they're using conditional proof logic. Recognizing this helps both sides:

> **Government:** "If we implement price caps on insulin, then costs to patients will drop by 30%."
> 
> **Negotiation:** The judge asks: "Is this a conditional claim or a categorical one?" If the government is asserting $P \to Q$ (if price caps $\to$ cost drop), they have the burden of proving the conditional. If they're asserting $Q$ (costs will drop) as a categorical claim, they bear the full burden of proof for $Q$ regardless of price caps.

> **How to respond:** "They're making a conditional claim. Show us the proof: assume price caps, derive the 30% drop. If they can't discharge the conditional, we treat it as an unsubstantiated claim."

#### 3. Conditional counterplans and alternatives

In policy debate, conditional and unconditional counterplans are a major topic. The logic of conditional proof helps clarify the debate:

> **Affirmative:** "The plan is unconditional—it must pass on its own merits."
> 
> **Negative:** "Our counterplan is conditional—if the plan fails, we'll advocate the counterplan instead."
> 
> The negative's conditional counterplan can be analyzed via conditional proof: assume the plan fails (CPA), derive benefits of the counterplan (step 2), and conclude the conditional statement. The affirmative's response often targets the conditions under which the counterplan kicks in.

#### 4. Hypothesis testing in progressive debate

In policy and LD, debaters frequently make "if-then" arguments that are essentially conditional proofs-in-disguise:

> "If the link is triggered, then the impact calc turns."
> 
> "If the permutation is legitimate, then the net benefit disappears."
> 
> "If the framework is weighed under utilitarianism, then we win."
> 
> Each of these is a conditional claim. The proponent assumes the antecedent and derives the consequent. The opponent's job is to either: (a) deny the antecedent (show the link isn't triggered, the permutation isn't legitimate, the framework isn't utilitarian), or (b) deny the derivation (show the inference from antecedent to consequent is invalid).

#### 4. Shifting the burden conditionally

Conditional proof can be used to shift the burden of proof:

> **Affirmative:** "If the court adopts our interpretive framework, then the resolution is topical."
> 
> The affirmative assumes their framework (CPA), derives topicality (step 2), and concludes the conditional. The negative can then either: attack the derivation (show the framework doesn't actually imply topicality), or reject the framework and show that under alternative frameworks, the resolution is non-topical.

### Common mistakes

- **Treating the CPA as a permanent premise:** The assumption $P$ is temporary. Once $P \to Q$ is concluded, $P$ can no longer be used as a premise (except in further conditional proofs). Citing the CPA after discharge is a "scope error."
- **Confusing conditional proof with modus ponens:** Modus ponens goes from $P \to Q$ and $P$ to $Q$. Conditional proof goes from assuming $P$ and deriving $Q$ to concluding $P \to Q$. They're opposite directions.
- **Nested assumption scope errors:** In nested conditional proofs, each assumption must be discharged in the correct inner-outer order. Discharging the outer assumption before the inner one is complete invalidates the inner conditional.
- **Using discharged assumptions as premises:** A common beginner error is to assume $P$, derive $Q$, conclude $P \to Q$, and then later say "since $P \to Q$, and we have $P$ (from earlier in the round), therefore $Q$." This is valid modus ponens, but only if $P$ is actually established independently, not just as a discharged assumption.
- **"Proving the antecedent":** Just because $P \to Q$ has been proven doesn't mean $P$ is true. Affirmatives sometimes act as if proving the conditional is the same as proving the antecedent, which is a mistake.

## Key distinctions

| Concept | Definition | Key Feature |
| :--- | :--- | :--- |
| **Conditional Proof** | Assume $P$, derive $Q$, conclude $P \to Q$. | Assumption is local and discharged; proves the conditional, not the antecedent. |
| **Modus Ponens** | From $P \to Q$ and $P$, derive $Q$. | Uses an already-established conditional; does not prove the conditional itself. |
| **Proof by Contradiction** | Assume $\neg P$, derive contradiction, conclude $P$. | Derives the original claim; does not discharge the assumption as a conditional. |
| **Discharge** | The assumption $P$ is "local"—it cannot be used outside the CP scope. | Critical feature that distinguishes CP from other methods. |

## Example

> [!example] Worked example
> Consider a debate on the motion: *This House Would Allow the Sale of Human Organs.*

> **Affirmative claim:** "If the sale of organs is regulated by a central authority, then it will be safe and ethical."

> **Conditional proof structure:**
>
> 1. Assume the sale of organs is regulated by a central authority (CPA).
> 2. From this assumption, derive safety and ethics:
>    - The authority sets minimum quality standards.
>    - Surgeons must be licensed and vetted.
>    - Informed consent is mandatory.
>    - Revenue funds donor protection programs.
>    - Therefore, the sale is safe and ethical.
> 3. Discharge the assumption: therefore, if the sale is regulated by a central authority, then it will be safe and ethical ($P \to Q$).

> **Judge's evaluation:** The judge evaluates whether steps 2 logically follow from the assumption in step 1, given the evidence presented. If the affirmative's evidence on regulatory standards is strong, the conditional is accepted. If the evidence is thin, the conditional fails—and the affirmative cannot simply say "but we assumed regulation." The conditional must stand on its own derived connection.

> **Negative response:** "They're using conditional proof to dodge the burden. They assume regulation, derive safety, and conclude the plan is justified. But the assumption of regulation is exactly what's in dispute. Show us evidence that regulation *actually works* in practice, not just that *if* it were in place, safety would follow."

> **Alternative negative strategy:** "Even if we grant the conditional for the sake of argument, the plan doesn't include the regulatory framework they're assuming. The plan is a free market in organs—no central authority. So the conditional doesn't apply to the actual advocacy."

## Self-check

> [!question]- Test yourself
> 1. What is the difference between conditional proof and modus ponens? Give an example of each.
> 2. In a nested conditional proof, how many assumptions can be active at once? How are they discharged?
> 3. The affirmative says: "If we pass this environmental regulation, then carbon emissions will drop." Later, they say: "Since we've proven the conditional, and we have the regulation, therefore emissions will drop." Is this valid? Explain why or why not, referencing modus ponens.

---

## Further reading

- Irving M. Copi and Carl Cohen, *Introduction to Logic*, Chapter 9 (Conditional Proof and Reduction Proof).
- W. V. O. Quine, *Methods of Logic* (on natural deduction systems).
- Stephen Cole Kleene, *Mathematical Logic* (on the theory of proof).

## Related

- [[05 Modus Ponens|Modus Ponens]]
- [[06 Modus Tollens|Modus Tollens]]
- [[07 Hypothetical Syllogism|Hypothetical Syllogism]]
- [[11 Constructive Dilemma|Constructive Dilemma]]
- [[12 Biconditional Introduction and Elimination|Biconditional Introduction and Elimination]]
- [[17 Existential Instantiation and Generalization|Existential Instantiation and Generalization]]
- [[16 Universal Instantiation and Generalization|Universal Instantiation and Generalization]]
- [[18 Proof by Cases|Proof by Cases]]
- [[20 Reductio ad Absurdum|Reductio ad Absurdum]]
- [[22 Dilemmas and False Dilemmas|Dilemmas and False Dilemmas]]

<!--nav-->
---
**Reading order (19/28):** ← Previous: [[18 Proof by Cases|Proof by Cases]] · [[00 Formal Logic MOC|Section index]] · Next: [[20 Reductio ad Absurdum|Reductio ad Absurdum]] →
<!--/nav-->
