---
title: "AI Tools in Research"
aliases: [AI Research Assistant, Generative AI for Debate]
type: skill
folder: 10-Core-Debate-Skills
tags: [debate/skill, debate/research, level/beginner]
level: beginner
syllabus: "Ch 17"
status: draft
author: cicero
created: 2026-11-28
---

# AI Tools in Research

> [!summary] In one sentence
> AI can accelerate evidence gathering, synthesis, and card cutting—but every claim must be verified against the original source.

## What it is

**AI tools** (large language models, research assistants, citation generators) are increasingly part of a debater's prep workflow. In 2026, the dominant tools are ChatGPT-4o, Claude 3.5, Gemini 1.5 Flash, and specialized debate research tools like Elicit.ai, Consensus, and SciSummary. They are useful for: structuring arguments, summarizing long documents, generating research queries, and drafting card outlines. They are **not** a substitute for actual research—no AI output should ever be cited without first reading the source.

### Approved use cases (safe zone)

| Task | How to use it | Post-check |
|------|---------------|------------|
| **Generate search queries** | "Find me peer-reviewed evidence on carbon tax effectiveness, 2020–2024, with meta-analysis results" | Verify 2–3 results; save good PDFs |
| **Summarize a PDF** | Upload a paper → "Summarize the methodology in 3 bullets" + "What are the key numbers?" | Cross-check numbers against the paper |
| **Create an outline** | "Give me a 5-argument case for carbon tax effectiveness with supporting evidence types" | Fill in the actual evidence cards |
| **Paraphrase / clarify** | "Rewrite this paragraph at a 12th-grade reading level" (when the source is too dense) | Keep citations accurate |
| **Brainstorm counter-arguments** | "List 3 objections to a wealth tax, with the strongest evidence each" | You cut the opp cards yourself |
| **Citation formatting** | "Format this Chicago-style footnote for Metcalf & Stock 2023" | Double-check with Chicago Manual |

### Forbidden use cases (never)

- **Citing the AI output directly** — Never say "As ChatGPT said..." or "According to the model..."
- **Fabricating sources** — Never ask "Give me 3 citations on X" without verifying they exist
- **Using AI as primary evidence** — AI may hallucinate, misattribute, or blend findings
- **Feeding confidential motion prep** — Remove all motion-specific details before prompting
- **Auto-generating full cards** — AI can draft a tag and citation structure, but you must fill in the quote and verify

### The 3-step verification protocol

1. **Read the abstract** — Does the AI summary match what the paper actually says?
2. **Check 1–2 key numbers** — Search the PDF for the exact figure. Does it line up?
3. **Google the author + claim** — Does the scholar's work consistently support what the AI says?

> [!caution] The "hallucination trap"
> AI confidently cites non-existent papers (full author names, journal volumes, DOIs). This is the single biggest risk in debate. If you haven't verified, don't cite.

### Tool-specific workflows

#### 1. ChatGPT / Claude / Gemini (general LLMs)

**Prompt pattern for research:**
```
Context: [topic, e.g., "carbon tax effectiveness evidence"]
Task: [what you want, e.g., "find 5 peer-reviewed studies on emissions reduction effects"]
Constraints: [e.g., "2020–2024 publication dates, meta-analysis preferred"]
Output format: [e.g., "Author, Year, Journal, Key finding, Link to DOI"]
```

**Example prompt:**
> Context: I need evidence on whether universal basic income reduces poverty.
> Task: Find 3 peer-reviewed studies from 2021–2024 with quantitative results.
> Constraints: Only list studies where poverty reduction is the primary dependent variable. Format as a table.
> Output format: | Author | Year | Journal | Poverty reduction % | DOI |

Then: Read each paper's abstract and Results section. Save the top 1.

#### 2. Elicit.ai (evidence synthesis LLM)

- **Snapshot search** — "What does the literature say about carbon tax revenue recycling effectiveness?"
- **Citations given** — Always check the underlying paper. Elicit pulls from PubMed/SSRN abstracts only.
- **Distillation** — "Summarize the 5 most robust findings across all papers" → your tag ideas.

#### 3. Consensus.app

- **Survey-of-literature mode** — "Do 80%+ of economists support carbon taxes for emissions reduction?"
- **Confidence scores** — Always cross-check with the source's actual wording.

#### 4. SciSummary (summarizes scientific papers)

- Upload PDF → get 300-word summary in seconds.
- Use to decide "Is this paper worth my time?" → then read the full thing if yes.

### AI + Card cutting workflow

1. **Generate query** → ChatGPT drafts search terms + 5 candidate papers
2. **Retrieve papers** → Download PDFs from Scholar/SSRN
3. **Verify** → Read abstracts, check key numbers
4. **Cut cards** → Use [[19 Evidence Cards and Tagging|Evidence Cards and Tagging]] protocol
5. **Store in PKM** → Tag with `ai-assisted::yes` for transparency

