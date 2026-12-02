---
status: emergent
scope: company
description: "The accounts that are out, general and per segment"
last-reviewed: 2026-11-30
tags: [foundations, audience, icp]
related: []
---

# Exclusion rules

<!-- ground-default: observed: 2026-11-30 | status: active | trust: trusted | weight: 0.75 | source: https://just-solve.com/ · 05-projects/complete-your-brain/history.md -->

**An account is out when it does not hold its own consumer receivables at volume, or when its arrears are already a court's or a servicer's matter.** The account that passes every row and should still not be worked is the one that wants the whole process taken off its hands: it wants an agency, and JustSolve's own guide says when an agency fits better.

## General exclusions

All the rows are our reading, from the site's FAQs and the ICP.

| Exclusion | Fails when |
|---|---|
| A collection agency, servicer or debt buyer [HYPOTHESIS] | It works claims for third parties under article 115 of TULPS, or buys portfolios |
| Claims already sold or written off [HYPOTHESIS] | The arrears are assigned to a servicer or classed as bad debt |
| Too few claims to automate [HYPOTHESIS] | Fewer than a few hundred new overdue claims a month, read from the volumes the site sells on |
| No access to the case data [HYPOTHESIS] | The overdue cases cannot be exported from the billing or loan system, since the integration starts from them |
| Debtors outside Europe [HYPOTHESIS] | The creditor and its debtors sit outside the EU and the UK, where the GDPR set-up and the EU hosting are built |

## The instalment that did not go through exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Collection held by a partner [HYPOTHESIS] | A partner bank or a servicer contacts the customer on a failed instalment, under contract | "Who contacts the customer today when an instalment fails?" |
| Every plan approved by hand [HYPOTHESIS] | No payment plan can be agreed without a person, whatever the limits | "Can a plan within set limits be agreed without a person?" |
| Channels the contract forbids [HYPOTHESIS] | The customer terms exclude WhatsApp and SMS for payment reminders | "Which channels do your customer terms allow for reminders?" |

## Thousands of small unpaid bills exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| An exclusive agency contract [HYPOTHESIS] | Early arrears are handed to an agency under an exclusive contract running for more than a year | "Is your agency contract exclusive, and until when?" |
| Bills locked in the billing system [HYPOTHESIS] | The overdue bills of one cycle cannot be exported | "Can you export the overdue bills of one cycle as a file?" |
| Only the suspension stage worked [HYPOTHESIS] | The company acts only when it suspends the service, with no early contact to automate | "What happens between the due date and the suspension?" |

## Every case under the same rules exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| A tender not yet opened [HYPOTHESIS] | A public water company can buy only through a tender it has not scheduled | "Can you buy this by direct award or a framework, or only by tender?" |
| Debtor data kept on site [HYPOTHESIS] | The creditor's rules require debtor data on its own servers | "Must debtor data stay on your own servers?" |
| Arrears leave the team on day one [HYPOTHESIS] | A bank hands positions to a servicer from the first day past due | "At which day past due do positions leave your team?" |

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], who does fit
- `01-foundations/02-audience/02-segments/`, the segments these exclusions are written for
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], what only a conversation can settle
- [[01-foundations/01-identity/identity.md]], what the company refuses to be, as opposed to who it refuses to sell to
