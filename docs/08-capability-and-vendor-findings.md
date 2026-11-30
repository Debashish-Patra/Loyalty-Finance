# What the capability analysis and vendor work found

[Back to the README](../README.md) · [Previous](07-processes.md) · [Next: diagnostic checklist](09-diagnostic-checklist.md)

The capability workbook lists 117 future-state capabilities. About 88% were either net new (49) or needed significant enhancement (54). Only 14 needed some enhancement, and none were rated as already adequate.

Priority: 57 high (immediate need), 53 medium (mid-term), 7 low (longer term). By component: funding and financial integration 47, ledger 38, reporting 32. Financial close and reporting was the single largest topic, with 16.

## Capabilities by guiding principle

| Guiding principle | Capabilities |
| --- | --- |
| Enhanced controls with transaction transparency | 41 |
| Next-generation analytics and reporting | 25 |
| Technology strategy to scale with program expansion | 24 |
| Process automation that minimizes manual effort | 21 |
| Migrated data that keeps legacy information | 5 |
| Loyalty finance and operations buy-in | 1 |

The reading: controls and transparency drove more requirements than automation did. Programs often sell a finance project as automation, but the documents suggest auditability was the bigger need.

## Architecture conclusion

- A core loyalty platform manages balances, debits and credits well but did not have the finance sophistication needed in any product assessed.
- The recommended design adds a financial management layer: a central sub-ledger with an accounting rules engine that creates journal entries into the general ledger.
- The core loyalty platform stays the system of record for member currency and accounts. The finance layer is the system of record for financial transactions. The two sync through an event hub with controls on the sync.
- Analytics sits on one financial repository, reusing reporting and analytical tools the company already owned.

## Buy or build

- Options were three enterprise accounting-hub products and a custom build, scored on eight attributes: capability, scalability, consistency and performance, vendor R&D, customization needed, cost, timeline, and support.
- Every option needed custom integration. Even the leading product needed custom work for charge out and reimbursement.
- Custom build looked like a large effort with scalability risk. One product was not cloud-based, which conflicted with a cloud-first strategy. The two largest vendors cost more but offered the most flexibility.
- Estimated implementation was 9 to 18 months for all options, at a cost band of two or three dollar signs. No figures were given.
- Blockchain was assessed as a custom ledger and set aside: few large loyalty programs use it, it needs scarce skills, and posting to the general ledger would still need automation tools.

## Implementation approach

1. A proof of concept of about 8 weeks, covering data conversion and integration.
2. Phased delivery in an agile pattern: plan and design, sprint, integrate, test and deploy, optimize, repeated per phase.
3. Internal control changes formalized before go-live, followed by system integration testing, user acceptance testing, history conversion and a stabilization period.
4. Alongside: vendor demos, an RFP, a business case, and leadership alignment.

## Cost drivers

Investment: licenses, maintenance, storage, integration and complex accounting rules. Organizational: program management, process redesign, control redesign and training.