> [!example] Worked example: Using ChatGPT to jumpstart a "THW carbon tax" prep
> **Step 1 — Prompt:**
> ```
> Context: Carbon tax effectiveness, emissions reduction, 2021–2024
> Task: List 5 peer-reviewed studies with their main quantitative result
> Constraints: Only include studies with diff-in-diff or RCT methodology
> Output: Table of 5 rows: Author, Year, Method, Emissions % reduction, Notes
> ```
> **Step 2 — ChatGPT returns:**
> 1. Metcalf & Stock 2023 (AEJM) — diff-in-diff, 5–15% reduction across 31 OECD countries
> 2. Carbone et al. 2021 (JEE) — matching estimator, 8% reduction in high-tax jurisdictions
> 3. Bauer et al. 2022 (QE) — synthetic control, 12% reduction in British Columbia
> 4. Aldy et al. 2022 (REStat) — meta-analysis, 6.3% average across 14 studies
> 5. A hypothetical natural-experiment paper (replace with a real, verified citation) — regional effect estimate
> **Step 3 — Verify:** Read 2–3 abstracts, confirm numbers. Save top 3.
> **Step 4 — Cut cards:** Use card protocol. Tag `topic::climate`, `arg::carbon-tax-effectiveness`, `tier::1`.
> **Step 5 — PKM:** Store in `topics/climate/` with `ai-assisted::yes` flag.

### Transparency and disclosure

If you used AI tools in your prep, you have two options:

1. **No disclosure needed** — If all cards are properly sourced and verified, there's no rule requiring you to say you used AI.
2. **Strategic disclosure** — If asked in cross-ex: "I used AI to help structure my research and identify candidate sources, but every citation is from a paper I've read and verified." This signals rigor and transparency.

> [!tip] Best practice: Treat AI like a research assistant, not the author. You assign tasks, vet results, and make the final calls.

### Common mistakes

- **Assuming AI knows the literature** — It doesn't. It guesses based on patterns. Many AI "research" outputs are confidently wrong.
- **Not checking the "hallucination" rate** — Even the best models sometimes invent facts or citations. In debate, that's a round-loser.
- **Feeding motion text to AI** — Some tournaments prohibit external AI use. If prep is monitored, strip identifiers before prompting.
- **Treating AI output as primary sources** — AI can't access paywalled articles, can't read methods sections deeply, can't verify data. Always read the source first.
- **No audit trail** — If you use AI, save the prompt + the verified results in your PKM with `ai-assisted::yes` tags.

## Why it matters in debate

- **Time savings** — A 2-hour PDF review can be condensed to 30 min + AI summary + verification. Use the extra time for more arguments.
- **Quality gate** — The verification step ensures you don't introduce errors. The gate is the human reading the source.
- **Competitive advantage** — Debaters who integrate AI strategically prep faster and have more cards per argument than those who don't.
- **Future-proofing** — Every circuit will have AI-aware opponents. Learning to use these tools now keeps you ahead.

## Key distinctions

| Confused pair | Difference |
|---------------|------------|
| **AI research vs. traditional research** | AI = acceleration layer. Traditional = source verification. Both needed; AI never replaces the verification step. |
| **AI vs. human synthesis** | AI = patterns, summarization. Human = judgment, ethics, nuance, argument selection. |
| **AI vs. cutting cards** | AI = query drafting, summarization, outline generation. Card cutting = exact quote, citation, tagging. |

## Self-check

> [!question]- Test yourself
> 1. You ask ChatGPT for "3 peer-reviewed studies on AI regulation effectiveness." It returns 3 citations. What's your first action?
> 2. A debate opponent asks "Did you use AI to prep this round?" How do you respond honestly while maintaining strategic privacy?
> 3. You use Elicit.ai to find "the consensus on wealth tax revenue estimates." It gives you a number. How do you verify it?
> 4. Your tournament bans external AI tools during prep. What do you do with your usual workflow?

## Further reading

- Ethan Mollick, "AI for Research" (Wharton, 2024) — Guidelines for scholars
- *The Debate Lord Vault* template: [[22 Building a Personal Knowledge Base|Building a Personal Knowledge Base]] (10-Core-Debate-Skills) — How to integrate AI-assisted findings
- Elicit.ai blog: "Best practices for AI-assisted literature review"
- Claude Anthropic's "System card" for model capability/limitation transparency

## Related

- [[19 Evidence Cards and Tagging|Evidence Cards and Tagging]]
- [[15 Search Skills and Databases|Search Skills and Databases]]
- [[14 Research Workflow|Research Workflow]]
- [[17 AI Tools in Research|AI Tools in Research]] (self-referential: this note)
- [[22 Building a Personal Knowledge Base|Building a Personal Knowledge Base]]
- [[24 Case Files for Common Topics|Case Files for Common Topics]]
- [[25 Prep Time Strategy|Prep Time Strategy]]
- [[16 Source Types and Credibility|Source Types and Credibility]]

<!--nav-->
---
**Reading order (17/68):** ← Previous: [[16 Source Types and Credibility|Source Types and Credibility]] · [[00 Core Debate Skills MOC|Section index]] · Next: [[18 Evidence and Statistics|Evidence and Statistics]] →
<!--/nav-->
