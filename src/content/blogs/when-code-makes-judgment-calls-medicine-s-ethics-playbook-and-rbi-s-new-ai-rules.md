---
title: "When Code Makes Judgment Calls: Medicine's Ethics Playbook and RBI's New AI Rules"
date: "2026-12-14"
category: "AI Governance"
author: "Rohit Gajare"
readTime: "6 min read"
featured: false
coverImage: "/images/img_1797267465576_ethics1.png"
tags: ["AI Governance", "Responsible AI", "Model Risk Management", "GARP RAI", "RBI", "Treasury"]
excerpt: "As banking software moves from fixed rules to probabilistic models, engineers need a practical ethics playbook. Here is how medicine's four principles and the RBI's December 2026 AI and Model Risk guidelines translate into real financial and treasury architecture."
---

For decades, ethics rarely appeared on a banking software engineer's sprint board, and for good reason. Traditional financial systems behaved like calculators. Engineers wrote explicit rules to accrue interest, settle a trade or verify a balance. The code executed instructions; bankers made the judgment calls.

That boundary is fading. As automation moves from fixed rules to probabilistic models, software no longer just processes transactions. It increasingly decides who gets credit, what rate a borrower pays and what advice a customer hears.

## 1. From rules to judgment: why the old safeguards no longer suffice

### Rule-based systems had blind spots, but you could inspect them

Unfair outcomes in finance did not start with machine learning. Static rulebooks encoded them too:

* **"Negative" pin codes and employer lists (India):** Lenders have long auto-declined otherwise creditworthy applicants because they lived in a flagged pin code or worked for an unlisted smaller firm.
* **Redlining (US):** Geographic lending cutoffs denied credit to entire neighbourhoods for decades. The effects still show up in public mortgage data.

These systems were often unfair, **but they could be inspected**. An auditor could open the rulebook and trace a rejection to one line of logic.

### AI adds scale and opacity

Machine learning and generative AI replace readable rules with learned patterns. That creates failures that are harder to see and harder to explain:

* **The Apple Card controversy (US, 2019):** Spouses with shared finances got very different credit limits, and no one could explain why. The regulator later found no unlawful bias, but the damage was done: a decision you cannot explain is a trust problem, even when the model is fair.
* **Alternative-data scoring (India):** Models that score thin-file borrowers can use signals such as handset type or app usage. Without oversight, these can act as **proxies** for income or geography and penalise groups that no engineer meant to target.
* **The Air Canada chatbot ruling (Canada, 2024):** Air Canada's chatbot invented a refund policy. The airline argued the chatbot was responsible for its own statements, and the tribunal rejected that outright. For any bank deploying a customer-facing AI agent, the lesson is clear: **the institution owns what its AI says.**

In a rule-based system, "correct" is easy to test: the interest is either ₹1,240 or it isn't. An AI model has no single correct answer. Someone has to decide how many false fraud alerts are acceptable, which data the model may use and when a human must step in. These are **judgment calls**, and teams need to make them on purpose at design time rather than leave them to the model's defaults. Skipping that step leaves the institution exposed.

## 2. Borrowing from medicine: four principles engineers can use

Medicine has long made high-stakes decisions under uncertainty, and medical ethics has a well-tested framework for it. That framework is Beauchamp and Childress's four principles: beneficence, non-maleficence, autonomy and justice. Risk educators now apply the same principles to AI; GARP's Risk and AI (RAI) curriculum covers responsible and ethical AI, for example. They translate directly into financial software:

### Beneficence: do good
* **In medicine:** A treatment must improve the patient's health, not the hospital's billing.
* **In financial software:** A recommendation should strengthen the customer's financial resilience, not just maximise fee income.
* **What engineers build:** Success metrics that include customer outcomes, not only revenue.

### Non-maleficence: do no harm
* **In medicine:** Weigh the side effects before you prescribe.
* **In financial software:** A fraud model is usually judged on fraud caught. Its side effect is genuine payments blocked: a customer's rent, a hospital bill or a small firm's payroll. Tune for the first alone and the customer pays for the model's errors.
* **What engineers build:** Treat the side effect as a release metric: an agreed ceiling on genuine payments wrongly blocked, tests that deliberately feed the model unusual and manipulated cases, and no go-live until it stays under the ceiling.

