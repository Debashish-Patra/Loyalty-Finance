# 3. How fast can you add a partner without custom development?

[Back to the README](../README.md) · [Previous](02-tracing-a-point.md) · [Next: the close and controls](04-close-and-controls.md)

In the source program, slowly. Changing a control or supporting a new engagement scenario usually needed custom development. The fix is configuration, and the documents describe what has to become configurable.

## Why it was slow

- Calculation logic sat inside many processes and systems, with a different workflow for each partner and scenario.
- Partner files arrived in batches under varying terms, and validation of inbound data was not standardized.
- Each partner type had its own invoice pre-processing.

## What must be configurable

| Area | Target capability |
| --- | --- |
| Charge-out and reimbursement | Rates and terms set by partner, transaction type and time period |
| Timing | Real-time or scheduled, chosen per partner |
| Inbound data | One standard set of validation rules for external files |
| Rules | Configurable data rules and a small set of token and transaction types |
| Earn and redeem | A simplified framework for new engagements |
| Partner interface | A portal to post invoices and exchange charge-out information |
| Disputes | A dedicated queue that sorts disputes by type and routes urgent ones |

## What to ask

For the last partner added, how many systems changed and how many weeks passed between signed contract and first correct invoice?
