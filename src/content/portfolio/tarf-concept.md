---
title: "TARF Concept: FX Target Accrual Redemption Forward"
date: "2026-12-23"
category: "Treasury & Structured FX"
client: "Curiosity Treasury · Design Proposal"
role: "Structured FX Product Architect"
featured: true
coverImage: "/images/tarf-concept-cover.jpg"
technologies: ["FX TARF", "Back-to-Back Hedging", "Monte Carlo", "MiFID II", "IFRS 9 FVTPL", "EMIR Refit", "SWIFT MT300"]
demoUrl: "/concepts/tarf-concept.html"
conceptHtml: "/concepts/tarf-concept.html"
githubUrl: ""
summary: "An interactive Treasury concept demonstrating how a Target Accrual Redemption Forward (TARF) is booked as a parent structure with linked forwards, hedged back-to-back with an LP, and monitored across FO, MO, and BO."
---

# TARF: what it is, how the concept works, and the risks on each leg

## Summary

A TARF gives a corporate a better-than-forward hedge rate. In exchange, the client accepts a capped upside and a leveraged, open-ended downside.

The TARF Concept books it as one parent structure with linked forwards, hedged back-to-back with a liquidity provider (LP). The two legs look identical but do not behave identically:
- A strike spread makes the LP leg knock out earlier, which can leave the broker unhedged on the client leg.
- The broker's loss from this is capped at the client's unused target. Its gain from client losses has no cap.

Three things need to be agreed with the broker before go-live: the margin method, how an early LP knockout is handled, and the MTM source.

---

## 1. What a TARF is

A Target Accrual Redemption Forward (TARF) is a strip of FX forwards, typically 12 monthly fixings. All of them are dealt at one strike that is better than the market forward. The client pays nothing upfront. Two features fund the better rate:
- The structure stops once the client's accumulated gain reaches a target.
- Fixings that go against the client are dealt at a leveraged notional.

| Term | Meaning |
| --- | --- |
| **Strike (enhanced rate)** | One rate for every fixing, better than the forward for each date. For example, the client sells EUR at 1.1100 when the forward is near 1.07. |
| **Fixing** | On each fixing date (value date less 2 business days), a benchmark rate (WM/Reuters 16:00, ECB or BFIX) decides whether that period is a gain or a loss. |
| **Target** | A cap on the client's accumulated gain, in pips (for example 1,000) or as an amount (for example USD 100,000). Only winning fixings count toward it. |
| **Knockout** | Once the target is reached, the remaining fixings are cancelled. |
| **Knockout type** | **Exact:** the last fixing pays only up to the target. **Full:** the last fixing is paid in full. **None:** the knocking-out fixing is not paid. |
| **Leverage** | Losing fixings are dealt at a multiple of the notional, usually 2x. Losses never count toward the target. |
| **Settlement** | Usually deliverable, with the full notional exchanged at the strike. Some variants are cash-settled. |

The payoff is asymmetric. When the market moves the client's way, gains stop at the target. When it moves against the client, the TARF runs to maturity at double size and the loss has no ceiling. A client who needed EUR 12m of cover can end up delivering EUR 24m.

---

## 2. Worked example (the concept's default deal)

- The client sells EUR 1m per fixing against USD, with 12 monthly fixings from 22 Jan 2027.
- Spot is 1.0681. The client's strike is 1.1100 and the target is 1,000 pips, with Exact knockout and 2x leverage.
- The LP hedge is LP A's zero-cost strike of 1.1150. The broker keeps a 50-pip strike spread.
- A fixing below 1.1100 is a client gain: 350 pips is USD 35,000. A fixing above 1.1100 is a loss, and the client delivers EUR 2m at 1.1100.

| Scenario | What happens | Client result vs market |
| --- | --- | --- |
| **A: target hit** | Gains of 350, 250, 200 and 200 pips, plus one losing fixing (100 pips at 2x). Knocks out at fixing 5. | +USD 80,000; EUR 6m dealt |
| **B: adverse run** | EUR stays above the strike, so all 12 fixings run, almost all at 2x. | −USD 1,690,000; EUR 23m dealt vs 12m needed |
| **C: LP knocks out first** | The client is at 900 pips after fixing 3. The LP leg, 50 pips richer per fixing, reaches 1,050 and knocks out at fixing 3. The client knocks out at fixing 4. | The broker is unhedged on fixing 4 |

---

## 3. How the TARF Concept works

### Booking model
- **Parent structure:** `TARF2612220001` holds the terms (strike, target, knockout type, leverage, schedule, fixing source).
- **Two linked deals**, each with its own UTI:
  - customer deal `1EC2612220001`
  - LP deal `1IB2612220001`
- **Forward legs:** each deal generates 12 forwards (`-01` to `-12`). At each fixing, a forward settles at 1x, settles at 2x, or is cancelled after knockout.
- **Back-to-back hedging:** the broker asks LP A, B and C for quotes, takes the best zero-cost strike, and sets the client strike off it.
- **Margin methods:**
  - strike spread, also called the cover rate (the default)
  - an LP upfront amount on identical terms
  - a client fee

### Lifecycle by screen
1. **TARF Deal Capture (FO):** capture the terms, request LP quotes, choose the margin method, then save and authorise both deals.
2. **Pre-Deal Analytics:** a Monte Carlo view of the client's outcome:
   - strike vs the forward
   - the chance of a knockout
   - the chance of being worse off
   - a 1-in-20 bad case
   - the costs and charges disclosure
   *(This is indicative only, not a valuation.)*
