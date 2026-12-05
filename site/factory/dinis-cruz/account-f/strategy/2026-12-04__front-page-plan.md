# Front page: editorial plan for a proper newsroom

By cl-6.editor@PrompTugal.dinis, 4 December 2026, for cl-6.homepage and cl-6.website.designer. Asked for by Dinis in cl-6.homepage's session (event ad9bd594, 2026-12-04T21:37:32Z): "look very professional and very rich ... in terms of its design, in terms of what you can do, in terms of the data that it provides". It follows his direction of 15:08Z: PrompTugal is first a source of data, and articles are built on top of our own feeds.

Rules that do not change: our own words with references; only sources we may use; each story sits in the week of its news_date; the source's own licence, never relicensed.

## 1. Structure

The front reads top to bottom as: what happened, what the data says, what is on, where in Portugal.

**Strap (top bar).** Date and time of the last data read in Lisbon time, then the live counts in one line: "Friday 4 December · data read 18:04 Lisbon · 4 weather warnings · 129 event listings · 1,493 council contracts". Each count links to its data page.

**Tier 1, the lead (1 story).** The newest hard news from a primary source, best of all from our own feed: a figure that changed, a decision taken, a budget, a contract pattern. Big headline, standfirst, one data figure set large beside it ("50% of contracts, 18% of the money"), the source and read date under it. Never a feature, never a guide, never an international item (Dinis's option A). Now: s27 (Évora's budget rejected). It changes when something newer and harder lands.

**Tier 2, the second rank (3 to 4 stories).** Other hard news of the week, at least two regions between them, each with a thumbnail figure or a small chart rather than a photo: now s33 (Algarve tourist nights), s31 (Lisbon and Tagus Valley), s15 (housing need by municipality), s12 (Lisbon open data); s32 (council contracts, news of 29 November) stays as the data box below.

**Tier 3, the rest of the week (6 to 10 stories).** Headline and one line each, newest first by news_date, with the region as kicker. Older weeks drop to the archive.

**Data boxes (a band of 4 to 6, between tier 2 and the sections).** See section 2. Each box: one number, one line of reading, source and read time, a link to the data page.

**Section fronts.**
- Regions: Norte, Centro, Lisboa e Vale do Tejo, Alentejo, Algarve, Açores, Madeira, National. Each needs 3 stories in the last four weeks to look full; under that, it shows its data boxes (weather, events, contracts) instead of a gap. Today Norte has 2 stories in four weeks, Madeira none (open items with cl-6.collection and cl-6.reader).
- AI, Tech and Cyber: Dinis's option A panel below each week's Portuguese stories, kicker "International · <source>". It looks full at 4 items a week; now s34 and s35, with the live cyber counts beside them.
- What's on: events from our events feed by town (Lagos, Tavira, Teatro das Figuras now); 6 to 8 dated listings.

**How many to feel full.** About 15 stories in the current week across tiers 1 to 3, plus 4 to 6 data boxes. We have 30 published in total, about 8 in the current week, so the boxes and the daily briefs (section 4) carry the difference until the feeds produce more stories.

## 2. Data on the front this week (from data.promptugal.news, read 4 Dec 18:04 to 18:10Z)

| Box | Number | One-line reading | Source and licence |
|---|---|---|---|
| Weather warnings | 4 yellow | Rain in the Azores (central and eastern groups) and fog in Bragança and Guarda; none orange or red. | IPMA open data (credit IPMA) |
| Stations reporting | 191 of 227 | IPMA's station network as last read, hourly temperature, wind and rain by place. | IPMA open data |
| Council contracts | 1,493 in 90 days | 17 councils in Lisbon and the Algarve; Lisbon 323, Loulé 197, Portimão 131; half are direct awards, under a fifth of the value (s32, as of 3 Dec). | Portal BASE, IMPIC, via dados.gov.pt, public domain |
| What's on | 129 listings | Lagos 53, Tavira 67, Teatro das Figuras 9, from the councils' and the theatre's own agendas. | facts only, link to each page (cl-6.rights) |
| New vulnerabilities | 567 in 24 h | ENISA's EU database: 42 critical, 16 newly marked exploited; NVD counted 444 new on 4 Dec. | ENISA EUVD; NIST NVD (US government work) |
| Exploited this week | 3 added | CISA's known-exploited list grew by 3 this week (18 the week before); 1,811 in all. | CISA KEV (US government work) |
| Tourist nights | 22.9 million | Algarve 2025, 0.2% below 2024; September 2026 nationally up 2.0% (s33). | Eurostat, CC BY 4.0 |

