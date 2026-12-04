---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Does a lender need 10,000 active customers or more before a pilot is worth running?
- [ ] Does the purchase at a utility or a telco need the director of Customer Operations to sign?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-collections/profile.md]]

- [ ] Head of collections is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/cfo/profile.md]]

- [ ] CFO or finance director is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/collections-operations-lead/profile.md]]

- [ ] Collections operations lead is our reading of who buys: is it right, and what would you change?

### [[01-foundations/01-identity/identity.md]]

- [ ] Was JustSolve founded in 2023, with the credit platform launched in Italy in 2025?
- [ ] Is the team eight people today, with twenty planned after the round?
- [ ] Are Sibill and ProKitchens customers, as the logo row of the home page shows?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the price a licence set on volumes and processes, never a share of what is recovered?
- [ ] Is the integration included in the licence, with no setup fee?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is the smallest sale a pilot of a few weeks on part of the portfolio?
- [ ] Is the hybrid model, software plus your operational support, sold as its own package?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Do the home page's +80%, -86% and 96% come from all customers, over which period?
- [ ] Does first to integrate PEC mean first among collection platforms in Italy, and since when?

### [[02-wiki/01-product-marketing/01-context/05-product/product-features.md]]

- [ ] Is Russell, the voice agent, live for every customer today?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Murphy, InDebted and CreditSuite the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
