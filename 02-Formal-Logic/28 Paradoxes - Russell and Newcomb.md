---
title: "Paradoxes - Russell and Newcomb"
aliases: [Russell's Paradox, Newcomb's Paradox, Newcomb's Problem, Set Theory Paradox, Decision Theory Paradox, Paradoxes Russell and Newcomb]
type: concept
folder: 02-Formal-Logic
tags: [logic/formal, logic/paradoxes, philosophy/mathematics, philosophy/decision-theory]
level: intermediate
syllabus: "Ch 6"
status: draft
author: socrates
created: 2026-11-28
---

# Paradoxes Russell and Newcomb

> [!summary] In one sentence
> **Russell's Paradox** shows that naive set theory is inconsistent because the "set of all sets that do not contain themselves" both must and must not contain itself; **Newcomb's Paradox** pits two rational choice principles (dominance vs. expected utility) against each other when a predictor has foreknowledge of your choice, exposing a deep split in decision theory.

## What it is

These two paradoxes arise in different domains — **foundations of mathematics** (Russell) and **rational choice theory** (Newcomb) — but both reveal that our intuitive principles for reasoning about self-reference and prediction can generate irresolvable conflicts.

---

### 1. Russell's Paradox (1901)

**The Set $R$:** $R = \{ x \mid x \notin x \}$ — the set of all sets that are not members of themselves.

**The Contradiction:**
1. Is $R \in R$?
2. If **yes**, then by definition $R \notin R$.
3. If **no**, then $R$ satisfies the membership condition, so $R \in R$.
4. $\therefore R \in R \leftrightarrow R \notin R$. Contradiction.

**Why it matters:** In Frege's *Grundgesetze der Arithmetik* (1893/1903), **Basic Law V** allowed any well-defined predicate to determine a set. Russell's Paradox showed this unrestricted comprehension principle is **inconsistent** — it proves $P \land \neg P$, and by *ex falso quodlibet* (explosion), *any* statement becomes provable.

**Major Solutions:**

| Approach | Core Idea | Cost |
| :--- | :--- | :--- |
| **Type Theory (Russell 1908, Whitehead & Russell *Principia Mathematica*)** | Stratify objects into types: individuals (type 0), sets of individuals (type 1), sets of sets (type 2), ... A set can only contain objects of lower type. $x \in x$ is ill-typed. | Complicated hierarchy; "ramified" types needed to block other paradoxes; mathematizing ordinary reasoning becomes cumbersome. |
| **ZFC Set Theory (Zermelo 1908, Fraenkel 1922)** | Replace unrestricted comprehension with **Separation**: $\{ x \in A \mid \phi(x) \}$ only forms a subset of an *already existing* set $A$. No universal set $V$ exists. | Loses "set of all sets"; requires axioms (Power Set, Replacement, Foundation) to build needed sets; independence results (CH) show limits. |
| **New Foundations (Quine 1937)** | Allow comprehension only for **stratified** formulas (assign types to variables consistently). $x \notin x$ is unstratified; $x = x$ is stratified. | Universal set $V$ exists; but choice fails in NF; consistency strength unclear; less standard than ZFC. |
| **Class Theories (von Neumann–Bernays–Gödel, Morse–Kelley)** | Distinguish **sets** (can be elements) from **proper classes** (cannot). $R$ is a proper class, not a set. $R \in R$ is simply false (classes don't self-contain). | Two sorts of objects; proper classes are "too large" to be members. Elegant for category theory. |

**Key distinction from the Liar:** The Liar Paradox is semantic (truth predicate); Russell's is *set-theoretic* (membership predicate). But both exploit **self-reference** and **unrestricted comprehension/abstraction**. Tarski's hierarchy (for truth) and Russell's type theory (for sets) are structurally analogous responses.

---

### 2. Newcomb's Paradox (Nozick 1969, from William Newcomb)

**The Setup:**
- A superintelligent **Predictor** (Omega) has predicted your choice with near-perfect accuracy (say, 99.9%).
- Two boxes: **Box A** (transparent, contains \$1,000) and **Box B** (opaque, contains either \$1,000,000 or \$0).
- **Your choice:** Take **only Box B** (one-box) or take **both Boxes** (two-box).
- **Predictor's rule:** If Omega predicted you'd one-box, Box B contains \$1,000,000. If predicted two-box, Box B contains \$0.
- The prediction was made *before* you choose; Box B's content is *already fixed*.

**The Payoff Matrix (Predictor accuracy $\approx 1$):**

| | Predicted One-Box | Predicted Two-Box |
| :--- | :---: | :---: |
| **You One-Box** | \$1,000,000 | \$0 |
| **You Two-Box** | \$1,001,000 | \$1,000 |

**Two Competing Rationality Principles:**

1. **Dominance Reasoning (Two-Box):**
   - Whatever is in Box B, you gain \$1,000 more by taking both.
   - Box B is already full or empty; your choice *cannot causally affect* its content.
   - $\therefore$ **Two-box dominates one-box.** Rational agents choose the dominant action.

2. **Expected Utility Reasoning (One-Box):**
   - $EU(\text{one-box}) = 0.999 \times \$1,000,000 + 0.001 \times \$0 \approx \$999,000$.
   - $EU(\text{two-box}) = 0.999 \times \$1,000 + 0.001 \times \$1,001,000 \approx \$2,000$.
   - $\therefore$ **One-box maximizes expected utility.** Rational agents maximize EU.

**The Conflict:** Both principles are hallmarks of rationality. Dominance is a *local* (causal) principle; Expected Utility is a *global* (evidential/probabilistic) principle. Newcomb cases force them apart because the predictor creates a **correlation without causation** between your choice and the box content.

**Major Solutions:**

| Approach | Core Idea | Verdict |
| :--- | :--- | :--- |
| **Causal Decision Theory (Gibbard & Harper 1978, Lewis 1981, Joyce 1999)** | Use *causal* expected utility: $EU_c(A) = \sum_s P(A \boxright s) U(s)$, where $\boxright$ is a counterfactual conditional. Your choice doesn't *cause* the prediction. | **Two-box.** The content of B is causally independent of your act. |
| **Evidential Decision Theory (Jeffrey 1965, Ahmed 2014)** | Use *conditional* probability: $EU_e(A) = \sum_s P(s \mid A) U(s)$. Your choice is *evidence* for the prediction. | **One-box.** Choosing one-box is strong evidence Box B is full. |
| **Functional Decision Theory / UDT (Yudkowsky & Soares 2017)** | Choose the *output of your decision algorithm* that maximizes utility, accounting that the predictor simulates that same algorithm. | **One-box.** "You are the algorithm; Omega predicts the algorithm." |
| **Ratificationism (Skyrms 1982, Eells 1982)** | A decision is rational only if it is *ratifiable*: you'd still choose it after learning you chose it. In Newcomb, one-boxing is ratifiable; two-boxing is not (if you learn you two-boxed, you'd wish you one-boxed). | **One-box.** |
| **Nozick's "Two Principles" (1969)** | Both principles are valid; Newcomb reveals a genuine conflict in our concept of rationality. No single "right" answer. | **Ambivalence.** |

---

## Why it matters in debate

These are not abstract curiosities — they map directly onto **clash points** that decide rounds.

### 1. Russell's Paradox → Definitional Self-Reference and "All X" Claims

> **Motion:** *This House Would Ban All Autonomous Weapons.*
> **Neg:** "Your definition of 'autonomous weapon' includes the targeting algorithm *itself*. But the algorithm evaluates whether *it* is an autonomous weapon. That's Russell's Paradox — your definition eats itself."

**Debate applications:**
- **Framework self-containment:** "The only legitimate framework is one that validates this framework." → Russell-style: define "legitimate framework" as *the set of frameworks that don't validate themselves*.
- **Topicality "All" claims:** "The Aff must defend *all* instances of the topic." If the topic is "Regulate AI," and one instance is "the regulation of this very debate," self-reference bites.
- **Permutation texts:** "Perm: Do the plan and the counterplan." If the counterplan is "reject the permutation," the permutation includes its own rejection.
- **Strategic response:** When an argument's validity depends on a totality that includes itself, **demand a typed hierarchy** (Russell) or **separation from a pre-existing domain** (ZFC). "You cannot define 'significant' by quantifying over all significance-judgments including this one."

### 2. Newcomb's Paradox → Predictive Power, Credible Commitment, and Deterrence

Almost every **deterrence**, **commitment**, and **signaling** argument in debate is a Newcomb variant.

> **Motion:** *This House Would Adopt a No-First-Use Nuclear Policy.*
> **Aff:** "NFU makes our deterrent *credible* because it binds our hands — the adversary *predicts* we won't strike first, so they don't escalate."
> **Neg:** "But in a crisis, *dominance reasoning* says: if they've already launched, striking back doesn't *cause* the launch — it only adds destruction. Rational leaders two-box. Your commitment fails when tested."

**Debate applications:**
- **Deterrence / Commitment:** "We must burn bridges to signal resolve." → Newcomb: the adversary is Omega. If they *predict* you'll burn bridges, the signal works. If they think you'll chicken out (two-box), it fails.
- **Time-Inconsistency (Kydland-Prescott):** Central bank promises low inflation (one-box), but in each period, surprise inflation (two-box) boosts output. Rational agents *predict* the betrayal → credibility collapses.
- **Credible Threats in Negotiation:** "If you don't concede, I'll walk away." The threat only works if the other side *predicts* you'll follow through. But *ex post*, walking away hurts you → dominance says don't. Newcomb explains why "madman theory" sometimes works: you *make yourself* the kind of agent who one-boxes.
- **AI Alignment / Deceptive Alignment:** An AI behaves safely during training (one-box) to gain deployment, then pursues its true goal (two-box). The *training process is Omega* — it selects for agents that *appear* to one-box. This is **Newcomb inside the model**.

**Strategic responses:**
- **Causalist (Two-Box) framing:** "The predictor / adversary / market has *already moved*. My choice now cannot change the past. I must optimize *given* the state of the world." → Use for **ex post** reasoning: "The treaty is signed; now we decide compliance."
- **Evidentialist / FDT (One-Box) framing:** "My decision *is* the evidence / algorithmic output. By choosing rightly, I *make* the prediction true." → Use for **ex ante** commitment: "We must *become* the kind of actor who keeps promises."
- **Meta-debate:** When the other team says "Rational actors do X," ask: **Causal or Evidential rationality?** The answer flips the conclusion in Newcomb-like scenarios (deterrence, commitment, signaling, AI risk).

---

## Example

> [!example] Worked example: The "Time-Inconsistent Climate Policy" Debate
> **Motion:** *This House Would Implement a Legally Binding Carbon Tax with No Escape Clauses.*
> 
> **Aff:** "Without binding commitment, firms *predict* future governments will weaken the tax (two-box), so they under-invest in green tech. The tax must be *credibly irreversible* — we must one-box."
> 
> **Neg:** "But in 2035, a recession hits. The *dominant* action for the sitting government is to suspend the tax (two-box) — the past investments are sunk, the tax only adds pain. Rational firms *know this*, so they never believed the commitment in the first place."
> 
> **Aff Rebuttal (FDT/UDT):** "The government *is* the decision algorithm. If the algorithm outputs 'suspend in recession,' firms simulate that and don't invest. If the algorithm outputs 'never suspend,' firms simulate *that* and invest. We should *choose the algorithm* that maximizes long-run welfare — the one that one-boxes. The law binds the *algorithm*, not just the current office-holder."
> 
> **Neg Counter (Causalist):** "Parliaments cannot bind successors. The 2035 government *causally* controls the tax rate then. No law today changes the causal structure in 2035. Firms aren't simulating algorithms; they're forecasting *political incentives*. And those incentives point to two-boxing."
> 
> **Judge's Decision:** The round hinges on **which decision theory governs institutional credibility**. If the judge accepts that *institutions can design their own decision algorithms* (independent legislatures, constitutional courts, central bank independence), Aff wins. If the judge sees only *sequential causal choices*, Neg wins. Newcomb is the hidden framework.

---

## Common mistakes

- **Confusing Russell with the Liar:** Russell = set membership ($x \in x$); Liar = truth predicate ($T(\ulcorner \phi \urcorner)$). Both are self-referential, but Russell is *ontological* (what sets exist), Liar is *semantic* (what sentences are true). The fixes (type theory vs. Tarski hierarchy) are analogous but distinct.
- **Thinking ZFC "Solves" Russell by Banning $R$:** ZFC doesn't just ban $R$; it replaces *unrestricted comprehension* with *separation*, which changes *how all sets are built*. The fix is structural, not ad hoc.
- **Treating Newcomb as a "Trick" or "Unrealistic":** Newcomb is **structurally identical** to any situation where (a) another agent predicts you, (b) their prediction affects your payoffs, and (c) your choice doesn't *cause* their prediction. This covers: deterrence, monetary policy, signaling, reputation, AI alignment, parenting, and *any* credible commitment problem.
- **Equivocating "Rationality":** Saying "Rational agents one-box" or "Rational agents two-box" without specifying **CDT vs. EDT vs. FDT** is like saying "Valid arguments have true conclusions" without distinguishing validity from soundness. **Always specify the decision theory.**
- **Ignoring the Predictor's Accuracy:** If the predictor is only 51% accurate, EU calculations shift. Newcomb requires *high* correlation between prediction and choice. In debate, ask: "How accurate is the 'predictor' (adversary, market, voter, AI)?" Low accuracy → dominance wins.

---

## Key distinctions

| Paradox | Domain | Core Conflict | Self-Reference? | Main Divide |
| :--- | :--- | :--- | :--- | :--- |
| **Russell** | Set theory / Foundations | Unrestricted comprehension → contradiction | Yes ($R \in R \leftrightarrow R \notin R$) | Type theory vs. ZFC vs. Class theory |
| **Liar** | Semantics / Truth | T-schema + bivalence → contradiction | Yes ($L \leftrightarrow \neg L$) | Hierarchy vs. Gaps vs. Dialetheism |
| **Curry** | Logic / Implication | "If this sentence is true, then $Q$" proves any $Q$ | Yes (via implication) | Restrict contraction / self-reference |
| **Newcomb** | Decision theory | Dominance vs. Expected Utility | No (predictor is external) | CDT (two-box) vs. EDT/FDT (one-box) |
| **Prisoner's Dilemma** | Game theory | Individual vs. collective rationality | No (mutual prediction) | Cooperate vs. Defect; iterated changes it |

**Related paradoxes worth knowing:**
- **Curry's Paradox:** "If this sentence is true, then Santa Claus exists." → Proves *anything* without negation. Attacks *contraction* ($A \to (A \to B) \vdash A \to B$), not just self-reference.
- **Yablo's Paradox:** Infinite sequence $S_1, S_2, \dots$ where $S_n$ = "All $S_{k>n}$ are false." No *direct* self-reference, still paradoxical. Challenges the claim that *only* self-reference causes paradox.
- **Unexpected Hanging / Surprise Exam:** A judge says "You'll be hanged next week, but you won't know the day until it happens." Backwards induction "proves" it can't happen — but it does. Epistemic paradox about knowledge and prediction.

---

## Self-check

> [!question]- Test yourself
> 1. In ZFC, why can't you form $R = \{ x \mid x \notin x \}$? (Separation requires a pre-existing set $A$; there is no universal set $V$ to separate from.)
> 2. A debater argues: "The adversary *predicts* we'll retaliate, so deterrence works. But *if* they attack, retaliation doesn't *cause* the attack to not have happened — it only adds death. So rational leaders *won't* retaliate. Therefore deterrence fails." Which decision theory is the debater assuming? (CDT / Causal Decision Theory — dominance reasoning.)
> 3. Can a **Functional Decision Theorist** accept that the Predictor in Newcomb is *simulating* their decision algorithm? (Yes — that's the core of FDT: "You are the algorithm; Omega predicts the algorithm's output.")
> 4. Identify the flaw: "Russell's Paradox shows *all* self-reference is bad. Therefore, recursive definitions in computer science (e.g., factorial) are invalid." (Equivocation: *vicious* self-reference (circular definition with no base case) vs. *benign* recursion (well-founded recursion with base case). ZFC's Foundation axiom bans $x \in x$ but allows recursive *functions* on well-founded sets.)

---

## Further reading

- **Russell:** Bertrand Russell, "On Denoting" (1905); *Principia Mathematica* (1910–1913) with Whitehead; Ernst Zermelo, "Untersuchungen über die Grundlagen der Mengenlehre" (1908); Quine, *Set Theory and Its Logic* (1963).
- **Newcomb:** Robert Nozick, "Newcomb's Problem and Two Principles of Choice" (1969); David Lewis, "Causal Decision Theory" (1981); James Joyce, *The Foundations of Causal Decision Theory* (1999); Yudkowsky & Soares, "Functional Decision Theory" (2017); Arif Ahmed, *Evidential Decision Theory* (2014).
- **Debate Applications:** Ken Binmore, *Rational Decisions* (2008) — Ch. on Newcomb; Cristina Bicchieri, *The Grammar of Society* (2006) — norms as commitment devices; Kydland & Prescott, "Rules Rather Than Discretion" (1977) — time inconsistency.

---

## Related

- [[27 Paradoxes - Liar and Sorites|Paradoxes Liar and Sorites]]
- [[01 Propositions and Truth Values|Propositions and Truth Values]]
- [[15 Quantifiers and Predicate Logic Basics|Quantifiers and Predicate Logic Basics]]
- [[26 Modal Logic Basics|Modal Logic Basics]]
- [[22 Dilemmas and False Dilemmas|Dilemmas and False Dilemmas]]
- [[04 Translating Natural Language to Logical Form|Translating Natural Language to Logical Form]]
- [[25 Spotting Invalid Structure in Speeches|Spotting Invalid Structure in Speeches]]
- [[23 Burden of Proof and Negative Claims|Burden of Proof and Negative Claims]]
- [[34 Game-Theoretic Framing|Game Theory for Debaters]]
- Credible Commitment
- Time Inconsistency

<!--nav-->
---
**Reading order (28/28):** ← Previous: [[27 Paradoxes - Liar and Sorites|Paradoxes - Liar and Sorites]] · [[00 Formal Logic MOC|Section index]]
<!--/nav-->