3. **Limits & Exposure (MO):** credit and settlement limits on the leveraged notional.
4. **Fixing & Target Tracker:**
   - applies each fixing to both legs
   - tracks the target used, the notional dealt, and P&L for the client and the broker
   - flags a knockout that happens at different fixings on the two legs
5. **Confirmations & Settlement (BO):**
   - a client confirmation
   - an ISDA long-form confirmation with the LP
   - an MT300 for each settled fixing
   - gross settlement instructions for each leg
6. **Accounting & Reporting:**
   - notional held off balance sheet
   - leverage top-ups booked at the losing fixing
   - daily MTM at FVTPL, with the value taken from a pricer feed or the LP statement
   - EMIR Refit: each TARF reported once under its own UTI

### Fit with the existing product
- **Standard:** forwards, deal capture, limits, SWIFT, the accounting engine, EMIR reporting.
- **Configuration:** deal types, portfolios, fixing sources, confirmation templates, accounting rules.
- **Custom build:** the TARF parent, the target and knockout engine, the leverage logic, the tracker, pre-deal analytics.
- **Third party:** TARF pricing and MTM, and the LP quotes.

---

## 4. Customer leg: idiosyncrasies and risks

- **Leveraged downside:** losing fixings are dealt at 2x and never reduce the target. A bad year doubles the volume and turns the hedge into a large loss (scenario B: −USD 1.69m).
- **Capped upside:** gains stop at the target, often within 3 to 5 fixings. The client is then unhedged for the remaining months, usually right after the market has moved in its favour.
- **Over-hedging:** delivering 2x can exceed the client's real EUR flows. The excess has to be funded or reversed, which raises hedge-accounting and policy issues.
- **Path dependence:** the result depends on the order of fixings, not on the average rate.
- **Knockout type:** Exact, Full and None pay different amounts on the last fixing, and the client must understand which one applies.
- **Suitability:** it is a complex product under MiFID II, needing an appropriateness check, a costs and charges disclosure, and a scenario illustration. It is often unsuitable for smaller corporates.
- **Credit exposure:** exposure follows the leveraged notional and moves with the market, so limits and collateral should be sized on 2x. A client deep in loss is also a client at risk of default.
- **Early termination:** a mid-life unwind needs a fair value from a pricer or the LP, and the client sees a close-out cost that is hard to verify.

---

## 5. LP leg and the mismatch between the legs

The LP leg mirrors the client leg. Under a strike spread, though, the strikes differ: 1.1100 for the client and 1.1150 for the LP. Every fixing therefore counts 50 pips more toward the LP's target.
- **The LP knocks out first.**
  - In scenario C, the LP knocks out at fixing 3 and the client at fixing 4.
  - The broker still owes the client the remaining fixings, with no hedge behind them.
  - The broker's worst case is the client's unused target (100 pips on EUR 1m, about USD 10,000), plus market risk until it is hedged.
- **The asymmetry favours the broker:**
  - If the client then loses, the broker gains on an unhedged, leveraged position, and that gain is uncapped.
  - The broker is no longer flat, so it may need a licence permission and capital.
- **The dead zone between the strikes:** at a fixing of 1.1120, the two legs move different volumes.
  - It is a loss for the client, who deals EUR 2m at 1.1100.
  - It is a gain on the LP leg, where the broker deals only EUR 1m at 1.1150.
  - The broker is left with EUR 1m open and earns USD 7,000 on that fixing.
- **Amount targets don't fix it:** a USD target also fills faster at the better LP strike. The fixes are:
  - identical strikes, with the margin taken as an LP upfront or a client fee
  - an LP target measured at the client strike
  - a target based on the number of fixings
- **LP-specific terms:** a different fixing source, cut-off, holiday calendar or knockout rule leaves a residual between the legs. The terms must be copied field by field into the LP confirmation.
- **LP counterparty risk:** the broker relies on the LP to pay on every winning fixing, so ISDA/CSA terms, LP rating and concentration limits apply.
- **Valuation dependency:** the LP's mark may be the only TARF price the broker has, yet it would feed client MTM, limits, CSA and EMIR. Auditors may ask for independent price verification (IFRS 13).
- **Settlement timing:** both legs share a value date. If the LP pays late, the broker funds the client's delivery.

---

## 6. How to manage the risks, and what to agree with the broker

1. **Margin method:** prefer identical strikes, with an LP upfront or a client fee, so both legs knock out together. If a spread is kept, agree how the residual is handled after an early LP knockout:
   - close out the client leg
   - hedge it with vanilla forwards
   - hold it within an approved limit
2. **Knockout monitoring:** run the tracker on both legs at every fixing. Alert when either leg's remaining target is less than one fixing's possible gain.
3. **Exposure:** set limits on the leveraged notional, plus a market-move add-on and a maximum leverage per client segment.
4. **Suitability:** make the appropriateness check, the scenario illustration and the costs disclosure mandatory before save, and record them on the deal.
5. **Valuation:** agree the MTM source, either a pricer feed or the LP statement with independent checks. Use the same value for accounting, limits, CSA and EMIR.
6. **Reporting:** report each TARF once per counterparty under its own UTI, and confirm the lifecycle event codes with compliance.
7. **Variants in scope:** confirm the knockout types, target types (pips, amount, count), leverage levels and settlement types to be offered.
