---
title: "When Code Starts Making Judgment Calls: What Medicine’s Ethical Playbook and the RBI’s AI Rules Mean for Financial Engineering"
date: "2026-12-12"
category: "AI Governance"
author: "Rohit Gajare"
readTime: "5 min read"
featured: false
coverImage: "/images/img_1797063487610_ethics.png"
tags: ["AI Governance", "Responsible AI", "Model Risk Management", "GARP RAI", "RBI"]
excerpt: "As banking software moves from executing rigid rules to making probabilistic decisions, engineers need an ethical playbook. Here is how clinical bioethics from the GARP RAI curriculum and the RBI’s AI and Model Risk guidelines close the loop."
---

## Executive Thesis

For decades, ethics was rarely an explicit item on a software engineer’s sprint board—and for good reason. Traditional banking software worked like a deterministic calculator. Engineers wrote explicit rules to accrue interest, settle a trade, or check an account balance. The code executed instructions; human bankers made the judgment calls.

That boundary has blurred. As automation expands from executing rigid rules to making probabilistic decisions, software no longer just processes transactions—it decides who gets credit, what price a customer pays, and whose account gets frozen.

While preparing for the **GARP Risk and AI (RAI™)** certification, one realization stood out: **medicine has governed high-stakes, life-altering decisions under uncertainty for centuries, whereas software engineering is only now confronting them.** Combining medicine’s ethical framework with the **Reserve Bank of India’s (RBI)** directives on Responsible AI and Model Risk Management offers a practical blueprint for building trustworthy financial systems.

## 1. The Expanding Scope of Automation: Old Grey Areas, New AI Risks

To see why traditional software engineering habits fall short today, it helps to compare two stages of financial automation: **rule-based automation** (without AI) and **judgment-based automation** (with AI).

### Where Legacy Automation Already Created Grey Areas (Without AI)

Fairness blind spots in finance did not start with machine learning. Even deterministic, rule-based systems embedded bias whenever historical inequities were written into static rules:

* **Static Credit Scorecards & Career-Break Penalties:** Traditional underwriting engines relied on rigid cutoffs—credit bureau thresholds, formal salaried tenure, or postal codes. Even without AI, a hard-coded rule like `if employment_gap > 6 months` routinely penalized women returning from maternity leave or self-employed workers, mistaking a normal life event for default risk.
* **Pin-Code Redlining & Keyword Resume Filters:** Rule-based insurance pricing tables charged higher premiums based purely on neighborhood pin codes, while early keyword-based hiring filters discarded qualified applicants whose previous job titles did not match an exact string.

These legacy systems had clear flaws, **but they were transparent**. An auditor or branch manager could inspect the rulebook and point to the exact condition that triggered a rejection.

### How AI Multiplies Both Scale and Opacity

Modern AI—from machine learning credit models to generative AI agents—moves automation into complex pattern recognition, creating three distinct risks:

* **The Proxy-Variable Trap in Alternative-Data Lending:** To score "thin-file" borrowers who lack bureau histories, modern ML models analyze thousands of behavioral signals—handset model, battery-charging patterns, app usage, or UPI transaction timing. Even when explicit attributes like gender or income are removed, an algorithm can learn that using an entry-level smartphone or transacting in a semi-urban pin code correlates with higher default rates—quietly penalizing lower-income borrowers through **proxy variables** no engineer explicitly programmed.
* **Unexplained Account Freezes & Loyalty Pricing:** Deep-learning fraud systems can freeze a small merchant’s operating account in milliseconds over an unusual transfer, leaving the business unable to pay staff while frontline support cannot explain *why* the neural network flagged it. Similarly, AI-driven dynamic pricing in lending or insurance can quote higher rates to loyal customers least likely to shop around—pricing inertia rather than actual risk.
* **Generative AI Hallucinations in Customer Advisory:** When conversational AI agents handle customer queries or wealth nudges, fluent text generation can invent fee waivers or suggest unsuitable products to thousands of users simultaneously.

Traditional software testing asks, *"Does the code run fast without crashing?"* Once software starts exercising judgment, **"bug-free" is no longer enough.**

