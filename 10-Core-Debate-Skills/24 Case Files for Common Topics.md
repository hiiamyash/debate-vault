---
title: "Case Files for Common Topics"
aliases: [Argument Banks, Topic Libraries]
type: skill
folder: 10-Core-Debate-Skills
tags: [debate/skill, debate/research, level/intermediate]
level: intermediate
syllabus: "Ch 17"
status: draft
author: cicero
created: 2026-11-28
---

# Case Files for Common Topics

> [!summary] In one sentence
> Pre-built argument banks for frequently debated topics let you go beyond generic arguments and cite discipline-specific evidence on the spot.

## What it is

A **case file** (or **argument bank**) is a curated collection of arguments, evidence, and counter-evidence for a specific, frequently debated topic—ready to drop into any election cycle motion. Topics like "economy," "healthcare," "climate," "technology," and "education" recur every season. Building your personal case files transforms "I need to argue something about AI" into "Here are three unique, evidence-backed arguments about AI alignment risk."

### Why case files beat "general arguments"

| General approach | Case file approach |
|------------------|---------------------|
| "Tech will cause job loss" (generic claim) | "Generative AI will automate 30% of knowledge work by 2030 (McKinsey 2023)" |
| Cites the 2013 Frey & Osborne "robots" paper | Cites 2023–2024 empirical studies on LLM capabilities |
| Opposition can dispute the concept | Opposition must attack the specific evidence or counter each claim |
| Requires real-time research | Ready in 30 seconds |

### Core topics to build (and why)

| Topic | Why it recurs | Key arguments (top 2–3 per side) |
|-------|-----------------|----------------------------------|
| **Economy** | "THW raise minimum wage," "TH tax wealth," "TH regulation of markets" | (Prop) Efficiency gains, poverty reduction, equality; (Opp) job loss, inflation, capital flight |
| **Healthcare** | "THW universal healthcare," "TH allow private insurance," "TH regulate pharma" | (Prop) Access, cost control, preventive care; (Opp) wait times, quality decline, tax burden |
| **Education** | "THW school funding," "TH charter schools," "TH standardize curriculum" | (Prop) Quality, equity, lifelong skills; (Opp) local control, innovation, cultural value |
| **Environment / Climate** | "THW carbon tax," "TH nuclear energy," "TH ban fracking" | (Prop) Mitigation, innovation, co-benefits; (Opp) feasibility, fairness, alternatives |
| **Technology / AI** | "THW regulate AI," "THW ban surveillance," "THW open-source algorithms" | (Prop) Risk, equity, rights; (Opp) innovation, competitiveness, regulation ineffectiveness |
| **Foreign Policy** | "THW intervene," "THW alliance," "THW reduce military spending" | (Prop) Moral duty, stability, security; (Opp) sovereignty, blowback, opportunity cost |
| **Justice / Rights** | "THW punish X," "THW legalize Y," "THW grant asylum" | (Prop) Justice, safety, international law; (Opp) pragmatism, sovereignty, unintended consequences |

### Structure of a topic case file

```
topics/economy/
├── index.md                    # One-pager: strongest arguments, evidence links
├── prop/
│   ├── labor-market-effects.md # Min wage, job creation, automation
│   ├── inequality.md           # Gini coefficient, wealth distribution
│   └── fiscal-policy.md        # Tax incidence, multiplier effects
├── opp/
│   ├── employment-risk.md      # Job loss, reduced hours, hirings drops
│   ├── inflation.md            # Demand-pull, cost-push scenarios
│   └── capital-flight.md       # Offshoring, tax competition
├── counter-evidence/
│   ├── minimum-wage-meta.pdf # Card 1: Dube et al. 2022
│   └── corporate-tax-mobility.pdf
└── cross-links/
    ├── inequality.md → justice/equality
    └── labor-market-effects.md → climate/just-transition
```

### How to build a case file (for one topic)

1. **Brainstorm arguments** — Write 5–7 on each side for the topic. Use `topic-analysis-checklist` for structure.
2. **Literature sweep** — Run Scholar searches for each argument. Collect top 3 sources per claim.
3. **Cut cards** — Use [[19 Evidence Cards and Tagging|Evidence Cards and Tagging]] standards. Tag `topic::economy arg::labor-market-effects side::prop tier::1`.
4. **Write synthesizers** — One paragraph per argument explaining how the cards connect.
5. **Find counter-evidence** — For each prop claim, find credible opp evidence. Tag `side::opp`.
6. **Add cross-links** — Connect to related topics (e.g., "labor market effects" → "automation" → "climate/just transition").
7. **Tag and review** — Monthly audit for new sources or contradicted evidence.

### Template: Argument note (for any topic)