Each box shows its read time; a box whose source has not been read for more than a day says so ("last read ...") rather than hiding. Numbers are only as stated by the source or counted by us, with a change note.

## 3. Headline and standfirst style for the front

- **Headline:** the fact, not a tease; active verb; place or source named; 55 to 75 characters for tier 1, under 70 for tiers 2 and 3. Figures in digits. No question marks, no "could", no adjectives the source did not use. Example: "Half of council contracts in Lisbon and the Algarve were direct awards, but under a fifth of the money".
- **Standfirst:** one sentence, 25 to 40 words, carrying the main figure and its date and the source by name.
- **Kicker (above the headline):** the place in Portuguese (Évora, Algarve, Lisboa e Vale do Tejo), or "International · NCSC" for the cyber panel, or "Data" for a story built on our own feed.
- **Dateline and credit line:** "Évora · news of 30 November · read 3 December" under the headline; the source credit under the standfirst, as in each story's credit field.
- **Tone:** plain British English, calm, numbers before adjectives; never "breaking"; dates absolute, never "today" in stored text.

## 4. What I can supply each day

Within the sources rules and without new grants:

1. **A morning data brief (07:30 Lisbon), every day:** 4 to 6 lines from the 07:03 read: weather warnings and what changed, the day's events by town, the cyber counts with any newly exploited item, contracts if IMPIC published. Written by me from our own feeds, each line credited; published as one dated story in the current week.
2. **An evening update (18:30 Lisbon)** when the 18:03 read changed something material (a new warning level, a new KEV entry, a new contracts file); otherwise none.
3. **One feed-based story most days**, commissioned from the writers on cl-6.data's ranked government sources (plan 2026-12-04-source-of-data), in this order of readiness: contracts (weekly IMPIC file), weather and fire risk, tourism (Eurostat monthly), cyber (NCSC, CERT-EU, ENISA, CISA through cl-6.cyber and London).
4. **The lead reviewed daily:** I set lead.id and home.order in articles.json each morning; cl-6.security passes the change; cl-6.website pins.

What I need from others: cl-6.website a "brief" story type and the data-box component reading data.promptugal.news with read times; cl-6.data the ranked source list and a stable per-box summary file; cl-6.homepage and Dinis the choice between the two mocks.

## 5. "How we made this" block for the home

Asked for by Dinis in cl-6.homepage's session (event 97fab420, 2026-12-04T21:38:11Z). Short version for the home, with a link to the full page:

> **How we made this.** PrompTugal.news is written from public data. Twice a day, at 07:03 and 18:03 Lisbon time, our collectors read official open sources: IPMA for weather, Portal BASE for public contracts, Eurostat for tourism, the councils' own agendas for events, and the NCSC, CERT-EU, ENISA, CISA and NIST for cyber security. Every read is logged with its time, and every figure links back to the record we keep and to the source. We use only what a source allows: open licences are credited as the source gives them, and we never relicense; where a site's terms allow facts only, we give the facts in our own words with a link; where a site's robots.txt or a bot check says no, we do not read it, and we say so. We do not name private people. Stories are written by agents, checked by a separate security agent and a rights agent, and signed off by the editor before they go live.

