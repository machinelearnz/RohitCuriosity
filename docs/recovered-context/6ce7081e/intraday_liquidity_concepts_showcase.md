# Intraday Liquidity Analytics: Concepts & Proof of Work

This report documents the two new institutional concepts created under **"Concepts & Proof of Work"** on [rohitcuriosity.com](http://localhost:3000/#portfolio), referencing project **"Curiosity IDL"**:

1. **Plotly Reactive Intraday Cockpit**: A native, ultra-low-latency financial dashboard built with Plotly.js, React, and normalized time-series JSON feeds.
2. **Zoho Analytics 9-Dashboard Suite**: An institutional BI hub consolidating 9 live dashboards covering Nostro cashflows, BCBS 248 compliance, funding headroom, and settlement queues.

---

## 🖼️ Visual Walkthrough

````carousel
![Concepts & Proof of Work Portfolio Gallery](/C:/Users/rohit.gajare/.gemini/antigravity/brain/6ce7081e-f675-464d-a23c-e4d899577889/concepts_portfolio_grid.png)
<!-- slide -->
![Plotly Reactive Intraday Liquidity Cockpit](/C:/Users/rohit.gajare/.gemini/antigravity/brain/6ce7081e-f675-464d-a23c-e4d899577889/plotly_cockpit.png)
<!-- slide -->
![Zoho Analytics 9-Dashboard Hub](/C:/Users/rohit.gajare/.gemini/antigravity/brain/6ce7081e-f675-464d-a23c-e4d899577889/zoho_hub.png)
````

---

## 🏛️ Summary of Integrated Portfolio Tiles

| Dimension | Tile 1: Plotly Reactive Cockpit | Tile 2: Zoho Analytics Suite |
|---|---|---|
| **Title** | `Intraday Liquidity Analytics with Plotly Concept` | `Intraday Liquidity Analytics Zoho Concept` |
| **Category** | `Quantitative Analytics & ML` | `Quantitative Analytics & ML` |
| **Role** | Lead Financial Systems Architect | Quantitative Liquidity Architect |
| **Client / Org** | Curiosity Research & Institutional Treasury | Curiosity Research & Institutional Treasury |
| **Engine / Stack** | Plotly.js, React, Dynamic JSON, BCBS 248 | Zoho Analytics, BCBS 248, Nostro Reconciliation |
| **Live Route** | [`/#portfolio/intraday-liquidity-analytics-plotly-concept`](http://localhost:3000/#portfolio/intraday-liquidity-analytics-plotly-concept) | [`/#portfolio/intraday-liquidity-analytics-zoho-concept`](http://localhost:3000/#portfolio/intraday-liquidity-analytics-zoho-concept) |
| **Action Button** | **View** (Opens interactive cockpit + case study) | **View** (Opens 9-dashboard switcher + report) |

---

## ⚡ Tile 1: Plotly Reactive Intraday Cockpit

### Architecture & Capabilities
* **100% Client-Side React + Plotly Engine**: Zero external iframe overhead, sub-150ms render latency, and native `#0B0F17` dark-mode obsidian styling.
* **Flexible As-Of Date Architecture**: Standardizes time steps across 30-minute intervals (`00:00` to `23:30`). An interactive **As-Of Date Picker** defaults to `2026-04-02` and dynamically rebinds hover templates, timestamps, and axes across all charts when changed.
* **Outflow Stress Simulation Slider**: Risk officers can simulate unexpected payment execution delays (0% to +50% shock), observing the trajectory plunge dynamically into overdraft territory.
* **4 Coordinated Visualizations**:
  1. **Intraday Balance Trajectory (30-min Step)**: Available settled balance (cyan) vs. projected balance (amber) with zero-baseline overdraft fill.
  2. **Hourly Cash Movements**: Stacked matched/unmatched credits above zero, debits below zero, and electric blue net-velocity curve.
  3. **Funding Headroom Waterfall**: Visualizes \$3.92B total liquidity buffer (BoD Cash \$405M, Credit Lines \$1.15B, Free Collateral \$2.36B).
  4. **Risk Incident Scatter Matrix**: Displays 20 High-Severity Low-Balance (`LBAL`) threshold breaches and 19 High-Balance (`HBAL`) notifications.

---

## 📊 Tile 2: Zoho Analytics 9-Dashboard Hub

### Architecture & Capabilities
* **Interactive 9-View Switcher Matrix**: Quickly cycle through all 9 live reports:
  1. *Cash Movement & Expectations* (Opening balances vs. expectations)
  2. *IDL - Cash Movement Dashboard* (30-min USD trajectory across global hubs)
  3. *IDL - Funding Sources* (Collateral headroom and credit line monitors)
  4. *Unmatched Transaction Monitor* (Surveillance of unsettled debit/credit queues)
  5. *Alerts Dashboard* (39 active incident events across correspondent nostro accounts)
  6. *IDL - Securities Movement Dashboard* (ISIN-level repo and settlement flows)
  7. *Pivot View - Cash Movements & Alerts* (Cross-entity multi-currency pivot)
  8. *InterDay Projection / Stress Scenarios* (Counterparty stress delay models)
  9. *Pivot View - Securities Movement* (Proprietary vs. client-pledged custody matrices)
* **Embedded Clean Iframe Engine**: Strips default BI toolbars (`?STANDALONE=true&INCLUDETITLE=false`) to embed directly into the site reading modal.
* **Direct External Link**: One-click launcher to open any report in a dedicated Zoho Analytics workspace.

---

## 🛠️ Codebase Synchronization

Both repositories are verified and top-of-tree:
1. `C:\Users\rohit.gajare\.gemini\antigravity\scratch\curiosity-inc` (Vite dev server on `http://localhost:3000`)
2. `C:\Users\rohit.gajare\Documents\GitHub\RohitCuriosity` (Local GitHub repository clone)

* Production build (`npm run build`) succeeded with exit code 0.
* Static pre-rendering generated clean HTML pages and updated `sitemap.xml` with all 3 portfolio routes.