```markdown
---
title: [Topic] - [Argument Name]
tags: [topic::X, arg::Y, side::Z, tier::1, status::reviewed]
---

# [Topic] - [Argument Name]

## Claim
[One-sentence claim, debater-ready]

## Warrant
[Why the claim is true—mechanism, theory, or causal link]

## Evidence
<quote from card 1 + inline citation> — Source Card Name

<quote from card 2 + inline citation> — Source Card Name

## Impact
[Why this argument wins the debate—unique, significant, irreversible, or outweigh]

## Counter-evidence
- Opp evidence refuting or mitigating: Opp Card Name
- Even-if framing: "Even if X, we still win because Y..."
```

### Pro tips for maintaining case files

- **Build during off-season** — Use slower months to expand and revise files.
- **Use motion banks to identify gaps** — Review [[00 Motion Bank MOC|Motion Bank]] topics; if you have no file for "technology," start one.
- **Share with team** — Google Sheet or Notion database of card links per argument.
- **Archive old elections** — Save round-specific arguments as "2024 Election Economy" for future reference.
- **Color-code by tier** — In Notion/Airtable, make tier 1 cards green, tier 2 yellow, tier 3 red. Visual scan = quick assessment.

## Why it matters in debate

- **Depth over breadth** — Instead of 5 arguments each citing 1 news article, you have 2 arguments each citing 3 peer-reviewed studies.
- **Prep efficiency** — 1 hour building the file saves 10 hours re-researching every new motion.
- **Surprise value** — Opposition expects "standard welfare argument"; you hit them with a 2023 meta-analysis on universal basic income and labor supply they've never seen.
- **Tournament consistency** — Same high-quality evidence every round; judges notice.

## Example

> [!example] Worked example: Building "Health" case file for PF/Parliamentary
> **Argument 1 (Prop):** Universal healthcare improves health outcomes
> - Card A: WHO (2023) analysis of 11 high-income nations — 15% higher life expectancy compared to US
> - Card B: *The Lancet* (2022) — Single-payer systems reduce mortality 4–7% from preventable diseases
> - Card C: Commonwealth Fund (2024) — Universal coverage reduces emergency room use 22%
> 
> **Argument 2 (Opp):** Universal healthcare causes long wait times
> - Card A: OECD (2023) Health at a Glance — Canada median wait 22 weeks; US 3.8 weeks for specialist
> - Card B: *BMJ* (2021) — Wait times correlate with health outcomes deterioration
> - Card C: RAND (2022) — Wait-related mortality increase 1,800 deaths/year (US estimates)
> 
> **Counter-evidence:**
> - Prop: Canada survival rates despite waits (Cochrane 2023)
> - Opp: US wait for mental health care exceeds 60 days (APA 2024)
> 
> **Result:** In any PF round on "THW universal healthcare," you have 3 prop cards and 2 opp cards ready. Total prep time: copy-paste.

## Common mistakes

- **Building in real-time** — You can't construct a good case file during the 15-minute clock.
- **Covering only one side** — Every argument needs its counter-evidence pre-cut.
- **Using outdated evidence** — The 2018 OECD health report is superseded by 2024 data. Audit regularly.
- **Over-specialization** — A file on "UBI in Namibia" won't help you argue "THW basic income in the US." Keep global/near-global scope.
- **Forgetting regional variation** — What works in OECD countries may fail in developing economies. Tag `region::` accordingly.

## Key distinctions

| Confused pair | Difference |
|---------------|------------|
| **Case file vs. Individual speech** | Speech = one-time use. Case file = reusable asset across 20+ rounds. |
| **Argument bank vs. Evidence card** | Card = piece of evidence. Argument bank = organized set of arguments with evidence. |
| **Generic case file vs. Specific motion file** | Generic: "Economy." Specific: "Economy — Minimum Wage 2024 Election" (tailored to current motions) |

## Self-check

> [!question]- Test yourself
> 1. You need to argue "THW ban single-use plastics" and have no case file. What are your first 3 steps?
> 2. How do you ensure your health case file covers both the US and a European parliamentary motion?
> 3. An opponent attacks your evidence card in a round. What's in your "counter-counter" prep?
> 4. How often do you audit your case files, and what's the trigger for updating a file?

## Further reading

- WSDC Coaching Manual, "Evidence Preparation Systems"
- Policy Debate "File Structure" guidelines (National Debate Council)
- [[00 Motion Bank MOC|Motion Bank]] for recurring motion themes

## Related

- [[14 Research Workflow|Research Workflow]]
- [[19 Evidence Cards and Tagging|Evidence Cards and Tagging]]
- [[22 Building a Personal Knowledge Base|Building a Personal Knowledge Base]]
- [[23 Current Affairs Habit|Current Affairs Habit]]
- [[25 Prep Time Strategy|Prep Time Strategy]]
- [[50 Attacking Evidence|Attacking Evidence]]
- Master Framework Construction

<!--nav-->
---
**Reading order (24/68):** ← Previous: [[23 Current Affairs Habit|Current Affairs Habit]] · [[00 Core Debate Skills MOC|Section index]] · Next: [[25 Prep Time Strategy|Prep Time Strategy]] →
<!--/nav-->
