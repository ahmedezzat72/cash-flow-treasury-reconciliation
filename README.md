# Cash Flow, Treasury & Reconciliation

Sample-data Excel workbooks for following cash from opening balance to closing balance, reconciling the bank, and checking delivery-platform and payment-gateway commissions.

> **SAMPLE data only.** Every name and figure is fictional. No employer or client data is included. Each workbook is a standalone sample with its own independent figures, so totals are not meant to tie from one workbook to another.

## Included workbooks

### Cash Flow, Treasury & Bank Reconciliation

[`workbooks/Cash-Flow-Treasury-Bank-Reconciliation-SAMPLE.xlsx`](workbooks/Cash-Flow-Treasury-Bank-Reconciliation-SAMPLE.xlsx)

- Cash-flow reporting by category (`SUMIFS` from the transaction input)
- Daily treasury balances chained from day to day, with each day's receipts and payments pulled from the same transaction input by date — so the treasury and the cash-flow categories always tie
- Bank reconciliation comparing adjusted book balance (book balance − unbooked bank charges) with adjusted bank balance (statement balance + deposits in transit − outstanding cheques)
- The statement balance is a yellow input: type the actual bank statement balance and the status flags any difference
- Unmatched-items list with the required action for each item

Sample month: receipts EGP 1,595,609 · payments EGP 1,220,612 · net cash flow EGP 374,997 · treasury closing EGP 794,997 · bank reconciliation RECONCILED.

![Cash flow, treasury and bank reconciliation](screenshots/cash-flow-treasury-bank-reconciliation.png)

### Delivery Platform & Payment Gateway Commission Reconciliation

[`workbooks/Delivery-Platform-Commission-Reconciliation-SAMPLE.xlsx`](workbooks/Delivery-Platform-Commission-Reconciliation-SAMPLE.xlsx)

- Orders and gross sales by channel, with the expected rate driven by the channel dropdown and the agreed rates in `Settings`
- Expected commission at the agreed rate, plus VAT on commission
- Actual deduction, variance and effective rate
- OK / REVIEW flags and a claim action for flagged days
- Dashboard KPIs tied to the daily reconciliation with a check cell

Sample month: gross sales via platforms EGP 1,665,140 · expected deduction EGP 199,396 · actual deducted EGP 200,437 · total variance EGP 1,041 · 59 rows OK, 3 rows flagged REVIEW.

![Delivery platform commission reconciliation](screenshots/delivery-commission-reconciliation.png)

## How to use

1. Download a workbook and open it in Microsoft Excel. Formulas calculate on open.
2. Start with the `Guide_Notes` sheet in each file.
3. Type only in the yellow cells. Blue cells are formulas; do not type over them.

## Workbook conventions

- Yellow cells are inputs. Blue cells are formulas.
- Differences are flagged and explained rather than hidden in totals.
- For a new month, copy the file, clear the yellow input cells, and update the dates, month titles and `Settings` values for the new month.

## Sample data

[`sample-data/treasury-sample.csv`](sample-data/treasury-sample.csv) is a three-row illustrative extract of the daily treasury layout (closing = opening + receipts − payments, chained day to day). It is not an import file for the workbooks, and its figures are independent of the workbook sample month.

## About the author

Ahmed Ezzat Ahmed is an accountant in Cairo, Egypt, working on restaurant financial reporting, revenue reconciliation, treasury and Excel systems.

- Portfolio: https://ahmedezzat72.github.io/
- LinkedIn: https://www.linkedin.com/in/ahmedezzat72/

These files are published as portfolio samples. Please contact the author before reusing or redistributing them commercially.
