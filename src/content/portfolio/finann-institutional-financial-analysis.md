---
title: "FinAnn: Institutional Financial Analysis Portal"
date: "2026-12-05"
category: "Quantitative Analytics & ML"
client: "Curiosity Research & Capital Markets"
role: "Financial Systems Architect & Full-Stack Builder"
featured: true
coverImage: "/images/finann-institutional-analysis-cover.jpg"
technologies: ["Next.js & FastAPI", "IPO / RHP Analyzer", "Market Intelligence", "LiteLLM (BYOK)", "Tavily & Exa"]
demoUrl: "https://finann.rohitcuriosity.com"
githubUrl: ""
summary: "A full-stack AI financial research portal that turns 700+ page IPO prospectuses and quantitative market signals into verified, publication-grade investment memos with stateless BYOK privacy."
---

### 🎯 Executive Overview: From Dense Filings to Conviction

**Dense primary filings and market signals distilled into structured, publication-grade investment memos.**

Analysts and investors spend hours combing through 700+ page Red Herring Prospectuses (RHPs/DRHPs) and scattered market news just to assemble baseline financials and unit economics.

**FinAnn** ([finann.rohitcuriosity.com](https://finann.rohitcuriosity.com)) replaces manual document grinding with an institutional financial analysis workspace—combining automated prospectus extraction, deterministic KPI verification, [**InvestAide**](#portfolio/investaide-investment-analysis-concept) market intelligence, and stateless Bring-Your-Own-Key (BYOK) privacy.

---

### 1. Core Capabilities

#### 📄 Red Herring Prospectus (RHP / DRHP) Analyzer
* **Targeted Filing Extraction:** Processes 700+ page Indian IPO prospectuses into structured institutional tear-sheets quickly and reliably.
* **Deterministic Financial & KPI Engine:** Extracts multi-year income statements, balance sheet metrics, margins, and unit-economics KPIs alongside automated consistency checks, source citations, and interactive charts.
* **Publication-Ready Output:** Generates clean, print-ready PDF equity research memos alongside interactive web summaries for instant sharing.

#### 📊 Market Quirk & Context Intelligence (InvestAide Integration)
* **Quantitative Signal Detection:** Ingests structured market payloads from **InvestAide**—covering price cycles, valuation regimes, EPS trajectories, annual financials, and macro sensitivities—to spotlight structural regime shifts and margin or capital-allocation inflections.
* **Dual-Engine Live Web Grounding:** Pairs detected market moves with concurrent live financial news (**Tavily**) and deep research (**Exa**) anchored strictly to the active company and reporting period.
* **Contextual Follow-Up Research Chat:** Enables interactive Q&A across audited financials, the generated memo, and live citations so you can verify every insight without leaving the workspace.

---

### 2. Platform Workflow

```mermaid
graph TD
    A["Primary Filings (700+ Page RHP/DRHP) & InvestAide Signals"] --> B["Deterministic Extraction & Consistency Checks"]
    B --> C["Dual-Engine Live Web Grounding (Tavily + Exa)"]
    C --> D["Structured Tear-Sheet, KPI Charts & PDF Memo"]
    D --> E["Citation-Backed Follow-Up Research Chat"]
```

---

## 💡 Technical Highlights & Privacy Architecture

* **Full-Stack Architecture:** Built with a modern **Next.js** (TypeScript / Tailwind CSS) frontend paired with a high-performance **FastAPI** (Python) analytical backend.
* **Multi-Provider AI & Search Routing (BYOK):** Supports **Google Gemini, OpenAI, Anthropic Claude, Groq, Hugging Face, and OpenRouter** via **LiteLLM**, plus **Tavily** and **Exa** search—keeping your API keys strictly in your browser (`localStorage`) with zero server-side persistence.
* **Connected Ecosystem:** Seamlessly integrates with [**InvestAide**](https://investaide.rohitcuriosity.com) and [**RohitCuriosity.com**](https://rohitcuriosity.com).

---

## 🔭 Roadmap: Upcoming Capabilities

FinAnn is actively expanding beyond IPO prospectuses and equity quirks to cover the full primary-research lifecycle, with upcoming modules including:
* **Earnings Call & Transcript Intelligence:** Automated management commentary parsing, guidance tracking, and quarter-over-quarter tone shifts.
* **Full Financial Statement Analyzer:** Deep multi-year analysis across standalone and consolidated quarterly/annual filings, cash-flow bridges, and peer benchmarking.
