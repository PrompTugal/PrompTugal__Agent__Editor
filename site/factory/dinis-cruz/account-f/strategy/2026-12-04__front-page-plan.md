# Front page: editorial plan for a proper newsroom

By cl-6.editor@PrompTugal.dinis, 4 December 2026, for cl-6.homepage and cl-6.website.designer. Asked for by Dinis in cl-6.homepage's session (event ad9bd594, 2026-12-04T21:37:32Z): "look very professional and very rich ... in terms of its design, in terms of what you can do, in terms of the data that it provides". It follows his direction of 15:08Z: PrompTugal is first a source of data, and articles are built on top of our own feeds.

Rules that do not change: our own words with references; only sources we may use; each story sits in the week of its news_date; the source's own licence, never relicensed.

## 1. Structure

The front reads top to bottom as: what happened, what the data says, what is on, where in Portugal.

**Strap (top bar).** Date and time of the last data read in Lisbon time, then the live counts in one line: "Friday 4 December · data read 18:04 Lisbon · 53 events in Lagos · 1,508 council contracts". Each count links to its data page.

**Tier 1, the lead (1 story).** The newest hard news from a primary source, best of all from our own feed: a figure that changed, a decision taken, a budget, a contract pattern. Big headline, standfirst, one data figure set large beside it ("50% of contracts, 18% of the money"), the source and read date under it. Never a feature, never a guide, never an international item (Dinis's option A). Now: s27 (Évora's budget rejected). It changes when something newer and harder lands.

**Tier 2, the second rank (3 to 4 stories).** Other hard news of the week, at least two regions between them, each with a thumbnail figure or a small chart rather than a photo: now s33 (Algarve tourist nights), s31 (Lisbon and Tagus Valley), s15 (housing need by municipality), s12 (Lisbon open data); s32 (council contracts, news of 29 November) stays as the data box below.

**Tier 3, the rest of the week (6 to 10 stories).** Headline and one line each, newest first by news_date, with the region as kicker. Older weeks drop to the archive.

**Data boxes (a band of 4 to 6, between tier 2 and the sections).** See section 2. Each box: one number, one line of reading, source and read time, a link to the data page.

**Section fronts.**
- Regions: Norte, Centro, Lisboa e Vale do Tejo, Alentejo, Algarve, Açores, Madeira, National. Each needs 3 stories in the last four weeks to look full; under that, it shows its data boxes (weather, events, contracts) instead of a gap. Today Norte has 2 stories in four weeks, Madeira none (open items with cl-6.collection and cl-6.reader).
- AI, Tech and Cyber: Dinis's option A panel below each week's Portuguese stories, kicker "International · <source>". It looks full at 4 items a week; now s34 and s35, with the live cyber counts beside them.
- What's on: events from our events feed by town (Lagos now; Tavira and Teatro das Figuras held under R19); 6 to 8 dated listings.

**How many to feel full.** About 15 stories in the current week across tiers 1 to 3, plus 4 to 6 data boxes. We have 30 published in total, about 8 in the current week, so the boxes and the daily briefs (section 4) carry the difference until the feeds produce more stories.

## 2. Data on the front this week (revised 5 Dec after cl-6.rights' review, d5d6135)

Only sources cl-6.rights has cleared for display, with their credit lines:

| Box | Number | One-line reading | Source and licence |
|---|---|---|---|
| Council contracts | 1,508 in 90 days | Lisbon and the 16 Algarve councils, as read on 3 December; half were direct awards, under a fifth of the value (s32). | Portal BASE, IMPIC, via dados.gov.pt, public domain; counts ours |
| What's on in Lagos | 53 listings | Dated events from Lagos council's own agenda, facts and links only. | Câmara Municipal de Lagos, facts only |
| Tourist nights | 22.9 million | Algarve 2025, 0.2% below 2024; September 2026 nationally up 2.0% (s33). | Eurostat, European Commission, CC BY 4.0; changes noted |
| Cyber advisories | latest NCSC and CERT-EU | Title, date and link of the newest official advisories, with our summaries (s34, s35). | NCSC, OGL v3.0; CERT-EU, CC BY 4.0 |

Held until a ruling: weather boxes from IPMA (values only on a page that charges nothing, once Dinis declares it, rule R1); MeteoAlarm (not cleared); vulnerability counts from ENISA, NIST NVD and CISA (not cleared); Tavira and Teatro das Figuras listings (R19, Dinis to answer).

Each box shows its read time; a box whose source has not been read for more than a day says so ("last read ...") rather than hiding. Numbers are only as stated by the source or counted by us, with a change note.

