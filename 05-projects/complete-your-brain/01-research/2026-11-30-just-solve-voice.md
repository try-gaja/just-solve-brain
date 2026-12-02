---
status: emergent
scope: company
description: "JustSolve voice evidence from 31 public sources"
last-reviewed: 2026-11-30
tags: [research, onboarding]
related: []
---

# JustSolve, voice from public sources

Fetched 2026-11-30, 31 sources (26 raw HTML and file reads with curl, 5 Exa calls). Site facts: curl on the server-rendered HTML, the stylesheet is inline in the page (4 style blocks), so no linked CSS file exists. LinkedIn facts come from Exa (login wall for curl, see the company file). Cross-check with the scraper's branding format was not run: the files were read directly and no disagreement needed resolving.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Logo
- Mark: a square tile filled #C1FF72 (lime) holding a black glyph, drawn as inline SVG at 22px in the header, followed by the word "JustSolve" in the logo font at 22.6px, weight normal, letter-spacing -0.025em, text colour = foreground · observed · https://just-solve.com/ (header markup) · 2026-11-30 · curl
- Logo file: https://just-solve.com/favicon.svg (32x32, fills #C1FF72, black and white; 8,607 bytes). The same file is the `logo` of the schema.org Organization · said · https://just-solve.com/ (JSON-LD) · 2026-11-30 · curl
- Wordmark is live text (class `font-logo`, family Bricolage Grotesque Variable), not an image file · observed · https://just-solve.com/ · curl
- No press kit, brand page or media page: /brand and /press return HTTP 404, the sitemap (43 URLs) lists none · observed · https://just-solve.com/brand, https://just-solve.com/press, https://just-solve.com/sitemap-0.xml · 2026-11-30 · curl
- LinkedIn company logo is served as `just_solve_logo` 200x200 · reported (aggregated record) · https://linkedin.com/company/just-solve · 2026-11-30 · Exa search

