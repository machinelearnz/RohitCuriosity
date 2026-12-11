# Intraday Liquidity Analytics: Live Views & Implementation Showcase

This document presents the visual layouts and interactive capabilities of the two new tiles created under **"Concepts & Proof of Work"** on [rohitcuriosity.com](http://localhost:3000/).

---

## 🖼️ Visual Walkthrough

````carousel
![Concepts & Proof of Work Gallery View](/C:/Users/rohit.gajare/.gemini/antigravity/brain/04d7f146-5305-40a8-b7c3-5cfcce9eb4ac/concepts_portfolio_grid_exact.png)
<!-- slide -->
![Plotly Reactive Cockpit View](/C:/Users/rohit.gajare/.gemini/antigravity/brain/04d7f146-5305-40a8-b7c3-5cfcce9eb4ac/plotly_cockpit_full.png)
<!-- slide -->
![Zoho Analytics 9-Dashboard Hub View](/C:/Users/rohit.gajare/.gemini/antigravity/brain/04d7f146-5305-40a8-b7c3-5cfcce9eb4ac/zoho_hub.png)
````

---

## 1. Gallery Section: "Concepts & Proof of Work"

The new section features dedicated portfolio cards that blend into your site's dark aesthetic (`#0B0F17`) with category badges, high-conviction metrics, and technology pills.

* **Tile 1 (Plotly Concept)**: Marked with `Buffer Monitored: $3.92B`, tags `#Plotly.js #React #Dynamic JSON #BCBS 248`.
* **Tile 2 (Zoho Concept)**: Marked with `Production Dashboards: 9 Live Views`, tags `#Zoho Analytics #Intraday Liquidity #BCBS 248 #Nostro Reconciliation`.

---

## 2. Tile 1 — Plotly Reactive Intraday Cockpit

Accessible directly at: `http://localhost:3000/#portfolio/intraday-liquidity-analytics-plotly-concept`

### Live Controls & Features
* **As-Of Date Picker (Requirement 3)**: Interactive calendar control defaulting to `2026-04-02`. Selecting any other date dynamically recalibrates timestamps across all 4 charts.
* **Banking Entity & Currency Slicers**: Multi-entity drill-down across Germany, UK, Luxembourg, and Americas.
* **Outflow Stress Simulation Slider**: Dragging the slider from `0%` to `+50%` dynamically models payment delay scenarios, pushing the trajectory curve into the shaded red overdraft territory.
* **4 Synchronized Plotly Charts**:
  1. *Intraday Liquidity Trajectory*: 30-minute step balance curve (Available cyan vs. Projected amber).
  2. *Hourly Cash Movements*: Stacked Matched/Unmatched inflows and outflows with net-flow curve.
  3. *Funding Sources Waterfall*: BoD Cash, Credit Lines, Free Collateral, and Pledged Collateral.
  4. *Risk Alerts Timeline*: Scatter map of 20 High-Severity `LBAL` breaches and 19 `HBAL` buffer notifications.

---

## 3. Tile 2 — Zoho Analytics 9-Dashboard Hub

Accessible directly at: `http://localhost:3000/#portfolio/intraday-liquidity-analytics-zoho-concept`

### Features
* **Interactive 9-Card Matrix**: Quick-selection across all 9 Zoho dashboards with underlying Excel file mapping.
* **Embedded Clean Iframe**: Loads the live dashboard with toolbar chrome removed (`?STANDALONE=true&INCLUDETITLE=false`).
* **Direct Tab Launcher**: One-click button to open any report in a dedicated Zoho Analytics browser tab.
