# 4. How much of the close is manual, and where are the controls?

[Back to the README](../README.md) · [Previous](03-adding-a-partner.md) · [Next: program health metrics](05-program-health-metrics.md)

In the source program, most of the close was manual or semi-manual, and the controls worked but leaned on people. The documents do not give a percentage.

## How the monthly and quarterly close ran

- Finance tracked close tasks in an offline file: adjusting journal entries, model updates and input reviews, variance commentary, forecast refresh, account reconciliations and control checks.
- A monthly program operating statement on a modified cash basis was the baseline. Accounting adjustments under ASC 606 were applied on top of it, using several spreadsheet models.
- Inputs came from several systems, including the loyalty platform, the general ledger and two data warehouses.
- Each quarter the results were packaged into a financial reporting package.
- Payments to and from partners were executed and tracked by hand, and reconciling invoices to payments was manual.
- Finance raised IT tickets to get reports.

## Time-intensive manual or semi-manual journal entries

| Journal entry | What it covers |
| --- | --- |
| Hotel funding accrual | Funding earned from properties but not yet billed |
| Unprocessed stays accrual | Stays completed but not yet processed |
| Outstanding certificate adjustment | Free-night certificates issued and not yet used |
| Subsequent disbursements | Payments made after period end that relate to the period |
| Co-brand funding accrual | Funding earned from co-brand partners but not yet billed |
| Short-term and long-term split | Liability split by when it is expected to be redeemed |

The descriptions in the second column are a plain reading of the entry names. Confirm them with an accountant.

## Controls

- A review of internal controls over financial reporting in 2019, triggered by a material weakness, led to new and formalized controls, completed in Q2 2020. Controls were then rated effective but still contained many manual steps such as offline reconciliations and reviews.
- Target controls: automated journal-entry feeds with validation before posting, flagging of unusual or high-impact servicing transactions for review, restricted submission sources, immutable entries, and automated tie-out between loyalty and finance systems.
- Where a core loyalty platform and a finance layer both exist, the sync between them needs its own preventive and detective controls. The documents call this the integral risk.

## What to ask

How many days does the close take, how many journal entries are keyed by hand, and how many controls would fail if one named person were out?
