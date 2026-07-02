# Titan Company Ltd — Equity Research Case Study 📊

A hands-on **financial modelling & equity valuation** case study on **Titan Company Limited** (NSE: TITAN, BSE: 500114): a fully formula-linked, driver-based **three-statement model** built from the company's published consolidated (Ind AS) annual reports, plus an equity-research-style valuation write-up.

> ⚠️ **Educational / illustrative project — not investment advice.** This is a personal portfolio and learning exercise. The author is **not** an investment adviser, and nothing here is a recommendation to buy or sell any security. Forecasts and the illustrative rating reflect assumptions that may be wrong. Do your own research and consult a SEBI-registered adviser before investing.

![Valuation football field](assets/valuation_football_field.png)

---

## What this project demonstrates

- **Financial statement analysis** — extracting and reconciling 3 years of consolidated financials from 400+ page PDF annual reports.
- **Three-statement modelling** — a P&L, balance sheet and cash flow that are fully linked, with **no circular references**; the balance sheet balances and the cash flow ties to zero by construction.
- **Driver-based forecasting** — revenue built bottom-up by segment (store count × revenue/store × same-store growth), not blanket growth rates.
- **Scenario analysis** — Base / Bull / Bear cases through FY2028E.
- **Valuation** — forward-P/E scenario framework benchmarked against the live market price and analyst consensus.
- **Model hygiene** — colour-coded inputs vs. formulas, a self-checking audit sheet, and full source/confidence logging.

---

## Repository contents

```
Titan_Equity_Research_Case_Study/
├── model/
│   └── Titan_Financial_Model_2026-07-02.xlsx   # 12-sheet, formula-linked 3-statement model (1,634 formulas)
├── report/
│   └── Titan_Equity_Research_Case_Study_2026-07-02.pdf   # Valuation write-up
├── logs/
│   ├── extraction_log.json     # Source figures, page refs & confidence
│   ├── audit_report.csv        # Integrity checks & data gaps
│   └── assumptions_summary.txt # All scenario & operating assumptions
├── assets/                     # Charts used in this README
├── LICENSE
└── README.md
```

The underlying annual-report PDFs are **not** redistributed (they are Titan's copyrighted filings); every figure used is sourced in `logs/extraction_log.json`.

---

## Headline (illustrative, as of 2 Jul 2026)

| | |
|---|---|
| **Current price** | Rs 4,481 |
| **Illustrative rating** | HOLD / Neutral — accumulate on dips (< Rs 4,000) |
| **Base-case 12-mo fair value** | Rs 4,070 (−9%) · probability-weighted Rs 4,220 (−6%) |
| **Scenario range** | Rs 2,490 (Bear) – Rs 6,240 (Bull) |
| **Street consensus** | BUY, Rs 5,030 (35 analysts) |

At ~77x Base FY28E EPS, Titan trades at a full premium to its ~65x five-year median. The Base case supports a fair value modestly below the current price; meaningful upside needs the premiumisation scenario — a high-quality compounder with limited margin of safety at current levels. (Illustrative only.)

## Scenario outputs

| INR crore (unless Rs) | FY25A | Base FY28E | Upside FY28E | Down FY28E |
|---|--:|--:|--:|--:|
| Revenue from operations | 60,456 | 84,116 | 1,04,017 | 67,971 |
| EBITDA | 5,694 | 8,336 | 10,828 | 6,396 |
| Profit after tax | 3,337 | 5,157 | 6,919 | 3,805 |
| EPS (Rs) | 37.6 | 58.1 | 78.0 | 42.9 |
| Revenue CAGR (FY25–28) | — | 11.6% | 19.8% | 4.0% |

<p align="center">
  <img src="assets/revenue_scenarios.png" width="47%"/>
  <img src="assets/eps_scenarios.png" width="47%"/>
</p>

---

## Methodology in brief

- **Basis:** Consolidated Ind AS; units INR crore. History FY2023–FY2025 (FY23 & FY24 cross-checked across two reports, reconcile exactly); forecast FY2026E–FY2028E.
- **Revenue:** `Segment revenue = prior revenue-per-store × (1 + SSSG) × (1 + RPM growth) × (opening stores + new stores × ramp)`. Jewellery, Watches & Wearables and Eyecare are store-driven; Others is growth-based.
- **Balance sheet:** working capital via DIO/DSO/DPO; gold-on-loan as a % of inventory; equity rolls with PAT less dividends; short-term borrowings balance the sheet with cash at a floor.
- **Cash flow:** derived from P&L + balance-sheet movements; net change in cash ties to zero.
- **No circular references** (finance cost on opening balances) — recalculates in any spreadsheet app.

**Validation:** every check in `logs/audit_report.csv` passes — balance sheet balances in all 12 columns, cash flow ties to zero in all 9 forecast columns, PBT/PAT reconcile to reported figures. 1,634 live formulas, zero formula errors.

## How to explore
1. Open the Excel model → **Assumptions** sheet.
2. Change any **blue italic** input (SSSG, store adds, RPM growth, COGS %, working-capital days…).
3. Income Statement, Balance Sheet, Cash Flow, Ratios, Vertical Analysis and Dashboard update automatically across all three scenarios; **Audit Flags** re-checks integrity live.

## Data sources
- Titan Company Ltd Annual Reports FY2022-23, FY2023-24, FY2024-25 (consolidated statements & segment notes).
- Live quote & analyst consensus: INDmoney, 2 July 2026.

## License
Original work released under the [MIT License](LICENSE). Titan financial data © Titan Company Limited, used for educational purposes only. Not affiliated with or endorsed by Titan Company Limited.
