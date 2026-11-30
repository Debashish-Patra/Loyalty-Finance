# How much of the close is manual, and where are the controls?

[Back to the README](../README.md) · [Previous: adding a partner](04-adding-a-partner.md) · [Next: program health metrics](06-program-health-metrics.md)

In a program that has grown faster than its systems, most of the month-end close is manual or semi-manual. Controls exist, but they lean on people.

## How a close typically runs

- Finance tracks close tasks in an offline file: adjusting journal entries, model updates and input reviews, variance commentary, forecast refresh, account reconciliations and control checks.
- A monthly operating statement on a modified cash basis is the baseline. Accounting adjustments under the revenue recognition standard are applied on top, using spreadsheet models.
- Inputs come from several systems: the loyalty platform, the general ledger and data warehouses.
- Results are packaged into a periodic financial reporting package.
- Payments to and from partners are executed and tracked by hand, and reconciling invoices to payments is manual.
- Finance raises IT tickets to get reports.

## Journal entries that are often manual

| Journal entry | What it covers |
| --- | --- |
| Hotel funding accrual | Funding earned from properties but not yet billed |
| Unprocessed stays accrual | Stays completed but not yet processed |
| Outstanding certificate adjustment | Free-night certificates issued and not yet used |
| Subsequent disbursements | Payments made after period end that relate to the period |
| Co-brand funding accrual | Funding earned from co-brand partners but not yet billed |
| Short-term and long-term split | Liability split by when it is expected to be redeemed |

These descriptions are plain readings of the entry names. Confirm them with an accountant.

## Controls

- Preventive controls stop a bad entry from posting. Detective controls find it afterwards. Healthy programs have both.
- Target controls: automated journal-entry feeds with validation before posting, review flags on unusual or high-impact servicing transactions, restricted submission sources, immutable entries, and automated tie-out between loyalty and finance systems.
- Where a loyalty platform and a finance layer both exist, the link between them needs its own preventive and detective controls.
- Weak controls tend to show up first in audit. Manual reconciliations, offline calculations and slow traceability to the point of origin are the usual causes.

## Question to ask

How many days does the close take, how many journal entries are keyed by hand, and how many controls would fail if one named person were out?

## See it in the example

[Step 5](01-the-example.md#step-5-finance-sees-the-whole-picture) shows the month-end tally. [Step 3](01-the-example.md#step-3-the-refund-and-the-booking-cross) shows how a late file turns into work for finance.
