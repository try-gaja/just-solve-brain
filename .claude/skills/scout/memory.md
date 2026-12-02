---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | home, solution and sector pages, guides, FAQ in JSON-LD, terms, privacy | curl -sL raw HTML, Astro server-rendered, about 46 reads; LinkedIn and press by Exa search and fetch | the Notion careers page renders client-side; LinkedIn by curl hits the login wall |
| 2026-11-30 | competitors | Murphy, InDebted, CreditSuite pages, agency price lists | curl -sL raw HTML, 15 reads; Exa for press, LinkedIn records and price pages | none |
| 2026-11-30 | audience | sector pages, customers' privacy notices, job ads, regulators | curl about 55 reads, Exa 8, Firecrawl jobs search 3 | the Notion careers page; two customer privacy paths answered 404 |
| 2026-11-30 | audience-deep | ARERA and Credit Village PDFs, job ads, Reddit | curl and pdftotext 16, Exa 14, Firecrawl search 4 and jobs search 2 | Reddit threads: Firecrawl scrape answers the site is not supported, excerpts only |
| 2026-11-30 | narrative | site proof blocks, release PDF, Meta and LinkedIn ad libraries | curl 24, Exa 9, Chrome 6 page reads | Playwright answered the browser is in use, not retried; the F6S page is behind a bot check |
| 2026-11-30 | voice | the inline stylesheet, the favicon logo, headlines, LinkedIn posts | curl about 27, Exa 5 | none; /brand and /press answer 404 |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