### Autonomy: respect human agency
* **In medicine:** Patients are told the risks, can ask questions and can refuse treatment.
* **In financial software:** Customers know when AI is involved, get a reason they can understand when it decides against them, and can challenge it with a person. AI should inform their choices, not steer them with personalised nudges.
* **What engineers build:** AI disclosure, plain-language reasons for adverse decisions, an appeal path to a human, and a review of nudges and defaults.

### Justice: be fair
* **In medicine:** Risk and access to care should not fall on vulnerable groups.
* **In financial software:** Approvals, pricing and fraud blocks should not fall harder on any gender, region or income group. A model does not need a gender field to discriminate: a pin code or handset model can stand in for one.
* **What engineers build:** Before release and regularly after, compare outcomes across groups, and remove or justify any input that acts as a stand-in for a protected trait.

## 3. How RBI's new guidance aligns

In December 2026 the Reserve Bank of India issued two documents:

* the **Guidance on Regulatory Principles for Model Risk Management, 2026** (MRM Guidance), and
* the **Guidance on Responsible Adoption of Artificial Intelligence in the Financial Sector, 2026** (RAAI Guidance). This one is voluntary and is built on the FREE-AI Committee's **Seven Sutras**.

RBI does not frame either document as medical ethics. On the core judgments, though, the overlap is clear:

* **Non-maleficence:** A model that harms consumer interest "should not be used" (MRM para 24). Test AI under stress and adversarial conditions (para 50), and keep a kill switch (para 56).
* **Beneficence and autonomy:** Keep "human interest, dignity and safety at the centre" (RAAI, *People First*). Tell customers they are dealing with AI and offer a human on request (MRM para 55).
* **Justice:** AI "should not reinforce discrimination or exclusion" (RAAI, *Fairness and Equity*), and its outcomes should be explainable (*Understandable by Design*).

The guidance also adds standard banking controls: risk-based model tiering, independent validation and ongoing drift monitoring. It is explicit on accountability: a bank "is accountable for the outcomes of all models used by it", whether built in-house or bought from a vendor (MRM para 3).

### What about internal models, such as treasury and ALM?

Not every model faces a customer. The MRM Guidance covers all of them, including the models behind treasury, asset-liability management (ALM), liquidity forecasting and funds transfer pricing. Here the first person affected is not a borrower but a dealer, an ALM analyst or the bank's ALCO. The four principles still apply. They point at a different set of people:

* **Beneficence:** Recommendations serve the bank's board-approved risk appetite, not just one desk's P&L. Boosting net interest income by quietly thinning the liquidity buffer is not a benefit.
* **Non-maleficence:** Never recommend a trade or hedge that breaches limits or carries risk the model has not tested under stress. Show the downside alongside the upside.
* **Autonomy:** The analyst stays the decision-maker. The model shows its reasoning, inputs and confidence, and accepting, changing or rejecting a recommendation is easy and recorded. The aim is to inform judgment, not to invite rubber-stamping.
* **Justice:** Allocate cost and risk fairly. A funds transfer pricing model that misprices liquidity charges one business line too much and subsidises another, and that flows straight into the rates borrowers and depositors are offered.

The harm from an internal model lands on the institution first, but it does not stay there. Depositors' money funds the balance sheet, and treasury outputs set customer prices. The principles still hold; they just reach customers through the bank.

When treasury sells to customers, the link is direct. In 2008, many Indian mid-sized companies booked heavy losses on complex currency derivatives that banks had sold them, even though RBI rules already required banks to check that a product was suitable for the client. As AI starts to suggest hedges and price products for clients, that suitability check has to be designed into the system rather than assumed.

## 4. Five questions for your next design review

Principles and regulations matter only if they change what gets built. The simplest place to start is the design review. Whether the model faces a customer or a treasury analyst, these five questions turn the four principles into decisions a team can make:

1. **Harm:** Who could this model hurt, and how would we find out?
2. **Proxies:** Which inputs could stand in for gender, region or income?
3. **Override:** If the model misbehaves at 2 a.m., who can switch it off, and how?
4. **Explanation:** Can we explain one decision to the affected person in plain language?
5. **Ownership:** If a vendor's model fails, who in our organisation answers for it?

## Conclusion

Ethics in AI is not an academic exercise; it is risk management. Banks will increasingly be asked to show evidence, not just intent, that their models do good, avoid harm, respect customers' choices and treat people fairly. Engineers are the ones who build that evidence. Teams that design these guardrails into the architecture will spend less time retrofitting them under supervisory pressure.