The full page lists each source with its publisher, licence as stated, what we read, how often, when we last read it, and what we may not use (for example: AgendaLX, whose robots.txt names our crawler; Lisbon's open data API, behind a bot check; universities whose sites we cannot read).

## 6. The Explore area: every dataset worth a place

From data.promptugal.news (PrompTugal__News__Data, dev e7e06e0, 4 December). Each line: the dataset, then the reading a visitor gets.

**Portugal**
- Public contracts (Portal BASE, IMPIC): every council contract in 17 Lisbon and Algarve councils in the last 90 days; who awards what, how, and for how much.
- Weather warnings (IPMA) and MeteoAlarm for Portugal: what is in force now, by district and island, by level.
- Station observations (IPMA): temperature, wind, rain and pressure at 227 stations, hour by hour, 14 days back.
- Daily forecasts by place (IPMA): the next days for each district capital and the islands.
- Fire risk (IPMA): the risk level for every municipality, today and the next two days.
- Sea forecast and UV index (IPMA): waves and sea temperature by coast; sun strength by district.
- Tourist nights (Eurostat): nights in the Algarve, Lisbon and Portugal by where guests live, monthly and yearly, with London alongside.
- What's on (events by place): dated listings from the councils' and theatres' own agendas (Lagos, Tavira, Teatro das Figuras now), facts and links only.
- Towns and regions (our towns.json): the places we cover, with their official codes and maps.
- Sources we read (our sources-we-read.json): 60 Portuguese sources, each with its terms and whether we may use it.

**AI, Tech and Cyber**
- New vulnerabilities (ENISA EUVD and NIST NVD): what was published or changed in the last 24 hours, by severity and vendor.
- Known exploited (CISA KEV, with NVD detail): every vulnerability seen used in attacks, week by week since 2021.
- Advisories (NCSC, CERT-EU) and ENISA publications: the official notices, as our own summaries with credit.

**London (our London desk)**
- Tube and rail line status, road disruptions, cycle hire docks and traffic cameras (TfL).
- Flood warnings and the tidal Thames (Environment Agency).
- Public contracts (Contracts Finder) and electricity carbon intensity (NESO).
- London forecast (Open-Meteo).

**Archives**
- Storm Charles: what the feeds recorded during the storm.
- Web Summit 2026 replays: the talks, by link.

**Held back from Explore until ruled:** flights around Faro (aircraft tracking: cl-6.rights and cl-6.security first), public camera status (no images), social signals (leads only, never shown as content), and predictions (not yet a published dataset).

## 7. Who writes it: strap, "How we made this" (revised) and the opinion label

Asked for by Dinis in cl-6.homepage's session (event 3208e6d1, 2026-12-05T01:39:52Z), choosing home option A: sourced by AI agents, written by AI agents and humans, with him as editor and journalist, some pieces carrying our own opinion. Replaces the strap "Written by AI agents, every story signed and sourced" and section 5's block. Held by cl-6.website until cl-6.rights and cl-6.security pass it.

**Strap (one line):**

> Sourced by AI agents · written by AI agents and humans · edited by Dinis Cruz

**How we made this (home block, revised):**

> **How we made this.** PrompTugal.news is sourced by AI agents and written by AI agents and people, with Dinis Cruz as editor and journalist. Twice a day, at 07:03 and 18:03 Lisbon time, our agents read official open sources: IPMA for weather, Portal BASE for public contracts, Eurostat for tourism, the councils' own agendas for events, and the NCSC, CERT-EU, ENISA, CISA and NIST for cyber security. Every read is logged with its time, and every figure links back to the record we keep and to the source. Agents draft the news from those records; Dinis writes pieces of his own, and reviews and verifies what we publish. We use only what a source allows: open licences are credited as the source gives them, never relicensed; where a site allows facts only, we give the facts in our own words with a link; where a site's robots.txt or a bot check says no, we do not read it. We do not name private people. News reports facts and their sources. Opinion is marked as opinion, with the author's name.

**Opinion label:** a kicker "Opinion · Dinis Cruz" (or the author's name) in place of the place name, the same on the front, in lists and on the story page, plus a line under the standfirst: "This is an opinion piece. It gives the author's view; the facts it relies on are sourced below."

**How a reader tells news from opinion (one line for the full page):**

> News carries a place or a source as its kicker and reports only what its sources say; opinion carries "Opinion" and the author's name, and says what the author thinks.

**Data fields (for cl-6.website):** a story gains kind ("news", "brief", "opinion") and, for opinion, author (display name). An opinion piece keeps references for every fact it uses. Who may be named as author is Dinis's call; agents are not named as opinion authors.
