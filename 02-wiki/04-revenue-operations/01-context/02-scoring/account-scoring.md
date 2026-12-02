---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-30
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://just-solve.com/ · 05-projects/complete-your-brain/history.md -->

**How well an account fits JustSolve, from 0 to 100, read from outside with nobody on a call.** The weights are our reading, built on 2026-11-30 from five named customers and the job ads of nine creditors, and re-derived after the first 20 closed deals, won and lost; scored end to end on four accounts that day, Cofidis Italia at 90, Edison at 78, Scalapay at 65 and a machinery maker that sells to companies at 15.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, **10** | Another EU country or the UK, **5** | Outside Europe, **0** |
| 2 | Industry | BNPL, consumer credit, subscriptions, **5** | Telecoms, energy, water, banks, ecommerce, **3** | Unrelated, **0** |
| 3 | Size | 10,000 active consumer customers or more, **25** | 1,000 to 10,000, **13** | Under 1,000, **0** |
| 4 | Their customers | Consumers paying instalments or bills of tens to a few hundred euros, **10** | Small businesses paying invoices, **5** | Large companies on negotiated terms, **0** |
| 5 | The role that opens the door | A head of collections or credit manager in the job for under a year, **10** | Present, **5** | Absent, **0** |
| 6 | The regulated tell | On the Banca d'Italia register of lenders or ARERA's list of sellers, with instalments or recurring bills, **20** | Recurring billing with no regulator, **10** | None, **0** |
| 7 | Funding or momentum | A round in the last six months, **10** | In the last twelve, **5** | Older or none, **0** |
| 8 | Hiring into the function | Several collection or credit roles open, **10** | One role, **5** | None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The headquarters country on the LinkedIn company page |
| Industry | The LinkedIn industry and the product pages |
| Size | Customer counts in the company's own releases and app store pages, or the headcount band as a proxy |
| Their customers | The pricing or product page: a checkout instalment, a consumer tariff, an invoice |
| The role that opens the door | LinkedIn people search on "collection", "recupero crediti", "credit manager" at the company, with the start date |
| The regulated tell | The Banca d'Italia register of financial intermediaries, ARERA's list of electricity and gas sellers |
| Funding or momentum | The company's press page and the funding press |
| Hiring into the function | The careers page and the job boards, "credit collection", "phone collector", "recupero crediti" |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
