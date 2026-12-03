# Data Dictionary — Northbridge Renovations Inc.

> **All data is synthetic.** Northbridge Renovations Inc., its clients, properties, vendors and employees are fictional.

## Business context

| Item | Value |
|---|---|
| Company | Northbridge Renovations Inc. (fictional), multifamily construction & renovation contractor, HQ in the GTA |
| Business lines (Department) | Unit Turnover · Capital Renovation · New Construction · Corporate (G&A) |
| Regions (Location) | GTA · Southwestern Ontario · Eastern Ontario (Ottawa office opened Mar 2025) |
| Actuals | Jan 2024 – Oct 2026 (Oct 2026 = latest closed month) |
| Budget | FY2024 – FY2026 (calendar fiscal year) |
| Currency | CAD, excluding HST · results are pre-tax |

## Files

| System | File | One row per | Rows |
|---|---|---|---|
| NetSuite | `netsuite/gl/NS_GL_2024.csv`, `NS_GL_2025.csv`, `NS_GL_2026.csv` | GL transaction line | 15,081 |
| NetSuite | `netsuite/NS_Chart_of_Accounts.csv` | GL account | 30 |
| NetSuite | `netsuite/planning/NS_Budget_FY2024-FY2026.xlsx` (sheet `Budget`) | Year × account × department × location | 207 |
| ProjectHub | `projecthub/PH_Projects.csv` | Project | 37 |
| Property mgmt | `property/Properties.csv` | Property | 21 |
| Property mgmt | `property/Clients.csv` | Client (property owner) | 6 |

## NS_GL_*.csv — general ledger
Every transaction (`Internal ID`) balances: debits = credits. Unique key: `Internal ID` + `Line ID`.

| Column | Type | Description |
|---|---|---|
| Internal ID | Integer | Transaction ID |
| Line ID | Integer | Line number within the transaction |
| Type | Text | Invoice, Payment, Bill, Bill Payment, Journal, Check |
| Date | Date (YYYY-MM-DD) | Transaction date |
| Posting Period | Text | e.g. `Mar 2025` |
| Document Number | Text | Invoice / bill / journal number |
| Name | Text | Customer, vendor or payee |
| Account Number | Integer | Links to the chart of accounts |
| Account Name | Text | Account description |
| Memo | Text | Line description |
| Department | Text | Business line |
| Location | Text | Region |
| Project ID | Text | Links to `PH_Projects` (blank for G&A, payments and balance-sheet-only entries) |
| Debit / Credit | Decimal | Amounts (0 when not used) |

Notes: Amount = Debit − Credit. The first transaction (1 Jan 2024) loads the opening balance sheet. Client invoices post 90% to Accounts Receivable and 10% to Holdback Receivable (Ontario *Construction Act* holdback).

## NS_Chart_of_Accounts.csv
`Account Number`, `Account Name`, `NetSuite Account Type`, `Financial Statement`, `Account Class`, `Report Line` (P&L layout: Revenue, Direct Project Costs, G&A Expenses, Depreciation, Interest Expense), `Cash Flow Category`, `Sort Order`, `Normal Balance`.

## NS_Budget_FY2024-FY2026.xlsx
One sheet, `Budget`: `Fiscal Year`, `Account Number`, `Account Name`, `Department`, `Location`, `Jan` … `Dec`. P&L accounts only; revenue and expenses are both positive numbers. Unpivot the months to join with the GL.

## PH_Projects.csv
`Project ID`, `Project Name`, `Property ID`, `Client ID`, `Business Line`, `Region`, `Project Manager`, `Contract Date`, `Original Contract Value`, `Original Cost Budget`, `Target Margin %`, `Baseline Start`, `Baseline Finish`, `Actual Start`, `Actual Finish`, `Status` (Completed / In Progress / Not Started, as of 31 Oct 2026), `Percent Complete`.

## Properties.csv / Clients.csv
Properties: `Property ID`, `Property Name`, `Street Address`, `City`, `Province`, `Region`, `Units`, `Storeys`, `Year Built`, `Client ID`, `Property Type`.
Clients: `Client ID`, `Client Name`, `Client Type`, `Head Office City`, `Payment Terms (days)`.

## Suggested model
Star schema: **Fact GL** and **Fact Budget** (after unpivot) share Calendar, Chart of Accounts, Department and Location. Projects → Fact GL on `Project ID`; Properties → Projects on `Property ID`; Clients → Properties on `Client ID`.
