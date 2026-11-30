# 2. Can you trace a point from issue to retirement?

[Back to the README](../README.md) · [Previous](01-who-funds-points.md) · [Next: adding a partner](03-adding-a-partner.md)

In the source program, only partly. Simple cases could be traced. Transfers, account mergers and corrective adjustments could not be traced back to full origin detail without manual work.

## Why tracing broke down

- Several tracing methods coexisted because of multiple property systems, pre-processors, growing numbers of partner feeds and one-off arrangements.
- Status codes differed by transaction type.
- Agents and operations staff could modify posted transactions, so history was not fixed.
- Audit traceability to the point of origin was manual and slow.

## The seven things a ledger needs to record

1. Point of origin, including transfers and merges.
2. Intermediary pass-through detail, such as payment processors and brokers.
3. Every identifier any party assigns, such as folio and confirmation numbers.
4. Related transactions grouped consistently: base and bonus pairs, adjustments, cancellations.
5. Status for deferred-fulfillment transactions through the whole lifecycle.
6. A partner view, so a co-brand partner's activity can be reconciled on its own.
7. Context metadata, such as eligibility category and foreign spend amount.

## Design rules the target state adopted

Written entries cannot be altered or deleted. Only authenticated and authorized sources can submit entries. Transaction and token types are limited to about three of each so new rules deploy quickly.

## What to ask

Pick one transferred or merged account and time how long it takes to rebuild the point's full history.
