# Can you trace a point from issue to retirement?

[Back to the README](../README.md) · [Previous: who funds points](02-who-funds-points.md) · [Next: adding a partner](04-adding-a-partner.md)

A well-run ledger can show where any point came from and where it went. Without that, audits, error fixes and partner disputes all turn into manual detective work.

## Why tracing breaks down

- Several tracing methods coexist after years of growth, with different property systems, pre-processors, partner feeds and one-off deals.
- Status codes differ by transaction type.
- Staff can modify posted transactions, so history is not fixed.
- Transfers, account merges and corrective adjustments lose their origin detail.

## What a ledger needs to record

1. Point of origin, including transfers and merges.
2. Intermediary pass-through detail, such as payment processors and brokers.
3. Every identifier any party assigns, such as folio and confirmation numbers.
4. Related transactions grouped consistently: base and bonus pairs, adjustments, cancellations.
5. Status for deferred-fulfillment transactions through their whole lifecycle.
6. A partner view, so a partner's activity can be reconciled on its own.
7. Context metadata, such as eligibility category and foreign spend amount.

## Design rules that help

- Written entries cannot be altered or deleted. Corrections arrive as new entries that point back at the old ones.
- Only authenticated and authorized sources can submit entries.
- Limit transaction and token types to a small set, for example three of each, so new rules deploy quickly.

## Question to ask

Pick one transferred or merged account and time how long it takes to rebuild the point's full history.

## See it in the example

[Step 3](01-the-example.md#step-3-the-refund-and-the-booking-cross) shows a reversal that is a new linked entry rather than an edit.
