# Annapurna Foods — Supply Chain Analytics Dashboard
**FMCG Inventory Intelligence · Annapurna Foods Pvt. Ltd., Pune · FY 2024**

![Python](https://img.shields.io/badge/Python-3.x-blue) ![SQLite](https://img.shields.io/badge/SQLite-3-blue) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-amber) ![Status](https://img.shields.io/badge/Status-Complete-green)

---

## Overview

An end-to-end supply chain analytics project built for Annapurna Foods Pvt. Ltd., a fictional mid-size FMCG distributor based in Pune dealing in Namkeen, Sweets, and Ready-to-Eat products. The project simulates a full year of operations data, runs structured SQL analysis, and visualizes KPIs across a 3-page Power BI dashboard — designed to support inventory and procurement decisions.

---

## Dataset at a Glance

| Metric | Value |
|---|---|
| Total Transactions | 8,415 |
| SKUs | 20 |
| Suppliers | 5 |
| Supplier Orders | 240 |
| Period | FY 2024 (366 days) |

---

## Business Problem

Annapurna Foods treated all 20 SKUs equally — same buffer stock, same supplier attention — causing over-stocking of slow movers and stockouts on high-velocity products during festivals.

**Hypothesis:** 80% of revenue comes from 20% of SKUs, and supplier delays are the primary driver of stockout events — not demand spikes.

---

## How It Was Built

### Step 1 — Data Generation (Python)
Designed the schema, SKU catalog (price points inspired by real FMCG retail pricing), and 5 suppliers with realistic on-time rates and lead times. Demand logic incorporated the real 2024 Indian festival calendar — Diwali (2.2×), Ganesh Chaturthi (1.8×), Holi (1.7×) — plus weekend and salary-cycle bumps. All data loaded into `annapurna_foods.db` via SQLite.

### Step 2 — SQL Analysis (6 Queries)
- **ABC Classification** — revenue-ranked SKUs with cumulative % using window functions
- **Stockout Detection** — days where closing stock hit zero per product
- **Inventory Turnover** — annual COGS ÷ average inventory value (corrected for unit-cost mismatch)
- **Supplier Scorecard** — on-time rate, average delay days via `JULIANDAY()`, total order value
- **Monthly Sales Trend** — seasonality visualization across 12 months
- **Reorder Alerts** — current stock flagged against reorder point with status labels

All 6 queries exported as sheets into `annapurna_analysis.xlsx`.

### Step 3 — Power BI Dashboard (3 Pages)
Connected the Excel as data source and built:
- **Page 1 — Inventory Overview:** ABC classification chart, revenue mix by category, top SKUs by revenue
- **Page 2 — Stock Health:** Stockout frequency, stock vs reorder point clustered bar, monthly revenue trend line
- **Page 3 — Supplier Performance:** On-time rate bars, average delay days, 90% benchmark line, total order value

---

## Key Findings

| Finding | Detail |
|---|---|
| Class A SKUs | 4 products driving ~38% of total revenue |
| Worst supplier on-time rate | Indore Spice Merchants — 82.4% |
| Average delay rate | ~17% of all supplier orders delayed |
| Highest-velocity category | Sweets (highest inventory turnover ratio) |
| Slowest-moving category | Ready-to-Eat (highest reorder risk) |

---

## Tech Stack

- **Python 3** — data generation, SQLite loading, Excel export
- **pandas, numpy** — data manipulation
- **SQLite3** — relational database (4 tables)
- **SQL** — window functions, CTEs, aggregations
- **openpyxl** — Excel export engine
- **Power BI Desktop** — dashboard visualisation

---

## Project Files

```
├── setup_data.py            # Generates and loads all synthetic data into SQLite
├── annapurna_foods.db       # SQLite database (products, transactions, suppliers, supplier_orders)
├── analysis.py              # Runs 6 SQL queries and exports results to Excel
├── annapurna_analysis.xlsx  # 6-sheet analysis output (connected to Power BI)
└── dashboard.pdf            # Exported 3-page Power BI dashboard
```

---

## Data Sourcing Note

All data is synthetically generated. The schema, SKU catalog, supplier structure, pricing, and demand logic were designed from scratch. Festival demand multipliers are based on the real 2024 Indian festival calendar. Synthetic data is standard practice in supply chain analytics when real operational data is confidential — it also demonstrates domain understanding, since the data had to be designed to be realistic.

---

*Built as part of an operations analytics portfolio project | Tools: Python · SQL · Power BI*
