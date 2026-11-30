# How fast can you add a partner without custom development?

[Back to the README](../README.md) · [Previous: tracing a point](03-tracing-a-point.md) · [Next: the close and controls](05-close-and-controls.md)

If every new partner needs code, growth is slow and expensive. The fix is configuration: set the partner up with rules and rates, not with a new build.

## Why it is usually slow

- Calculation logic is embedded in many processes and systems, with a different workflow per partner and scenario.
- Partner files arrive in batches under varying terms, and inbound data is not validated to one standard.
- Each partner type has its own invoice pre-processing.

## What must be configurable

| Area | Target capability |
| --- | --- |
| Charge out and reimbursement | Rates and terms set by partner, transaction type and time period |
| Timing | Real-time or scheduled, chosen per partner |
| Inbound data | One standard set of validation rules for external files |
| Rules | Configurable data rules and a small set of token and transaction types |
| Earn and redeem | A simplified framework for new engagements |
| Partner interface | A portal to post invoices and exchange charge-out information |
| Disputes | A dedicated queue that sorts disputes by type and routes urgent ones |
| Reversals | A rule for what happens when a reversal exceeds the member's balance |

## A practical onboarding sequence

1. Agree the commercial terms: what the partner pays, when, and for what.
2. Map the partner's activity to a token type and a transaction type.
3. Set rates and timing in configuration.
4. Validate sample files against the standard rules.
5. Test earn, reversal and redemption with the partner.
6. Go live, then reconcile the first invoice line by line.

## Question to ask

For the last partner added, how many systems changed and how many weeks passed between signed contract and first correct invoice?

## See it in the example

[Step 2](01-the-example.md#step-2-the-card-earns-points) introduces the bank's price per point. [Step 3](01-the-example.md#step-3-the-refund-and-the-booking-cross) shows why the reversal rule and the file timing are configuration choices.
