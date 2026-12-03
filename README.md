# Monthly Management Reporting Pack: Multifamily Contractor (Power BI)

FP&A reporting for **Northbridge Renovations Inc.**, a fictional multifamily construction and renovation contractor operating in the GTA, Southwestern Ontario and Ottawa. The report compares actual results with budget, explains the variances and shows which projects are eroding margin.

**Tools:** Power BI Desktop (Power Query, data modeling, DAX), PBIP / Git version control
**Data:** synthetic exports simulating NetSuite (general ledger, chart of accounts, budget) and a project management system, Jan 2024 – Oct 2026

> All companies, people and figures are fictional.

---

## Business questions

1. How are revenue, margin and profit tracking against budget?
2. What drives the gap between actual and budgeted net income?
3. Which projects, business lines and regions are below their target margin?

## Key findings (Jan–Oct 2026)

- **Net income is $3.8M, $1.7M (31%) below budget.** The company also missed budget in 2024 (break-even vs. $2.1M) and 2025 ($4.0M vs. $6.7M).
- **Revenue is 7.1% below budget**, and **gross margin fell from 16.1% (budget) to 14.8%**. Direct costs look favorable ($3.1M under budget), but only because volume was lower.
- **The profit gap is half volume, half margin:** of the $1.5M gross profit shortfall, about $0.7M comes from lower revenue and $0.8M from lower profitability on the work delivered.
- **Capital Renovation** is the largest driver of the profit shortfall.
- Life-to-date, **15 of 35 projects are more than 1 point below their target margin**, a $3.8M gross profit gap. The worst are Kingsway Manor (8.7% vs. 17% target) and two projects in **Ottawa**, the region opened in 2025 (Kanata Lakes, Bytown Commons).

---

## Report pages

### 1. Executive Summary
KPIs against budget (revenue, gross margin, net income), monthly revenue vs. budget with the gross margin trend, and results by business line and region.

![Executive Summary](docs/images/01-executive-summary.png)

### 2. P&L: Budget vs Actual
Management P&L (revenue positive, costs in parentheses) with favorable/unfavorable variance coloring, a waterfall of the net income variance drivers, and a **variance commentary generated from the data with DAX** that updates with the filters.

![P&L Budget vs Actual](docs/images/02-pnl-budget-vs-actual.png)

### 3. Project Profitability
Life-to-date gross margin by project against the contracted target margin, ranked from worst to best.

![Project Profitability](docs/images/03-project-profitability.png)

---

## Data model

Two fact tables (**General Ledger** and **Budget**) share the Calendar, Chart of Accounts, Department and Location dimensions, a *fact constellation*, shown here as one star per fact. Projects filter the General Ledger.

![Data model](docs/images/04-data-model.png)

| Table | Source | Rows |
|---|---|---|
| Fact_GeneralLedger | NetSuite GL exports (3 yearly CSV files, appended) | 15,081 |
| Fact_Budget | NetSuite budget workbook (unpivoted from months-as-columns) | 207 rows × 12 months |
| Dim_ChartOfAccounts | NetSuite chart of accounts | 30 |
| Dim_Projects | Project system, merged with properties and clients | 37 |
| Dim_Calendar | Dynamic DAX date table | 1,096 |
| Dim_Department / Dim_Location | Shared dimensions built with DAX | 4 / 3 |

---

## Technical highlights

- **Power Query:** combined three GL exports, unpivoted the budget, added an accounting sign column, and merged property and client attributes into the project dimension to keep a clean star schema.
- **Dynamic calendar:** date range and the "closed month" flag are derived from the data, so a new GL export updates the report without code changes.
- **Accounting sign logic:** GL amounts are stored as Debit − Credit. A sign column per account turns revenue and costs into management-P&L signs, so every subtotal and the grand total (net income) add up correctly.
- **Favorable/unfavorable variance:** one measure gives a positive variance when the result is better than budget, for both revenue and costs.
- **Volume vs. margin split** of the gross profit variance.
- **Automated variance commentary:** a DAX measure builds the commentary text (period, net income gap, largest driver, margin, volume/margin split). It is a first draft that an analyst would review and complete with business context.
- **Report design:** custom theme (fonts, actual = navy, budget = gray), consistent layout across pages, and the report saved as a Power BI Project (PBIP) under Git.

## Validation

Totals were reconciled across measures and pages before building the visuals:

| Year | Revenue | Net Income | Net Income Budget | Variance (Fav/Unfav) |
|---|---|---|---|---|
| 2024 | $41,301,607 | ($30,161) | $2,094,900 | ($2,125,061) |
| 2025 | $74,024,426 | $3,965,810 | $6,682,100 | ($2,716,290) |
| 2026 (Jan–Oct) | $59,945,357 | $3,763,664 | $5,459,100 | ($1,695,436) |

- The variance measure equals Net Income − Net Income Budget in every year.
- Total life-to-date project revenue on page 3 ($175,271,391) equals total revenue for 2024–2026 on page 1.
- Every GL transaction balances (debits = credits).

---

## What I built vs. what AI supported

I built this project with Claude (Anthropic) as a working partner.

| I did | AI supported |
|---|---|
| Chose the business scenario to match FP&A and financial reporting roles, and cut the scope to a three-page reporting pack | Generated the synthetic dataset and the data dictionary |
| Built the Power Query ingestion: appended the GL files, unpivoted the budget, created the sign column, merged dimensions | Proposed the star-schema design and the PBIP folder structure |
| Built the data model, relationships and layout; hid keys and organized measures in display folders | Wrote the more advanced DAX (sign-aware variance, volume/margin split, automated commentary) |
| Created and validated the measures against expected totals | Generated report pages and the custom theme by editing the PBIP files |
| Reviewed every page, fixed formatting and decided what to keep or drop | Explained the DAX and modeling concepts behind each step |

## How to open

1. Clone the repository to `C:\GitHub\multifamily-fpa-analytics` (the Power Query source paths point to this folder).
2. Open `Financial Analysis.pbip` in Power BI Desktop and click **Refresh**.

## Repository structure

```
data/                    synthetic source files (NetSuite, project system, properties)
docs/                    data dictionary and report images
Financial Analysis.pbip  Power BI project (report + semantic model)
```

---

**Matheus Andrade Ribeiro** · PMP · MBA (Duke) · [GitHub](https://github.com/matheusaribeiro) · LinkedIn (link coming soon)