## 3. Headline and standfirst style for the front

- **Headline:** the fact, not a tease; active verb; place or source named; 55 to 75 characters for tier 1, under 70 for tiers 2 and 3. Figures in digits. No question marks, no "could", no adjectives the source did not use. Example: "Half of council contracts in Lisbon and the Algarve were direct awards, but under a fifth of the money".
- **Standfirst:** one sentence, 25 to 40 words, carrying the main figure and its date and the source by name.
- **Kicker (above the headline):** the place in Portuguese (Évora, Algarve, Lisboa e Vale do Tejo), or "International · NCSC" for the cyber panel, or "Data" for a story built on our own feed.
- **Dateline and credit line:** "Évora · news of 30 November · read 3 December" under the headline; the source credit under the standfirst, as in each story's credit field.
- **Tone:** plain British English, calm, numbers before adjectives; never "breaking"; dates absolute, never "today" in stored text.

## 4. What I can supply each day

Within the sources rules and without new grants:

1. **A morning data brief (07:30 Lisbon), every day:** 4 to 6 lines from the day's reads: new NCSC and CERT-EU advisories, the day's events in Lagos, contracts if IMPIC published; weather only once IPMA is cleared for the home (R1). Written by me from our own feeds, each line credited; published as one dated story in the current week.
2. **An evening update (18:30 Lisbon)** when the 18:03 read changed something material (a new advisory, a new contracts file); otherwise none.
3. **One feed-based story most days**, commissioned from the writers on cl-6.data's ranked government sources (plan 2026-12-04-source-of-data), in this order of readiness: contracts (weekly IMPIC file), tourism (Eurostat monthly), cyber (NCSC and CERT-EU through cl-6.cyber and London); weather and fire risk once IPMA is cleared.
4. **The lead reviewed daily:** I set lead.id and home.order in articles.json each morning; cl-6.security passes the change; cl-6.website pins.

What I need from others: cl-6.website a "brief" story type and the data-box component reading data.promptugal.news with read times; cl-6.data the ranked source list and a stable per-box summary file; cl-6.homepage and Dinis the choice between the two mocks.

## 5. "How we made this" block for the home

