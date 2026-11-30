# Loyalty finance: a plain-English reference

How points are funded, recorded, reconciled and reported in a hotel loyalty program, and what it takes to implement a platform for it. Written so that anyone can follow it, with one small example that links to every concept.

![The money loop: funding partners pay in through charge out, redemption hosts are paid through reimbursement, and the loyalty financial ledger records both and posts to the general ledger](assets/money-loop.svg)

## Start here

Read [the example](docs/01-the-example.md). It follows one member through a stay, a card purchase, a refund and a free night, and links each step to the page that explains it.

## Contents

| Page | What it covers |
| --- | --- |
| [1. The example](docs/01-the-example.md) | One member, five steps, with links to every concept |
| [2. Who funds points](docs/02-who-funds-points.md) | Charge out, funding sources and the link to member spend |
| [3. Tracing a point](docs/03-tracing-a-point.md) | What a ledger must record from issue to retirement |
| [4. Adding a partner](docs/04-adding-a-partner.md) | What must be configurable to avoid custom development |
| [5. The close and controls](docs/05-close-and-controls.md) | Manual journal entries, models and control gaps |
| [6. Program health metrics](docs/06-program-health-metrics.md) | The common metrics and who owns them |
| [7. The processes](docs/07-processes.md) | The 15 processes in three components |
| [8. Implementing a platform](docs/08-implementation.md) | What it involves, why it is desired, and how to stage it |
| [9. Diagnostic checklist](docs/09-diagnostic-checklist.md) | Questions for a first conversation with a finance lead |
| [10. Glossary](docs/10-glossary.md) | Terms from loyalty accounting and operations |
| [11. About this guide](docs/11-about-this-guide.md) | Scope and caveats |

## Repository layout

```text
loyalty-finance-reference/
├── README.md
├── docs/
│   ├── 01-the-example.md
│   ├── 02-who-funds-points.md
│   ├── 03-tracing-a-point.md
│   ├── 04-adding-a-partner.md
│   ├── 05-close-and-controls.md
│   ├── 06-program-health-metrics.md
│   ├── 07-processes.md
│   ├── 08-implementation.md
│   ├── 09-diagnostic-checklist.md
│   ├── 10-glossary.md
│   └── 11-about-this-guide.md
└── assets/
    ├── money-loop.svg
    ├── ex-1-rules.svg
    ├── ex-2-timeline.svg
    ├── ex-3-money-flow.svg
    ├── ex-4-batch-vs-realtime.svg
    ├── ex-5-award-saga.svg
    ├── two-systems.svg
    └── implementation-roadmap.svg
```

## Scope

Finance only. Member-facing topics are not covered here. All names and numbers in the example are invented.
