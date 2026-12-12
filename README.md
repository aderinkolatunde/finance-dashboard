# FY2025 Finance Dashboard: Budget vs. Actual

An interactive Power BI case study reviewing a synthetic organization’s FY2025 spending against budget. The report highlights budget variances, overdue payments, and two unusually large transactions that materially affect the overall results.

> **Portfolio project:** The data is synthetic and contains no real company information. Currency was not specified in the source data, so amounts are shown as plain numbers.

## Project at a glance

- **Tool:** Microsoft Power BI Desktop
- **Reporting period:** January–December 2025
- **Transactions analyzed:** 2,348 after duplicate removal
- **Data:** Four quarterly transaction files, account and cost center lookup lists, and a monthly budget by account

## Business questions

- How does actual spending compare with budget?
- Which accounts and cost centers have the largest variances?
- How does spending compare with budget over the year?
- How much spending is overdue, and where is it concentrated?
- How do two flagged transactions affect the apparent overspend?

## Key findings

- **Total actual spend:** 72.74M
- **Total budget:** 68.1M
- **Overall variance:** approximately 4.64M over budget, or **6.7%**
- **Flagged transactions:** Two transactions total approximately 4.1M. They were retained in the totals and flagged for review.
- **Spend excluding the two flagged transactions:** approximately **0.7% over budget**
- **Largest confirmed account overspend:** Salaries, approximately 454K or **1.4%** over budget
- **Overdue payments:** 4.8M, approximately **6.6% of spend**
- **Largest overdue amount by vendor:** Evergreen Services
- **Highest overdue rate by vendor:** Nova Training at **13.4%**

The two flagged transactions are in Maintenance (2,910,627) and Training (approximately 1,185,699). They are unusually large compared with typical transactions in their respective accounts. The report keeps them in the totals and marks them for confirmation; excluding them brings overall spend close to budget.

## Report pages

- **Overview** — Main financial indicators, monthly actual-versus-budget trend, filters, and key findings.
- **Budget vs Actual** — Spending and budget analysis by account and cost center, including cumulative year-to-date comparisons.
- **Vendor Analysis** — Vendor-level views of overdue spending and payment status.
- **Account Analysis** — Account-level comparisons, budget utilization, and flagged transaction impact.
- **Cost Center Analysis** — Spending breakdowns by cost center.
- **Transaction Details** — Drill-through view of individual transactions, including date, vendor, amount, payment status, and transaction type.
- **Data Notes** — Data sources, cleaning decisions, assumptions, and outlier treatment.

The report includes interactive filters, drill-through navigation, and reset-filter controls.

## Metrics

- **Total Actual Spend** — Net transaction amount, including refunds.
- **Total Budget** — Budget assigned by account and month.
- **Variance** — Actual spend minus budget.
- **Variance %** — Variance expressed as a percentage of budget.
- **Budget Used %** — Actual spend divided by budget.
- **Spend YTD** — Year-to-date actual spending for transactions with dates.
- **Budget YTD** — Year-to-date budget for the reporting period.
- **Overdue Spend** — Spending associated with overdue payments.
- **Budget Used % (excluding flagged transactions)** — Budget utilization after excluding the two flagged transactions for comparison.
- **Flagged Count** — Number of transactions marked for review.

## Data preparation and assumptions

- Combined four quarterly transaction files containing approximately 2,360 raw rows.
- Renamed the Q3 file’s differing column names to match the other quarters before appending the files.
- Removed 12 duplicate transactions with repeated transaction IDs, leaving 2,348 transactions.
- Trimmed extra spaces and standardized capitalization in IDs, vendor names, and payment statuses.
- Set eight blank transaction amounts to zero and retained those rows.
- Retained six negative amounts as refunds and labeled them using a transaction type field. Reported totals are net of refunds.
- Retained ten transactions with blank dates but excluded them from monthly and year-to-date calculations.
- Kept transactions with account A99 or cost center CC09 even though those keys were missing from the lookup tables; they appear as **(Blank)** in related views.
- The budget is recorded by account and month. Budget comparisons are therefore intended for account, month, and quarter analysis—not cost center analysis.
- Two unusually large transactions were retained in the reported totals and flagged for review rather than assumed to be errors.
- Currency was not specified in the source data; amounts are displayed without a currency symbol.

## Data sources

The synthetic dataset consists of:

- Four quarterly transaction files
- An accounts list
- A cost center list
- A monthly budget by account

No source data files are included in this repository. The Power BI report is provided for exploration.

## Files

- `finance_dashboard_FINAL.pbix` — Power BI report file

## How to view the report

1. Download `finance_dashboard_FINAL.pbix` from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Use the report page navigation and filters to explore the analysis.

## Screenshots

![FY2025 Finance Dashboard overview](dashboard-overview.png)

## Limitations

- The dataset is synthetic and is intended to demonstrate reporting and analysis, not to represent an actual organization.
- The currency is unspecified.
- Ten transactions have no date and are excluded from monthly and year-to-date reporting. As a result, December year-to-date spend is 72,484,871, compared with total actual spend of 72,742,230.
- Budget is available by account and month, so cost center budget comparisons are not supported by the supplied data.
- The two flagged transactions have not been independently verified; their exclusion is shown only as a comparison.