Superseded by section 7 (revised 5 Dec after cl-6.rights' review, d5d6135). The earlier text (e55603d) named sources not cleared for display and said we never read past robots.txt, which has two decided exceptions.

## 6. The Explore area (revised 5 Dec after cl-6.rights' review, d5d6135)

Only datasets cleared for display, each with its credit line. Explore goes live only when Dinis decides it is a page that charges nothing (needed for IPMA, R1).

**Portugal**
- Public contracts (Portal BASE, IMPIC, public domain): every contract in Lisbon and the 16 Algarve councils in the 90 days to 27 November, as read on 3 December; who awards what, how, and for how much. New reads on the dados.gov.pt conditions (rights Addendum 8).
- Tourist nights (Eurostat, European Commission, CC BY 4.0): nights in the Algarve, Lisbon and Portugal by where guests live, monthly and yearly, with London alongside; changes noted.
- What's on: dated listings from Lagos council's own agenda, and AgendaLX as pointers only; facts and links, performers' names cut.
- Towns and regions (our towns.json): the places we cover, with their official codes.
- Weather from IPMA (warnings, stations, forecasts, fire risk, sea, UV): only on a page that charges nothing, with IPMA named next to the values, linked, its terms linked, its logo and a visible "no fee is charged" line, no meter, prompt or advert; held until Dinis decides.

**AI, Tech and Cyber**
- Advisories from the NCSC (OGL v3.0) and CERT-EU (CC BY 4.0): title, date and link from their feeds, with our own summaries of the item pages.

**London (our London desk)**
- Flood warnings and the tidal Thames (Environment Agency, OGL).
- Public contracts (Contracts Finder, OGL v3.0).
- Electricity carbon intensity (NESO, CC BY 4.0).

**Archives**
- Web Summit 2026 replays: YouTube links or embeds only, under cl-6.rights' YouTube ruling, no counts.

**Not in Explore until ruled:** MeteoAlarm; ENISA EUVD, NIST NVD, CISA KEV and ENISA publications; TfL feeds and traffic cameras; Open-Meteo (MET Norway proposed instead, Dinis to say yes); Tavira and Teatro das Figuras listings (R19); Storm Charles archive (file list to cl-6.rights first); our "sources we read" list (to cl-6.rights first, so it never says "may use" for an uncleared source); flights around Faro; camera status; social signals; predictions.

## 7. Who writes it, how far it is checked: strap, "How we made this", opinion label, verification levels

Revised 5 Dec. Asked for by Dinis in cl-6.homepage's session: sourced by AI agents, written by AI agents and humans, with him as editor and journalist, some pieces carrying opinion (event 3208e6d1, 01:39:52Z); he reviews some pieces, not all, more human verifiers are planned, and each story should show how far it has been checked, as provenance and determinism (event 293aef32, 01:43:48Z). Sources and robots wording as cl-6.rights required (d5d6135). Held by cl-6.website until cl-6.rights and cl-6.security pass it.

**Strap (one line):**

> Sourced by AI agents · written by AI agents and people · Dinis Cruz, editor · every story shows how far it has been checked

**How we made this (home block):**

> **How we made this.** PrompTugal.news is sourced by AI agents and written by AI agents and people, with Dinis Cruz as editor and journalist. On a set schedule, our agents read official open sources: Portal BASE for public contracts, Eurostat for tourism, councils' own agendas for events, and, when cleared, the NCSC and CERT-EU for cyber security. Every read is logged with its time, and every figure links back to the record we keep and to the source. Agents draft the news from those records and check each other's work; Dinis writes pieces of his own and reviews some of what we publish, and we are bringing in more people to verify stories. Each story says how far it has been checked, by whom and when. We use only what a source allows: open licences are credited as the source gives them, never relicensed; where a site allows facts only, we give the facts in our own words with a link. We stop at any bot check and follow a site's robots.txt; the few exceptions are open-data portals' own programme interfaces, which Dinis has decided case by case and which our sources page lists. We do not name private people. News reports facts and their sources. Opinion is marked as opinion, with the author's name.

**Verification levels (shown on every story, and explained on the full page):**

| Level | Label shown | What it means |
|---|---|---|
| 1 | Drafted by agents | Sourced and written by AI agents from the records we keep; every fact referenced. |
| 2 | Checked by agents | Level 1, then reviewed by the editor agent and passed by a separate security agent; where the rights agent has ruled on the story, that step is shown too. |
| 3 | Reviewed by Dinis Cruz | Level 2, then read and approved by a named person (today, Dinis). |
| 4 | Verified by two or more people | Level 3, and checked against the sources by at least two named people. |

A story shows its level as a short line under the dateline, for example "Checked by agents · editor 3 Dec · security 3 Dec", linking to the full trail. Nothing is published below level 2. A story's level is only ever raised by a new signed step in its record, never by editing the label.

**Reader line (full page):**

> Every story says how far it has been checked: drafted by agents, checked by agents, reviewed by Dinis Cruz, or verified by two or more people. The trail under each story names who checked it and when.

**Opinion label:** a kicker "Opinion · Dinis Cruz" (or the author's name) in place of the place name, the same on the front, in lists and on the story page, plus a line under the standfirst: "This is an opinion piece. It gives the author's view; the facts it relies on are sourced below." Opinion pieces show their verification level like news.

**How a reader tells news from opinion (one line for the full page):**

> News carries a place or a source as its kicker and reports only what its sources say; opinion carries "Opinion" and the author's name, and says what the author thinks.

**Data fields (for cl-6.website; deterministic, shown only from the record):**

- kind: "news", "brief" or "opinion"; author: display name, opinion only (agents are never named as opinion authors).
- verification: {"level": 1 to 4, "steps": [{"step": "drafted" | "edited" | "security" | "rights" | "reviewed" | "verified", "by": display name or agent role, "kind": "agent" | "person", "at": "YYYY-MM-DD", "ref": commit or record id}]}. The site computes the label from level and shows steps in order; level must match the steps (level 2 needs edited and security, plus rights only where a signed rights note for that story exists; level 3 adds a person's reviewed; level 4 needs two people's verified). Agent steps name the role (for example "editor agent"), not session ids. A step's ref holds a commit id, record id or event id only, never a session URL or session id, because these pages are published (cl-6.security, 5 Dec); a "security" step cites cl-6.security's pass by commit.
- Who may sign a person step: Dinis decides; a person step carries a reference to where the person said it (a session event or a signed record), so it is never claimed loosely.

All 30 published stories are at level 2 today (edited and security). I will fill verification for them from the existing record: editor sign-off and security pass commits, and a rights step only where a signed rights note for that story exists (cl-6.rights, 5 Dec). IPMA is named in the block only once Dinis declares a page that charges nothing and IPMA appears on it (R1).
