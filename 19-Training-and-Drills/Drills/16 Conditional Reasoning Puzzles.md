---
title: "Conditional Reasoning Puzzles"
aliases: [Logic Games, Conditional Drills]
type: drill
folder: 19-Training-and-Drills/Drills
tags: [debate/drill, drill/logic, drill/solo]
level: intermediate
mode: solo
time: "12 min"
skill: ["Formal Logic", "Conditional Reasoning", "Inference"]
syllabus: "App B"
status: draft
author: quintilian
created: 2026-11-28
---

# Conditional Reasoning Puzzles

> [!info] At a glance
> **Skill trained:** Formal Logic, Inference · **Mode:** Solo · **Time:** 12 min · **Level:** Intermediate

## Goal
To build fluency with conditional (if-then) reasoning, the backbone of causal arguments, policy mechanisms, and framework debates. Mastery prevents the converse/inverse errors that plague even experienced debaters.

## Setup
- A set of conditional logic puzzles (see examples below or use LSAT-style logic games).
- Paper for diagramming.
- Knowledge of the four conditional forms and their validity:
  - **Modus Ponens (Valid):** If P → Q. P. ∴ Q.
  - **Modus Tollens (Valid):** If P → Q. Not Q. ∴ Not P.
  - **Affirming the Consequent (Invalid):** If P → Q. Q. ∴ P.
  - **Denying the Antecedent (Invalid):** If P → Q. Not P. ∴ Not Q.

## Steps
1. **Translate to logical form:** Convert each puzzle rule into "If P then Q" notation.
2. **Diagram:** Use arrows (P → Q) and contrapositives (¬Q → ¬P).
3. **Chain conditionals:** Link rules where the consequent of one matches the antecedent of another (A → B, B → C ∴ A → C).
4. **Make deductions:** Identify what *must* be true, what *could* be true, what *cannot* be true.
5. **Answer questions:** Apply deductions to specific scenarios.
6. **Verify:** Check each answer against your diagram.

## Practice Puzzles

### Puzzle 1: Policy Conditions
> "If the carbon tax passes, emissions will fall. If emissions fall, air quality improves. The carbon tax will not pass unless the opposition supports it. The opposition supports it only if the revenue is redistributed."
**Diagram:**
- CT → E
- E → AQ
- ¬OS → ¬CT (contrapositive: CT → OS)
- ¬RR → ¬OS (contrapositive: OS → RR)
**Chain:** CT → OS → RR; CT → E → AQ

### Puzzle 2: Framework Conditions
> "If utilitarianism is the correct framework, we must maximize wellbeing. If we must maximize wellbeing, we should adopt the policy. If deontology is the correct framework, we must respect rights. The policy violates rights. Exactly one framework is correct."
**Diagram:**
- U → MW
- MW → AP
- D → RR
- AP → ¬RR (policy adoption violates rights)
- U XOR D
**Deduction:** If U → AP → ¬RR. But D → RR. Since exactly one framework, U leads to contradiction if D is possible. Test consistency.

### Puzzle 3: Causal Chain
> "If regulation increases, compliance costs rise. If compliance costs rise, small firms exit. If small firms exit, market concentration increases. Regulation will not increase unless public pressure mounts. Public pressure mounts only if a scandal occurs."
**Diagram:**
- R → CC
- CC → SFE
- SFE → MC
- ¬PP → ¬R (R → PP)
- ¬S → ¬PP (PP → S)
**Chain:** S → PP → R → CC → SFE → MC

## Variations (easier / harder)
- **Easier:** Pure Modus Ponens/Tollens drills — 10 rapid-fire valid/invalid identification.
- **Easier:** Use only 2-3 rules per puzzle.
- **Harder:** Add biconditionals (P ↔ Q), "unless" translations, and numerical constraints.
- **Harder:** Time-pressure: 5 puzzles in 10 minutes (LSAT pace).
- **Harder:** Create your own puzzle encoding a real debate motion's mechanism.

## Scoring / self-assessment
- **Translation accuracy (1-5):** Correct "unless," "only if," "if and only if" conversions.
- **Contrapositive discipline (1-5):** Did you automatically write the contrapositive for every rule?
- **Chain completeness (1-5):** Did you find all transitive links?
- **Error avoidance (1-5):** Zero converse/inverse errors in deductions.

## Common mistakes
- **Mis-translating "unless":** "Unless P, Q" = "If not P, then Q" (¬P → Q), NOT "If P, then not Q."
- **Mis-translating "only if":** "P only if Q" = "If P, then Q" (P → Q), NOT "If Q, then P."
- **Forgetting the contrapositive:** Every conditional rule gives you two valid inferences; missing half.
- **Illicit chaining:** Linking A → B and C → B (shared consequent) as if they connect.

## Related
- [[19 Conditional Proof|Conditional Proof]]
- [[05 Modus Ponens|Modus Ponens]]
- [[06 Modus Tollens|Modus Tollens]]
- [[21 Converse and Inverse Errors|Converse and Inverse Errors]]
- [[00 Formal Logic MOC|Formal Logic]]
- [[42 False Cause|Causal Arguments]]
- Mechanism (Policy Debate)

<!--nav-->
---
**Reading order (16/53):** ← Previous: [[15 Drill Library|Drill Library]] · [[00 Training and Drills MOC|Section index]] · Next: [[17 Syllogism Builder|Syllogism Builder]] →
<!--/nav-->
