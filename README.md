# Loyalty finance ready reckoner

A working reference for the finance side of a hotel loyalty program: how points are funded, recorded, reconciled and reported. It answers five practical questions, then adds a glossary, a process map, findings from a capability and vendor analysis, and a checklist for sizing up any program.

![The money loop: funding partners pay in through charge out, redemption hosts are paid through reimbursement, and the loyalty financial ledger records both and posts to the general ledger](assets/money-loop.svg)

## Contents

| Doc | What it covers |
| --- | --- |
| [1. Who funds point creation](docs/01-who-funds-points.md) | Charge out, funding sources and the link to member spend |
| [2. Tracing a point](docs/02-tracing-a-point.md) | What a ledger must record from issue to retirement |
| [3. Adding a partner](docs/03-adding-a-partner.md) | What must be configurable to avoid custom development |
| [4. The close and controls](docs/04-close-and-controls.md) | Manual journal entries, models and control gaps |
| [5. Program health metrics](docs/05-program-health-metrics.md) | The nine metrics and who owns them |
| [Glossary](docs/06-glossary.md) | Terms from loyalty accounting and operations |
| [The 15 processes](docs/07-processes.md) | Ledger, funding and integration, and reporting |
| [Capability and vendor findings](docs/08-capability-and-vendor-findings.md) | 117 capabilities, architecture, buy or build, roadmap |
| [Diagnostic checklist](docs/09-diagnostic-checklist.md) | Questions for a first conversation with a finance lead |
| [Limits and sources](docs/10-limits-and-sources.md) | What this reference does not cover |
| [Case study](docs/11-case-study-one-stay-one-card-one-award.md) | A fictional hotel, partner and member followed through earn, close, refund and award, batch versus near real time |

## How to read it

New to the topic? Read the [case study](docs/11-case-study-one-stay-one-card-one-award.md) first, then the five questions. It uses invented numbers throughout.

Each question page separates what the source documents say from points added from general practice. Plain-language metric definitions and accounting items marked as general should be checked with a finance professional before reuse.

## Repository layout

```text
loyalty-finance-ready-reckoner/
├── README.md
├── docs/
│   ├── 01-who-funds-points.md
│   ├── 02-tracing-a-point.md
│   ├── 03-adding-a-partner.md
│   ├── 04-close-and-controls.md
│   ├── 05-program-health-metrics.md
│   ├── 06-glossary.md
│   ├── 07-processes.md
│   ├── 08-capability-and-vendor-findings.md
│   ├── 09-diagnostic-checklist.md
│   ├── 10-limits-and-sources.md
│   └── 11-case-study-one-stay-one-card-one-award.md
└── assets/
    ├── money-loop.svg
    ├── case-1-cast.svg
    ├── case-2-timeline.svg
    ├── case-3-ledger.svg
    ├── case-4-cutoff.svg
    ├── case-5-refund.svg
    ├── case-6-saga.svg
    ├── case-7-economics.svg
    └── case-8-realtime-compare.svg
```

## Scope

Finance only. Tiers, earn and burn design, partnership economics and the member experience are not covered here.

## Privacy note

The four source files behind this reference are confidential to the program they describe and are not included. This repository is meant to stay private. Before making it public, remove anything that could identify the source program.
