---
title: "From Prompts to Production Agents in Finance: 7 Engineering Lessons from Building Captain Quirk and a DRHP Analyzer"
date: "2026-12-03"
category: "Market Views"
author: "Rohit Curiosity"
readTime: "6 min read"
featured: false
coverImage: "/images/img_1796456678929_Gemini_Generated_Image_2u6qpt2u6qpt2u6q.png"
tags: ["Agentic AI", "Quantitative Finance", "Risk Governance"]
excerpt: "Moving from a prompt-based workflow to an agentic system is not a minor upgrade—it is an entirely different engineering and risk-governance discipline."
---

## Executive Thesis

Over the past few weeks, I stepped out of the traditional finance comfort zone to build and deploy two domain-specific AI systems: **Captain Quirk**, an interactive quantitative catalyst co-pilot embedded inside my equity analytics platform (*InvestAide*), and a **DRHP Analysis Agent** (*FinAnn*) designed to dissect dense Indian IPO Red Herring Prospectuses.

Like most practitioners exploring generative AI, I started with prompts. And like anyone who has tried to take a prompt from a chat window into a repeatable financial application, I quickly discovered a fundamental truth: **moving from a prompt-based workflow to an agentic system is not a minor upgrade—it is an entirely different engineering and risk-governance discipline.**

## What the Two Agents Do in Practice

Before diving into the lessons, here is how these systems operate across live equity and IPO workflows:

### Captain Quirk (*InvestAide*)
* **Core Analytical Problem:** Quantitative charts show *what* happened—a P/E multiple re-rating, an operating leverage spread, or a single-year PAT contraction—but not *why*.


![Identification of Investment Quirks Overlaid on Chart with Fundamental Drivers](/images/img_1796454552575_overlayimage.png)


* **Agentic Architecture & Output:** Deterministically ranks fundamental inflections, runs concurrent dual-engine search (Tavily + Exa), synthesizes cited rationales, and pins dated catalyst markers onto interactive price and valuation charts.

### DRHP Analysis Agent (*FinAnn*)
* **Core Analytical Problem:** IPO Red Herring Prospectuses routinely span 400+ pages of dense legal, operational, and financial disclosures.


![Clear Summary of Issue Objectives](/images/img_1796456143368_drhp1.png)


* **Agentic Architecture & Output:** Parses structural sections, extracts financial trajectories and governance red flags, and compiles an auditable, executive-ready risk brief.



![Summary of key risks disclosed from the DRHP](/images/img_1796456225944_drhp2.png)



## Seven Hard-Won Lessons for Finance & AI Leaders

### 1. Prompts Forgive; Autonomous Pipelines Expose Every Edge Case

In a prompt-based workflow, the human is the shock absorber. If an LLM misinterprets a fiscal year, misses a footnote, or formats a table awkwardly, you nudge it with a follow-up prompt and move on. The moment you remove manual intervention and build an automated agent, that safety net vanishes. What takes ten minutes to test in a chat window can take weeks to harden when the pipeline must run reliably across dozens of companies without human hand-holding.

### 2. Building Agents Is Software Engineering, Not Copywriting

Once you move past single prompts, your bottleneck is rarely "finding better adjectives"—it is software architecture. An agent has to handle wide input variance: solo stocks versus paired peers, companies with fifteen years of clean quarterly history versus recent listings, or DRHPs with inconsistent table structures. The reliability breakthrough in both projects came when I stopped asking the LLM to perform raw math or signal detection. Instead, deterministic Python pre-processors calculate valuation regime shifts, share-count buybacks, and earnings inflections upfront, passing only ranked, structured signals to the LLM for synthesis.

### 3. Key Governance and Security Architecture Cannot Be an Afterthought

When deploying public-facing financial tools, managing API access across multiple LLM providers and search engines is a core architectural task. Hardcoding server keys creates cost exposure and rate-limit bottlenecks; persisting user keys in a database creates unacceptable security liability. Designing a stateless Bring-Your-Own-Key (BYOK) architecture—where credentials stay in the user's browser storage and travel strictly via transient, unlogged request headers—requires deliberate plumbing, fallback handling, and UI state synchronization.

### 4. Evaluating Open-Web Search Quality Requires Relentless Testing

Grounding an agent in live public-domain search is significantly harder than querying a static PDF. Open-web retrieval introduces noisy SEO aggregators, temporal mismatches (confusing historical events with recent queries), and malformed JSON caused by unescaped quotation marks inside news snippets.

Ensuring institutional quality required three layers of defense: strict entity and domain filtering so queries never drift off-company; confidence circuit breakers that instruct the agent to output "Insufficient public context retrieved" rather than guessing; and stage-by-stage debug traces that expose exact search queries, engine latencies, and raw snippet hits so failures can be diagnosed in seconds.

### 5. Token Economics and Latency Budgets Dictate Product Viability

An agent that takes 45 seconds and burns 40,000 tokens per run is a science experiment, not a usable tool. Minimizing token usage and external search calls requires continuous optimization: deduplicating recurring multi-year accounting flags upstream before firing search queries, routing follow-up chat questions to structured local financial payloads before triggering live web lookups, and capping retrieved snippet lengths while executing searches concurrently.

### 6. You Don't Need a 160-IQ Model in Production—Use Frontier Models as "Senior Coaches"

Warren Buffett famously remarked that investing is not a game where the guy with the 160 IQ beats the guy with the 130 IQ—once you have ordinary intelligence, what separates winners is temperament and process discipline to control the urges that get others into trouble. Building financial AI agents follows the exact same capital-allocation rule.

There is a widespread reflex to throw the largest, most expensive frontier model at every live query. In practice, you can decouple design-time coaching from runtime execution—much like how senior leaders coach junior analysts:

* **Frontier models as senior leaders (testing & evaluation):** A senior leader does not manually execute every routine analysis; instead, they review junior analysts' drafts, spot blind spots, and establish repeatable checklists. During development, I used stronger frontier models in the exact same way—to stress-test pipeline outputs, diagnose where reasoning drifted, uncover edge cases, and harden the underlying system prompts and guardrails.
* **Economical models as disciplined junior analysts (production):** Once deterministic Python code handles the quantitative math and the prompts are tightened by the "senior" model's review, a fast, cost-efficient model (**Gemini 3.5**) executes the live agentic pipeline at a fraction of the latency and token cost. Meanwhile, BYOK model-switching still lets users dial up to a frontier model whenever an edge case warrants extra spend.

### 7. In Regulated Finance, Bounded Autonomy Beats Unchecked Autonomy

The overarching lesson from building Captain Quirk and FinAnn is that the strongest financial AI systems are deliberately constrained. Pairing deterministic quantitative engines with auditable, tool-using agents delivers the speed of AI synthesis without surrendering analytical rigor.

## Reclaiming Time for Judgment and Conviction

Despite the engineering rigor required to build them, the payoff of well-architected financial agents is transformative. For decades, fundamental and quantitative research has been bogged down by mechanical friction—hunting through 400-page filings for buried disclosures, cross-referencing multi-year earnings anomalies across browser tabs, and piecing together why a valuation multiple suddenly shifted.



![Contextual search results for faster decision making.](/images/img_1796454661436_qnaimage.png)



Agents like **Captain Quirk** and the **DRHP Analysis Agent** strip away that analytical drudgery. They do not replace financial judgment; they liberate it. By compressing hours of data gathering, corroboration, and formatting into seconds of auditable synthesis, these systems allow practitioners to spend their energy where human edge truly lies: questioning assumptions, weighing asymmetric risks, and turning curiosity into conviction.