## 2. Cross-Pollination from Medicine: Four Ethical Pillars for Engineers

In Module 4 of the GARP RAI curriculum, risk practitioners draw directly from **clinical bioethics**—a discipline built to guide professionals whose decisions carry serious human consequences under uncertainty. Translating medicine’s four core pillars into software engineering makes abstract ethics immediately practical:

* **Beneficence (Do Good — Net Customer Value)**
  * *In medicine:* A treatment must genuinely improve the patient’s health, not merely maximize hospital billing.
  * *In financial software:* A wealth or credit recommendation engine should improve a customer’s financial resilience. If an algorithm is tuned solely to maximize fee income—such as nudging cash-strapped borrowers toward high-cost revolving credit—it fails beneficence even if click-through rates rise.
* **Non-Maleficence (Do No Harm — Guardrails Against Algorithmic Injury)**
  * *In medicine:* "First, do no harm" requires weighing a drug’s side effects against its benefits before prescribing it.
  * *In financial software:* Suppose an engineering team tightens an AI fraud model to catch 2% more fraudulent transfers, but the side effect is falsely freezing 5,000 legitimate merchant accounts on payday—or an unguarded LLM leaks sensitive customer data via a prompt injection. Non-maleficence means stress-testing for worst-case customer harm, adversarial inputs, and model drift before launch.
* **Autonomy (Preserve Human Agency & Informed Consent)**
  * *In medicine:* Patients have the right to know what treatment they are receiving, understand the risks, and make informed choices.
  * *In financial software:* Customers should know when they are dealing with an AI agent rather than a human, understand how their data is used, and receive a clear explanation when an algorithm denies credit—backed by a genuine path to human review rather than a dead-end automated rejection.
* **Justice (Fairness & Equitable Distribution of Risk)**
  * *In medicine:* Healthcare access and clinical risks should not fall disproportionately on vulnerable groups.
  * *In financial software:* Justice requires auditing models so credit access, pricing, and fraud blocks do not systematically disadvantage specific genders, regions, or income brackets—and confronting real trade-offs when maximizing raw accuracy on skewed historical data conflicts with fair access.

## 3. Closing the Loop: How the RBI’s AI & Model Risk Guidelines Operationalize Bioethics

Good intentions alone do not scale across a banking system; ethical principles stick when backed by regulatory accountability. In India, the Reserve Bank of India has established this guardrail through its **Framework for Responsible and Ethical Enablement of Artificial Intelligence (FREE-AI)** alongside its **Model Risk Management (MRM)** guidelines.

While the RBI writes in the language of banking supervision rather than philosophy, its core mandates map directly onto medicine’s four pillars—closing the loop between ethical theory and engineering governance:

* **Beneficence → Customer-Centric Purpose & Inclusion:** RBI’s FREE-AI principles require AI deployments to deliver demonstrable customer benefit and advance financial inclusion, curbing manipulative "dark patterns" and predatory pricing.
* **Non-Maleficence → Independent Validation & Drift Monitoring:** RBI’s Model Risk Management rules prohibit "deploy-and-forget" models—requiring independent validation, stress testing, continuous drift monitoring, and strict third-party vendor due diligence to catch silent model decay or hallucinations before they harm customers.
* **Autonomy → Explainability & Human-in-the-Loop Recourse:** Because customers cannot challenge an opaque black box, the RBI mandates explainability proportionate to decision materiality, clear AI disclosures, and human grievance redressal so people retain meaningful agency.
* **Justice → Data Governance & Bias Audits:** To counter automated exclusion through proxy variables, RBI guidelines require representative training data, rigorous data quality controls, and periodic fairness audits.

Across every pillar, GARP RAI and the RBI arrive at the same bottom line: **a financial institution can outsource code or license a third-party AI model, but it cannot outsource fiduciary accountability to an algorithm.**

## Conclusion

As automation moves deeper into credit, treasury, and risk management, the bar for financial technologists has shifted. Writing clean, scalable code remains foundational—but true engineering leadership now lies in building systems that are explainable, fair, and anchored in human accountability.