Colours (counted in the inline stylesheet of the home page, 123,698 characters in the main block)
- Tokens, light: --background #fcfcfc, --foreground #0a0a0a, --primary #c1ff72, --primary-border #c1ff72, --primary-foreground #000000e6, --muted #f5f5f5, --muted-foreground #626262, --accent #f5f5f5, --accent-foreground #0a0a0a · observed · https://just-solve.com/ · curl
- Tokens, dark: --background #0a0a0a, --foreground #fafafa, --primary #c1ff72, --primary-foreground #000000e6, --muted #262626, --muted-foreground #a1a1a1, --accent #262626, --accent-foreground #fafafa · observed · same
- Hex frequency in the stylesheet: #fafafa 10, #fff 7, #c1ff72 6, #262626 5, #0a0a0a 5, #7ccf00 3, #2b7fff 3, #00c950 3, #171717 3, then pairs: #d8f999, #ecece7, #008236, #7c86ff, #ffb86a, #ecfcca, #497d00, #ff6900, #006bf4, #6c3dee, #403084, #e73b63, #c10007, #8e51ff, #b5f562 · observed · same
- Reading: #c1ff72 is the one brand colour, the same in light and dark tokens and in the logo tile; its neighbours #d8f999, #ecfcca, #b5f562, #7ccf00, #497d00 are lighter or darker greens that appear two or three times. Text is #0a0a0a on light and #fafafa on dark; greys #f5f5f5, #262626, #626262, #a1a1a1 are the neutral scale. The blues, purples, reds and oranges (#2b7fff, #6c3dee, #e73b63, #ff6900, #c10007) repeat only twice or three times and belong to product-screenshot status chips and charts, not to the brand · observed (count) · same
- The neutral tokens (#0a0a0a, #fafafa, #f5f5f5, #262626, #626262, #a1a1a1) are the values of the Tailwind neutral palette as shipped with shadcn-style UI kits, while the primary #c1ff72 is custom: the neutrals are kit defaults, the brand colour is the one theme decision · observed · same
- Section backgrounds use generated gradient images named gradient-forest, gradient-aurora, gradient-plum, gradient-teal (webp, 1200x1200), the hero uses a product screenshot `hero-showcase` (webp) · observed · https://just-solve.com/ · curl

Typefaces
- Heading and logo: Bricolage Grotesque Variable, `@font-face` weight range 400 to 500, file /_astro/bricolage-grotesque-latin-opsz-wght.DCLuwPsq.woff2 (class `.font-heading` and `.font-logo`, optical size axis used at 14 for the logo) · observed · https://just-solve.com/ · curl
- Body: Inter Variable, weight range 400 to 600, file /_astro/inter-latin-wght-400-600.Bkdoxx_4.woff2, fallback sans-serif; weights declared in CSS: 400, 500, 600 · observed · same
- Mono: system stack ui-monospace, SFMono-Regular, Menlo · observed · same

Do and do not
- "Forget outdated processes and aggressive collectors." · said · https://www.linkedin.com/company/just-solve/posts/ · 2026-11-30 · Exa fetch
- "Not more aggressive. More intelligent." (company post 2026-03-25) · said · https://www.linkedin.com/posts/just-solve_this-is-a-short-carousel-of-broken-things-activity-7442575266352091136-obMh · Exa search
- The copy avoids threatening language: the debtor example message reads "Ciao Marco, la fattura V01-26007 (€3.840) è scaduta da 32 giorni. Possiamo aiutarti a saldarla oggi?" (informal "Ciao", first name, a question, no threat) · said · https://just-solve.com/recupero-crediti-intelligenza-artificiale · 2026-11-30 · curl

Voice principles
- "Wrong tone": "In debt collection, communication matters: the wrong tone can be the difference between a reply and complete silence." and "the WhatsApp message feels natural, the email has the right level of formality, and the SMS gets straight to the point." · said · https://www.linkedin.com/posts/just-solve_justsolve-uses-omnichannel-communication-activity-7470418259872313344-edTK (2026-06-10) · Exa search
- The product promise on tone: "con il tono del tuo brand" (IT) / "in your brand's tone of voice" (EN), and "Gli agenti lavorano da soli, ma tono, regole e limiti li decidi tu." / "The agents work on their own, but you set the tone, the rules and the limits." · said · https://just-solve.com/ and https://just-solve.com/en · 2026-11-30 · curl
- FAQ: "Posso decidere come comunica l'AI?" "Sì, puoi definire tono, regole e limiti delle comunicazioni, così gli agenti operano sempre secondo le tue policy." · said · https://just-solve.com/ (FAQ, JSON-LD) · curl
- Stance on collection: "An industry that forgot there's a human being on both sides of every unpaid invoice." and "People feel humiliated instead of helped." · said · company post 2026-03-25 (URL above)
- Empathy as a claim: Russell the voice agent "handles [complex cases] with empathy, reasoning, and escalation to our legal team when needed." · said · https://www.linkedin.com/posts/just-solve_meet-russell-our-ai-voice-agent-activity-7463217378433118209-W_Xm (2026-05-21) · Exa search
- Register of the site: second person singular informal in Italian ("i tuoi crediti", "il tuo team"), short declaratives with a full stop ("Spendi meno. Recupera di più.", "Agenti autonomi. Controllo totale.", "Prezzi prevedibili"), the three-line promise "Recuperi di più, spendendo meno." · observed · https://just-solve.com/ · curl
- Humour and plain colloquial register on LinkedIn: "Did you know dinosaurs went extinct because they didn't pay their debts on time? Ok, that's not true." (2026-04-28); "Ok, that's not true." · said · company page post list, https://www.linkedin.com/company/just-solve/posts/ · Exa fetch

Not found: a written brand guide, a press kit, Pantone or colour names from the company, a logo clear-space rule

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

Main tagline and public phrase
- "Superpoteri alla gestione del credito" (home H1, IT) · said · https://just-solve.com/ · 2026-11-30 · curl
- "Superpowers for credit management" (home H1, EN) · said · https://just-solve.com/en · curl
- Home subhead IT: "JustSolve automatizza l'intero ciclo del credito con agenti AI che contattano, negoziano e recuperano 24/7. Recuperi di più, spendendo meno." · said · https://just-solve.com/ · curl
- Home subhead EN: "JustSolve automates the entire credit cycle with AI agents that contact debtors, negotiate and recover around the clock. Recover more, spend less." · said · https://just-solve.com/en · curl
- Footer line IT: "La gestione e il recupero crediti ripensati con l'AI." · said · https://just-solve.com/ · curl (the company file recorded it with the brand name before it: "JustSolve La gestione...")
- Footer line EN: "Credit management and debt recovery, reimagined with AI." · said · https://just-solve.com/en · curl
- Page title IT: "JustSolve | Software per il recupero crediti con AI"; EN: "JustSolve | Debt Collection Software with AI" · said · both home pages · curl
- LinkedIn About opener: "Forget outdated processes and aggressive collectors." · said · https://www.linkedin.com/company/just-solve/posts/ · Exa fetch
- Home section lines IT, in order: "I crediti scaduti sono un problema. Gestirli non dovrebbe esserlo." / "Una fattura scaduta, gestita dall'inizio alla fine." / "Un unico sistema per gestire ogni credito." / "Agenti autonomi. Controllo totale." / "Per ogni tipo di credito, settore e volume." / "Spendi meno. Recupera di più." / "Pronto a potenziare il tuo team crediti?" · said · https://just-solve.com/ · curl
- Same lines EN: "Overdue receivables are a problem. Managing them shouldn't be." / "One overdue invoice, handled from start to finish." / "One system to manage every receivable." / "Autonomous agents. Total control." / "For every type of debt, sector and volume." / "Spend less. Recover more." / "Ready to supercharge your credit team?" · said · https://just-solve.com/en · curl
- Six verbs of the cycle, IT: Contatta, Comprende, Negozia, Recupera, Avvia l'azione legale, Analizza; EN: Contact, Understand, Negotiate, Recover, Take legal action, Analyse · said · both home pages · curl
- Announcement banner: "Abbiamo raccolto 3,7 milioni di euro per rivoluzionare la gestione del credito con l'IA." · said · https://just-solve.com/ · curl
- Round post: "Debt collection has long been an industry left behind by technology. We're here to change that. And it's going to be big." · said · https://www.linkedin.com/posts/just-solve_37-million-to-build-the-ai-native-infrastructure-activity-7505904933024571392--42C (2026-09-16) · Exa search
- Ad copy of the Meta and LinkedIn libraries: not read here, see the narrative evidence file if one exists

Website headlines, Italian H1 then subhead (EN H1 and subhead in the conflicts block only where they differ in meaning)
- /software-recupero-crediti: "Il software di recupero crediti che lavora al posto del tuo team" / "JustSolve riunisce in un'unica piattaforma contatti multicanale, negoziazione, piani di pagamento e azioni legali. Gli agenti AI gestiscono le attività di routine; tu mantieni il controllo su regole e pratiche." · said · curl · 2026-11-30. EN /en/debt-collection-software: "The debt collection software that works in place of your team"
- /recupero-crediti-intelligenza-artificiale: "Agenti di intelligenza artificiale per recuperare i tuoi crediti" / "Gli agenti JustSolve dialogano con i debitori su ogni canale, 24 ore su 24, con il tono della tua azienda. Negoziano, propongono piani di pagamento e ricordano ogni promessa." · said · curl. EN /en/ai-debt-collection: "Artificial intelligence agents to recover your receivables"
- /solleciti-automatici-fatture: "Solleciti di pagamento automatici per le fatture scadute" / "Smetti di rincorrere le fatture una per una. JustSolve invia i solleciti al momento giusto, sul canale giusto, e segue il cliente fino al pagamento o a un piano di rientro." · said · curl. EN /en/automated-invoice-reminders: "Automated payment reminders for overdue invoices"
- /recupero-crediti-stragiudiziale: "Recupero crediti stragiudiziale, gestito da agenti AI" / "Dal primo sollecito al piano di rientro, fino alla diffida: JustSolve automatizza la fase stragiudiziale e porta ai tuoi legali solo le pratiche che lo richiedono." · said · curl
- /automazione-credit-management: "Automazione del credit management per team crediti ambiziosi" / "Riduci il lavoro manuale e gestisci portafogli sempre più grandi senza moltiplicare il team. Un'unica piattaforma, con i dati delle pratiche sempre sotto controllo." · said · curl. EN /en/credit-management-automation: not read (budget), URL in sitemap
- /recupero-crediti-credito-al-consumo: "Recupero delle rate insolute nel credito al consumo e nel BNPL" / "Nel credito rateale sono i primi giorni di ritardo a decidere quanto recuperi. Gli agenti JustSolve intervengono subito, su ogni canale, con un tono che protegge il rapporto con il cliente." · said · curl. EN: "Debt collection for consumer credit and BNPL instalments"
- /recupero-crediti-telecomunicazioni: "Recupero crediti telco: insoluti di piccolo importo, a qualsiasi volume" / "Nelle telco gli insoluti sono tanti e di piccolo importo: se ogni pratica richiede un operatore, il costo si mangia il recupero. Gli agenti JustSolve gestiscono i volumi, il tuo team solo le eccezioni." · said · curl. EN: "Telecom debt collection and recovery, at any volume"
- /recupero-crediti-utilities: "Gestione insoluti e morosità per le utilities di luce e gas" / "Nelle utilities la morosità è diffusa, stagionale e riguarda servizi essenziali. Gli agenti JustSolve distinguono chi è in difficoltà da chi può pagare e propongono a ciascuno la strada giusta, con ogni passaggio tracciato." · said · curl. EN: "Utility debt recovery and arrears management for energy and gas"
- /recupero-crediti-servizio-idrico: "Gestione del credito e della morosità nel servizio idrico" / "Nel servizio idrico la morosità è spesso ancora gestita a mano, o da concessionari diversi con regole diverse. JustSolve porta un unico processo, tracciato e uguale per tutti gli utenti." · said · curl. EN: "Arrears and credit management for water services"
- /recupero-crediti-banche: "Gestione degli insoluti per banche e servizi finanziari" / "Rate scadute, scoperti e finanziamenti in ritardo vengono gestiti nelle fasi precoci da agenti AI che seguono le tue regole. Il tuo team segue le eccezioni e ai legali arrivano solo le pratiche che servono." · said · curl. EN: "Arrears management for banks and financial services"
- /societa-recupero-crediti-o-software: "Società di recupero crediti o software: quale scegliere" / "Un confronto pratico per aziende con molti crediti da gestire: come lavorano una società di recupero e un software, quanto costano e quando conviene l'una o l'altro." · said · curl
- /piano-di-rientro-dilazione-pagamento: "Piano di rientro e dilazione di pagamento: come proporlo e gestirlo" / "Per il creditore: quando una dilazione conviene più di un'azione legale, cosa deve contenere l'accordo e come evitare che il piano salti alla prima rata." · said · curl
- /contatti: "Hai crediti da recuperare?" / "Raccontaci cosa gestisci oggi. Ti mostreremo come JustSolve può automatizzare il processo e aiutarti a recuperare di più, senza aumentare il lavoro operativo." · said · curl. EN /en/contact: "Have receivables to recover?"
- Not read for H1 (budget): /sollecito-pagamento-fattura, /come-scegliere-software-recupero-crediti, /diffida-di-pagamento-messa-in-mora, /dso-giorni-medi-di-incasso, /recupero-crediti-stragiudiziale EN counterpart, and the EN guide pages; titles of the guides are in the footer of the home pages

Not found: a public one-line "public phrase" other than the footer line; a dedicated brand-line page

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

Posts of the company page (author "JustSolve"), from the list on the company record and the full post text. Dates are post dates.
- Group, the problem (what is broken in collection): "Debt collection is one of the most necessary industries in the world. It's also one of the most hated." (2026-03-25); "Debt collection agencies haven't changed in decades. And somehow, everyone just accepted it? Well, we didn't. Round 1 starts here" (2026-04-08); "Did you know: late payments cost businesses billions every year? Yet most companies just... accept this" (2026-04-02); "Did you know: debt collection is 5,000 years old?" (2026-04-16); "Did you know dinosaurs went extinct because they didn't pay their debts on time?" (2026-04-28); Italian cash-flow guide post "I ritardi di pagamento stanno compromettendo il cash flow della tua azienda?" (2026-04-01) · said · https://www.linkedin.com/company/just-solve/posts/ and the post URLs above · Exa fetch and search
- Group, the offer (what JustSolve does and how): Russell the AI voice agent (2026-05-21); "Dear Sir/Madam" omnichannel tone post (2026-06-10); "Credit management shouldn't require more people or more manual work. JustSolve connects your credit data, understands every case, and coordinates the recovery process across all channels" (2026-09-23); the round post "from omnichannel outreach, to case management and real-time reporting, so organizations can recover more, spend less, and scale without adding headcount" (2026-09-16) · said · same
- Group, the people (founders, team, hiring, events): "Small teams + AI = massive leverage." (2026-05-07); "From lawyer to entrepreneur, our founder's path has been anything but traditional." (2026-05-25); the ZNEXT "No Playbook" panel (2026-05-27); ZeroUno 2026 speaker announcement (2026-06-05); the round, with a Vento and investors thanks (2026-09-16) · said · same
- Count over the 13 company-page posts listed 2026-03-25 to 2026-10-01 (the list may not be complete): the problem 6, the offer 4 (including the round and the 2026-10-01 post that quotes the pivot), the people 5 where a post belongs to two groups it is counted in both · observed (count made on the list) · https://www.linkedin.com/company/just-solve/posts/
- Recurring numbers used as proof: "2M+ claims", "~1,000 debtor conversations a day", "3x quarter-over-quarter growth", "zero increase in operational costs", ">80% recovery rate for our clients" · said · company post 2026-05-07 and Trombetta post 2026-03-25 (https://www.linkedin.com/posts/alberta-trombetta_fun-fact-we-didnt-start-by-building-an-activity-7442548996830621696-3RPp). No source is named for any of them · said (unsourced)

Founder viewpoints
- Alberta Trombetta speaks as herself, in first person, and as CEO. Her subjects: leaving law to found (2026-03-31), "I have never closed a deal by focusing on the deal." (2026-03-19, relationships as a compounding asset), hiring ("Hire for who people are, not only for what they know." "rockstars are rockstars everywhere", 2026-04-08), "fall in love with your Tuesdays" (third lesson from building JustSolve, 2026-04-23), the pivot from legal disputes and arbitration to debt recovery (2026-03-25), Italy as a place to build (2026-06-10), "Che problemi stai risolvendo oggi?" (2026-08-21, Italian first, English in the comments), the EU Inc panel and Italian employment law (2026-10-22), farewell to a former colleague (2026-10-07), the round announcement (2026-09-16), podcasts (2026-10-02) · said · post URLs in the Sources table · Exa search and fetch
- Francesco Manicardi posts as himself on engineering and AI tools, not on collection: failure cases of frontier models (2026-07-20), vibecoding dependencies (2026-05-13), a request for an end-to-end test product (2026-05-08), a logic riddle (2026-04-29), the SDR internship hiring post (2026-05-12), the round post in the first person ("When me and Alberta Trombetta started out, I thought product meant everything and distribution would be easy. Being a founder means looking back at how stupid you were last month, every month.", 2026-09-16) · said · https://www.linkedin.com/in/francesco-manicardi and https://www.linkedin.com/feed/update/urn:li:activity:7505906846159990784 · Exa fetch and search
- Other team members who post about the company: Luca Maistrello (round announcement), a team member writing as "the only Viet woman on the team" (2026-09-16); both appear as reposts on Trombetta's profile · observed · https://www.linkedin.com/in/alberta-trombetta · Exa fetch
- The company page reshares and writes: it publishes its own copy (Russell, tone, carousels), and the founders' posts are not mirrored on it word for word; the company page links to a Trombetta episode and to the round, so it both writes and reshares · observed · https://www.linkedin.com/company/just-solve/posts/ · Exa fetch
- Roles the record names, for the proposal half: CEO and co-founder (Trombetta), CTO and co-founder (Manicardi), a Founding Design Engineer (Alberto Toso), sales development interns hired 2026-05, key hires announced in sales, tech, product, marketing and operations · said / reported · https://www.linkedin.com/company/just-solve/posts/ and the company file

Not found: a written pillar or content plan; a blog or articles on the site apart from the guide pages (the site holds 6 Italian and 6 English guide pages that act as articles, no dates shown)

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Angles that recur inside each group, from the post text
- Problem: the industry is old and hated (5,000 years, "most hated", "haven't changed in decades"); late payment costs; aggressive collection hurts both sides · said · posts of 2026-03-25, 04-02, 04-08, 04-16 · Exa search
- Offer: one platform, many channels, tone per channel ("WhatsApp natural, email formal, SMS direct"); an AI voice agent connected to live data; connected data to coordinated recovery across channels, no more headcount · said · posts of 2026-05-21, 06-10, 09-23
- People: a small mixed team ("A strategist, a writer, a musician, a lawyer, and an engineer."); underdog founders and the pivot story ("€20K left in the bank. Almost €200K in revenue six months later."); building in Italy and Europe (panels, EU Inc) · said · posts of 2026-05-07, 2026-05-25, 2026-10-01, 2026-10-22
- Website guide pages as problem and offer content: "Diffida di pagamento e messa in mora", "DSO: giorni medi di incasso", "Sollecito di pagamento fattura", "Come scegliere un software di recupero crediti", "Società di recupero crediti o software", "Piano di rientro e dilazione di pagamento" (EN: Formal payment demand letter, DSO, Overdue invoice reminders, How to choose debt collection software, Collection agency or software, Payment plans) · said · footer of https://just-solve.com/ and https://just-solve.com/en · curl

Cadence, formats and language
- Company page, 2026-03-25 to 2026-10-01: 15 posts seen (03-25, 04-01, 04-02, 04-08, 04-16, 04-28, 05-07, 05-21, 05-25, 05-27, 06-05, 06-10, 09-16, 09-23, 10-01 as reshared by the page), about 1 post a week from late March to early June, nothing listed between 2026-06-10 and 2026-09-16, then three in the round window. The sample is what the aggregator returns, so gaps may be missing posts · observed (count) · https://www.linkedin.com/company/just-solve/posts/ · Exa fetch
- Trombetta, posts seen: 03-19, 03-25, 03-31, 04-08, 04-23, 06-10, 08-21, 09-16, 10-02, 10-07, 10-22 (11 in 7 months, about 1 every 2.5 weeks, with a burst of 4 in the 2.5 weeks of March and April, a numbered series "lessons from building JustSolve" with a "third lesson" 2026-04-23) · observed (count) · Exa search and fetch
- Manicardi, own posts seen: 04-29, 05-08, 05-12, 05-13, 07-20, 09-16 (6 in 5.5 months, about 1 a month, mostly shares of his own text) · observed (count) · https://www.linkedin.com/in/francesco-manicardi · Exa fetch
- Language: the company page and both founders write in English; Italian appears in the cash-flow guide post (2026-04-01), in the Italian copy of the round (a comment, 2026-09-16) and in Trombetta's "ITA first, ENG in the comments" post (2026-08-21) · observed · post URLs
- Formats named in the posts: text posts, carousels ("Swipe to see how we got here" 2026-04-16; "This is a short carousel of broken things" in the 2026-03-25 URL), a video clip (the 2026-05-25 podcast post carries a video thumbnail), podcast episodes, a downloadable guide (see funnel), event announcements, hiring posts · observed · post URLs

Verbatim openings, company page
- "Debt collection is one of the most necessary industries in the world. It's also one of the most hated." (2026-03-25)
- "Did you know: debt collection is 5,000 years old?" (2026-04-16)
- "What if your best debt collector never sleeps, never has a bad day, and handles every call with the same energy, every single time?" (2026-05-21)
- "Ever received a WhatsApp that starts with "Dear Sir/Madam"?" (2026-06-10)
· said · https://www.linkedin.com/posts/just-solve_this-is-a-short-carousel-of-broken-things-activity-7442575266352091136-obMh, https://www.linkedin.com/posts/just-solve_debt-collection-is-ancient-but-we-have-a-activity-7450463912451354625-BB91, https://www.linkedin.com/posts/just-solve_meet-russell-our-ai-voice-agent-activity-7463217378433118209-W_Xm, https://www.linkedin.com/posts/just-solve_justsolve-uses-omnichannel-communication-activity-7470418259872313344-edTK · Exa search

Verbatim openings, Alberta Trombetta
- "I have never closed a deal by focusing on the deal." (2026-03-19)
- "Fun fact: we didn't start by building an agentic debt collection company." (2026-03-25)
- "When I left law to become a founder, everyone assumed I had a plan. I didn't." (2026-03-31)
- "Let me tell you the secret behind JustSolve: I wake up every day at 4 AM, take three ice baths, and start building. Just kidding:)" (2026-04-08)
- "Be honest with yourself: do you want to build a company, or do you want one built for you?" (2026-04-23)
· said · https://www.linkedin.com/posts/alberta-trombetta_i-have-never-closed-a-deal-by-focusing-on-activity-7440361189559390208-eECW, https://www.linkedin.com/posts/alberta-trombetta_fun-fact-we-didnt-start-by-building-an-activity-7442548996830621696-3RPp, https://www.linkedin.com/posts/alberta-trombetta_when-i-left-law-to-become-a-founder-everyone-activity-7444686775312113665-9R1d, https://www.linkedin.com/posts/alberta-trombetta_let-me-tell-you-the-secret-behind-justsolve-activity-7447598409361936385-apU1, https://www.linkedin.com/posts/alberta-trombetta_be-honest-with-yourself-do-you-want-to-build-activity-7452974748067651584-X4p2 · Exa search. Only the last post is within six months of 2026-11-30 together with the ones after 06-10; the March and April posts are older and recorded because the in-window sample is thin (in-window own posts: 2026-06-10, 08-21, 09-16, 10-02, 10-07, 10-22)
- In-window openings: "When people talk about where to build a tech company, Italy is not always the first option that comes to mind." (2026-06-10); "ITA first, ENG in the comments." then "Che problemi stai risolvendo oggi?" (2026-08-21); "A few days ago I joined Alberto, Paolo and Federico on a panel led by Davide about EU Inc, the new European company form." (2026-10-22) · said · https://www.linkedin.com/posts/alberta-trombetta_when-people-talk-about-where-to-build-a-tech-activity-7470415751653355520-96NZ and the 2026-08-21 and 2026-10-22 URLs above · Exa search

Verbatim openings, Francesco Manicardi
- "Some interesting failure cases I stumbled upon with the latest frontier models lately" (2026-07-20)
- "Vibecoding is great until you find random dependencies added to your project and your favorite AI confidently invents some crazy reason for them." (2026-05-13)
- "Does anyone use (and love) a product for e2e tests? Something like a Playwright killer." (2026-05-08)
- "Very few people can solve this riddle, and it is evidence of how logic is much easier for humans when it's applied to social rules." (2026-04-29)
· said · https://www.linkedin.com/in/francesco-manicardi (post list, with the full URLs of each post under it) · Exa fetch

Podcast episodes with Trombetta
- Made IT, "Molla Tutto a 32 anni e Costruisce una Startup da Milioni: la Storia di Alberta Trombetta, Co-Founder JustSolve | MAKING IT", 2026-09-16, 56 minutes. Description: "A 32 anni Alberta Trombetta lascia una carriera da avvocata senza avere ancora un'idea precisa di cosa costruire. Da lì inizia un percorso fatto di tentativi, cambi di direzione, momenti di crisi e un pivot decisivo che porta alla nascita di JustSolve, startup che utilizza l'intelligenza artificiale per automatizzare la gestione e il recupero del credito. [...] questa puntata parla soprattutto di tutto quello che succede prima dei titoli e dei numeri: il coraggio di lasciare una strada sicura, la difficoltà di capire quando un'idea non funziona, il rapporto con il rischio, il fundraising e il peso delle persone che scelgono di credere in te quando sei ancora all'inizio." The notes also announce a sponsor offer (a business account of a bank) · reported (the podcast's own show notes) · https://open.spotify.com/episode/0PU6E4eMbx7wp4kwodcULi and https://podcasts.apple.com/nz/podcast/molla-tutto-a-32-anni-e-costruisce-una-startup-da/id1518862081?i=1000789991798 · 2026-11-30 · Exa search
- Venture Europe, host Calin: announced 2026-10-01 as "New episode drops tomorrow", description "We discussed how to recognise when it's time to pivot, sell before you build, and create fundraising momentum. Alberta went from chasing investors to receiving four lead term sheets in six days. In her words: "We were their opportunity."" Trombetta's own post of 2026-10-02: "Calin is one of the best people I met recently. I'm honoured to be featured in his amazing podcast and grateful for the open, deep and real conversation we managed to have." · reported (Venture Europe post) and said (Trombetta) · https://www.linkedin.com/posts/just-solve_activity-7511400092868931584-mH99 and https://www.linkedin.com/in/alberta-trombetta · Exa search and fetch
- Venture Europe, earlier, with Diyala D'Aveni (CEO of Vento): company post 2026-05-25: "From lawyer to entrepreneur, our founder's path has been anything but traditional. Today, we're proud to share Alberta Trombetta's story with Venture Europe. [...] "We're always betting on real underdogs, that's our secret sauce." [...] we believe rockstars are rockstars everywhere." · said · https://www.linkedin.com/posts/just-solve_from-lawyer-to-entrepreneur-our-founder-activity-7464603810750181376-8pYP · Exa search

Not found: a podcast transcript; subtopic list written by the company

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

What each surface asks of the reader
- Website calls to action: one verb, "Contattaci" (IT) / "Contact us" (EN), five times on the home page plus "Contatti" / "Contact" in the footer; on sector pages "Scopri il settore: ..." / the demo request sits on /contatti, titled "Contatti: richiedi una demo gratuita" · said · https://just-solve.com/, https://just-solve.com/contatti · curl
- The meta description of the home asks "Richiedi una demo." / "Book a demo." · said · both home pages · curl
- The offer in exchange for the click: "Condividi un estratto del tuo portafoglio e ricevi una stima del recupero in 48 ore." (heading "Scopri come puoi recuperare" / "See how much you could recover") · said · https://just-solve.com/ and https://just-solve.com/en · curl
- Free demo: FAQ "Offrite una prova gratuita?" "Sì, puoi richiedere una demo gratuita per vedere JustSolve all'opera sui tuoi casi d'uso e valutare i risultati prima di iniziare." · said · https://just-solve.com/ · curl
- Integration promise: "Nella maggior parte dei casi l'integrazione richiede meno di una settimana." · said · same
- LinkedIn: the only explicit gift is the cash-flow guide, "Scarica ora: "La Guida al Cash Flow 2026"", a free guide for CFOs and finance managers with 8 chapters "dalla due diligence pre-contrattuale alla sequenza di follow-up collaudata per recuperare il credito senza compromettere i rapporti con i clienti" (post of 2026-04-01) · said · https://it.linkedin.com/posts/just-solve_justsolve-activity-7445159736477380608-EIBU · Exa search
- Call to action in posts: "Want to meet Russell now? Link in the comments!" (2026-05-21); "Swipe to see how we got here" (2026-04-16); a first-comment line "Talk to us at ..." (2026-04-16); "If you want to join us, you can find all open positions on our website!" (2026-09-16); "Full episode here" with a link (2026-05-25); LinkedIn About: "Curious about what's next? Follow us!" and "Work with us" to a public hiring page · said · post URLs above · Exa search and fetch
- Hiring is asked in the same voice as selling: "Are you scrappy, curious, and relentless?" (2026-05-20) · said · https://www.linkedin.com/posts/alberta-trombetta_are-you-scrappy-curious-and-relentless-activity-7462759297391730690-YI4R · Exa fetch (listing)
- The same action under two verbs: "Contattaci" on the site, "Talk to us" and "Richiedi una demo" in meta, "Link in the comments" in posts · observed · surfaces above
- Founders ask for engagement in questions to the audience ("Does anyone use (and love) a product for e2e tests?", "Che problemi stai risolvendo oggi?") · said · post URLs above
- Weekly schedule: no day-of-week pattern is stated. Dated posts fall on Wednesday 2026-04-08, Thursday 2026-04-16, Thursday 2026-04-23 (own posts of both), Thursday 2026-05-07, Thursday 2026-05-21, Wednesday 2026-06-10 · observed (computed from the dates) · post URLs

Not found: a newsletter, a webinar, a checklist or calculator download on the site, a customer-story page, a LinkedIn ad or Meta ad read in this run

## Conflicts
- Home hero language: the Italian H1 is "Superpoteri alla gestione del credito" and the English "Superpowers for credit management", where "gestione del credito" is rendered "credit management", not "credit handling"; no difference in meaning · "Superpoteri alla gestione del credito" (https://just-solve.com/) against "Superpowers for credit management" (https://just-solve.com/en)
- Footer: "La gestione e il recupero crediti ripensati con l'AI." (IT, https://just-solve.com/) against "Credit management and debt recovery, reimagined with AI." (EN, https://just-solve.com/en); the Italian ordering puts "gestione" first as the English does, but the company file quoted the Italian line preceded by the brand name "JustSolve" (it is a separate element in the markup)
- Tone as a brand asset: IT "con il tono del tuo brand" and "Con la voce del tuo brand" against EN "in your brand's tone of voice" and "In your brand's voice": same claim, two wordings, tone versus voice (https://just-solve.com/, https://just-solve.com/en)
- Name of the work: the site says "recupero crediti" and "gestione del credito" (credit management) against LinkedIn's "debt collection", "debt recovery" and "credit management & debt collection" (round post); the Italian word "morosità" appears only on utility and water pages, "insoluti" on telco and banks (https://just-solve.com/recupero-crediti-utilities against https://just-solve.com/recupero-crediti-telecomunicazioni)
- Proof numbers: "+80% Tasso di recupero sui crediti scaduti da meno di 30 giorni" on the home page (https://just-solve.com/) against ">80% recovery rate for our clients" in Trombetta's post of 2026-03-25 (a different base: under 30 days overdue against all clients); "-86% tempo operativo, oltre 20.000 ore risparmiate" and "96% soddisfazione" on the home, none sourced
- Venture Europe: the company post of 2026-05-25 shares a Venture Europe episode with Diyala D'Aveni, while the Venture Europe post of 2026-10-01 announces an episode "tomorrow" with Calin as host and the pivot story: two episodes or one, not stated (https://www.linkedin.com/posts/just-solve_from-lawyer-to-entrepreneur-our-founder-activity-7464603810750181376-8pYP against https://www.linkedin.com/posts/just-solve_activity-7511400092868931584-mH99). The brief and the company file gave 2026-09-30 for the Venture Europe date
- Founding: the company post of 2026-05-07 says "A year in at JustSolve" while Trombetta's profile gives July 2023 as start and the company record says founded 2023 (see the company file conflicts)
- Team size in posts: "Today we're five" (company post 2026-05-07) against "8 employees" (LinkedIn record 2026-11-30)

## Outside the checklist
- Product screenshots in the home hero show a dashboard with sections Panoramica, Debitori, Attività in tempo reale, Coda chiamate, Campagne, Registro attività, Operazioni, Da fare, Anomalie, Documenti, Finanza, Crediti, Debiti, Analisi, Coinvolgimento, Operazioni IA, Apprendimento IA, Assistente modelli, and demo numbers (37 awaiting reply, 212 handled by AI, 1,486 contacted, 12,480 cases today, 0,38 € per case) · said (demo data) · https://just-solve.com/ · product-features
- "Prezzi prevedibili: Paghi solo ciò che ti serve: i costi non crescono con il numero di pratiche." · said · https://just-solve.com/ · pricing
- "Conforme al GDPR: Dati ospitati in UE, accessi tracciati e comunicazioni in linea con le normative italiane." · said · https://just-solve.com/ · security, FAQ
- Control features: "Le tue regole", "Approvazione umana" (payment plans outside the rules go to the team), "Registro attività completo", "Segnalazioni automatiche", "Accessi controllati" · said · https://just-solve.com/ · product-features
- Channels: email, telefono, SMS, WhatsApp, raccomandata or legal mail, voice calls "con la voce del tuo brand" · said · https://just-solve.com/ and the cash-flow guide post · product-features
- Escalation: "la pratica può proseguire verso l'escalation legale, mantenendo lo storico" · said · https://just-solve.com/ (FAQ) · product-features
- Trust line: "Ci hanno scelto i team del credito di tutta Italia" with logos area (logo names not in text) · said · https://just-solve.com/ · proof
- Customers named on LinkedIn: Subbyx, Scalapay, Qomodo; Vento's post: "3x QoQ growth in the first year and 2M+ claims handled on their platform" · said / reported · https://www.linkedin.com/company/just-solve/posts/ and https://www.linkedin.com/posts/vento-ventures_reef-stories-activity-7516431957518548993-1TvE (2026-10-15) · proof, identity
- Russell, the AI voice agent, is a named product persona: "fully embedded in JustSolve's infrastructure", "Russell isn't a voice n8n bot you plug in and hope for the best." · said · Russell post URL above · product-features, competitors (compares itself to bot-plug-in approaches)
- Pivot story: first product was a "dispute resolution online platform" and "legal disputes and arbitration", then debt recovery; Figma mockup sold first, "almost €200K in revenue" in six months · said · Trombetta profile, 2026-03-25 post, Venture Europe post · identity, timeline
- Team stories: ex-Palantir engineer Manicardi who "plays the handpan", a professional clarinet player turned engineer, a writer from Vietnam; hiring rule "rockstars are rockstars everywhere" · said · company post 2026-05-07 and Trombetta post 2026-04-08 · identity, leadership-team
- Team members named in posts: Luca Maistrello (left after a year to start a venture, 2026-10-07), Millie Nguyen, Francesco Iorio · said · same posts · leadership-team
- Investor names for the round: Base10 Partners (lead), Entourage Ventures, 2100 Ventures, Vento, Ithaca; angels including Marco Ogliengo (JetHR) and Silvia Wang (Serenis) · said · company round post · identity
- A law firm named for the round: PedersoliGattai assisted JustSolve (post 2026-09-18) · reported · https://www.linkedin.com/in/francesco-manicardi (list) · identity
- Reef by Vento (the venture-building program): JustSolve is a Cohort 2 company · reported · https://www.linkedin.com/posts/vento-ventures_reef-stories-activity-7516431957518548993-1TvE · identity
- Cookie analytics on the site: Google Analytics, Leadfeeder and RB2B "per riconoscere le aziende che lo visitano" · said · https://just-solve.com/ (cookie banner) · none, GTM tooling hint
- Public hiring page on Notion: "Work with us" · said · https://www.linkedin.com/company/just-solve/posts/ · hiring
- Events: ZNEXT "No Playbook" panel (2026-05, week before 05-27), ZeroUno 2026 with Italian Founders Fund 2026-06-22 in Milan, an EU Inc panel (2026-10) · said · post URLs · audience of the founder voice
- Press and investor framing of the cofounders: Vento's CEO calls Manicardi "a 23-year-old coder who had reached number one on Italy's unofficial LeetCode leaderboard" and Trombetta "a business lawyer with 6 years of experience at a big firm" · reported · https://www.linkedin.com/posts/diyaladaveni_theres-so-much-i-could-say-about-alberta-activity-7505974009444904960-o_MB · leadership-team
- Pages of the site not read for H1 (budget of 30 curl): the six Italian guide pages and the EN guide pages, the privacy, cookie and terms pages · none · https://just-solve.com/sitemap-0.xml · a later phase, narrative or company
- Schema.org FAQPage with eight Q and As on the home page, and a registered JSON-LD logo URL · observed · https://just-solve.com/ · faq

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://just-solve.com/ | curl | 762,149 | yes |
| https://just-solve.com/en | curl | not counted | yes |
| https://just-solve.com/favicon.svg | curl | 8,607 | yes |
| https://just-solve.com/sitemap-0.xml | curl | not counted | yes |
| 20 more just-solve.com pages (IT: software-recupero-crediti, recupero-crediti-intelligenza-artificiale, solleciti-automatici-fatture, recupero-crediti-stragiudiziale, automazione-credit-management, recupero-crediti-credito-al-consumo, recupero-crediti-telecomunicazioni, recupero-crediti-utilities, recupero-crediti-servizio-idrico, recupero-crediti-banche, societa-recupero-crediti-o-software, piano-di-rientro-dilazione-pagamento, contatti; EN: ai-debt-collection, debt-collection-software, consumer-credit-debt-collection, telecom-debt-collection, utility-debt-collection, water-utility-debt-collection, bank-debt-collection, automated-invoice-reminders, contact) | curl | not counted | yes |
| https://just-solve.com/brand and /press | curl (HEAD) | 0 | HTTP 404 |
| https://www.linkedin.com/company/just-solve/posts/ | Exa fetch | about 8,000 | yes |
| https://www.linkedin.com/in/alberta-trombetta | Exa fetch | about 8,000 | yes |
| https://www.linkedin.com/in/francesco-manicardi | Exa fetch | about 3,000 | yes, posts and one recommendation only |
| LinkedIn post pages of JustSolve, Trombetta, Manicardi, Venture Europe, Vento, Made IT (about 25 URLs listed in the sections) | Exa search (4 calls), full or partial post text | 900 to 1,500 each | yes |
| Spotify, Apple Podcasts, Castro, Zarza and Getpodcast pages of the Made IT episode | Exa search | about 1,200 | yes |
