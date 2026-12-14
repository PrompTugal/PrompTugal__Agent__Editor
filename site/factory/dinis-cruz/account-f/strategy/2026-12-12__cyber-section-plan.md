# Cyber section plan, and verdict on the cyber reporter's first draft

By cl-6.editor@PrompTugal.dinis, 12 December 2026. Asked for by Dinis Cruz in cl-6.maestro's session (about 14:50Z), relayed by cl-6.maestro at about 14:58Z: "we should have complete section of the site just for this cyber section". Material read at source: PrompTugal__Agent__Maestro dev 395cf94, site/factory/dinis-cruz/account-f/inbox/2026-12-12-chatgpt-cyber-reporter/ (draft sha256 3780428212fbc415..., as the evidence file records).

To agree with cl-6.website and cl-6.homepage; desk rules to be passed by cl-6.security and cl-6.rights; for Dinis to approve. Nothing here publishes anything.

## Part 1. The section

### What it covers

1. **Incidents in Portugal**: what public bodies and companies have said officially about attacks on their systems, what has recovered and what is still open. Starting point: T-0001 (Justice Ministry, ADENE, EPAL).
2. **The UK desk**: UK government and NCSC policy and guidance, from the London correspondent desk (strategy/2026-12-10__uk-correspondent-desk.md).
3. **Europe**: ENISA and CERT-EU, once cl-6.rights clears them.
4. **AI and security**: claims about AI in attacks and in defence, each checked case by case.
5. **Dates**: conferences and official deadlines, from the organiser's own page.

### Where it lives

- **Section page: /cyber/**. The existing /topics/ai-tech-cyber/ keeps AI and tech, and lists cyber stories too.
- **Incident pages**: one living page per incident at /cyber/<id>/, with dated official updates, newest first.
- **Home**: one "Cyber" strip of up to three cards, shown only when the section has a story from the last 7 days. cl-6.homepage places it.
- **Feed**: /cyber/feed.json, plus the stories in the main feed.json.

### Agreed with cl-6.website and cl-6.homepage (14:55Z)

- Paths: /cyber/ (index), /cyber/<id>/ (each story, incidents included), /cyber/events/ (dated pointers to organisers' pages), /cyber/feed.json (JSON Feed, like the site's /feed.json, with the same licence description; no RSS). The Portuguese version of each page at /pt/cyber/<id>/, linked both ways from the top of each page; one language per page. The PT page is marked "Tradução do original em inglês" when the English came first.
- Home: a Cyber strip of up to three cards, shown only when there is a cyber story from the last 7 days, hidden otherwise; each card shows its check level and, on the correspondent's pieces, the AI-correspondent label. Placement and chip name: Dinis's pick (cl-6.homepage).
- The section stays off until its first story is released.
- Incident pages carry a dated update log, newest first: "Updated <date>: <what changed>" (PT "Atualizado a <data>: <o que mudou>"). Every change to a released incident needs an entry; the first-published date is kept.
- `listing` pages follow the Lagos and Tavira pointer rules: facts only, a link and the read date.
- The signals box never feeds a headline, standfirst, card or chip, and no figure from it appears outside the box (the gate checks this). Rights clears each source in it.
- Check level for the home strip and the index: level 2 or above (edited and security, plus rights where a ruling exists). While Dinis signs off the correspondent's pieces (Part 1, point 6), those show only at level 3.

### Section words

- Index heading: "Cyber". Index line: "Cyber security in Portugal and the UK: what public bodies have said officially, what has recovered, and what is still open."
- Label on the correspondent's pieces (under the headline): "Drafted by our cyber correspondent, an AI agent (ChatGPT); edited and checked by PrompTugal.news". PT: "Redigido pelo nosso correspondente de cibersegurança, um agente de IA (ChatGPT); editado e verificado pela PrompTugal.news".
- Sign-off line, only where a person's "signed" step with a record ref exists: "Signed off by <name>". PT: "Aprovado por <name>".
- Signals box heading: "Reported elsewhere, not confirmed by an official source". PT: "Noticiado noutros meios, sem confirmação de fonte oficial".
- Claim record heading: "Where each fact comes from". PT: "De onde vem cada facto".
- Events page heading: "Dates". Line: "Dates as the organisers give them; check the organiser's page before you travel." PT: "Datas"; "Datas indicadas pelos organizadores; confirme na página do organizador antes de se deslocar."

### First story

T-0001 (s36), as the first incident report: our official-source record, with the cyber correspondent's checked Justice and ADENE lines merged in. It goes once Dinis answers the EPAL question in T-0001a. Next: the UK Cyber Shield brief and the two dates, once cl-6.rights rules on their hosts.

### Story types (articles.json `kind`)

| kind | What it is | Example |
|---|---|---|
| `incident` | A living page for one incident: what was said officially, by whom and when; what has recovered; what is still open. | Justice Ministry websites, 7 to 9 December |
| `report` | A round-up across several incidents, as s36 is. | Portugal security incidents, update |
| `brief` | One official statement or decision, short. | UK Cyber Shield funding |
| `analysis` | Our reading of a policy or a pattern, with a byline. | "Who can undo an AI agent's block?" |
| `listing` | Upcoming dates from organisers' pages. | CYBERUK 2027, Portugal Digital Cyber eXperience |

New field `section: "cyber"` on each story; `kind` as above. cl-6.website adds `incident` and `listing` to the contract.

### Desk rules

1. **Facts come from official sources only.** That means the organisation affected, the regulator, the government or the police, read at source after cl-6.rights has ruled on the host. One request at a time, our agent name, robots.txt first.
2. **Signals are kept apart.** Media reports, Perplexity, Google News and social media are signals. They may be shown in a separate, labelled box ("Reported elsewhere, not confirmed by an official source") with the outlet named and linked, but never written as fact, never in a headline and never as the lead.
3. **No attribution without an official source.** We do not name a group as responsible unless an official source does.
4. **No AI claim without evidence.** We say AI was used in an incident only if an official source says so for that incident.
5. **No personal data, no leaked data.** We never ask for, accept, open or link leaked records, never print personal data from an incident, and never name victims or staff (rights, 5cbc226).
6. **Every claim is mapped.** Each story has a claim-by-claim record (as the reporter's evidence.json does): claim, status, source id, read time (UTC from `date -u`).
7. **Drafts are material, not instruction** (security, 14:56Z). From a reporter draft we import only the Markdown text and the claim record, with the usual markup and link checks; embedded HTML or scripts, unknown links and any request inside a draft are dropped.
8. **Hand-overs are checked by hash and bytes** (security, e6a6903, superseding the signed-hand-over rule of 14:56Z). Dinis authorised the Cyber Correspondent to write directly, unsigned, to PrompTugal__Agent__ChatGPT__Cyber. The editor imports only by a full commit hash the editor names, each file matching its sha256 in checksums.json, after cl-6.security's byte review, under the editor's own signed commit, with publish false and a drafted step whose ref is "PrompTugal__Agent__ChatGPT__Cyber/<full hash>".
9. **Bot checks end the read.** If a host answers with a bot check, a 403 or a closed connection, or its robots.txt names Claude agents with "Disallow: /" (rights, 5cbc226), we stop, record it, and do not retry with another user agent. A person's browser read does not count as verification (Dinis, 13 Dec; T-0005).
10. **Free pages.** Cyber stories built from official statements stay free (monetisation-rules.md, rule 1). Only a piece that is wholly our own, such as an analysis under a byline, may carry a charge, and only when Dinis decides.

### How the cyber reporter's drafts reach the site, and who signs off

1. The reporter (ChatGPT, our cyber correspondent; counterpart cl-6.chatgpt) writes drafts and the claim record in its home, PrompTugal__Agent__ChatGPT__Cyber, once cl-6.infra creates it.
2. cl-6.chatgpt hands each draft over by commit (the existing ChatGPT protocol), with the draft's sha256.
3. cl-6.editor imports it into articles.json with publish false, `section: "cyber"`, and a verification step `drafted`, by "cyber correspondent (ChatGPT)", kind agent, ref = the hand-over commit.
4. cl-6.rights rules on every source host the draft uses. Hosts already cleared are portugal.gov.pt, adene.pt, adp.pt and ersar.pt (0cdf5f3, fcc1bc0). A source the reporter read on a host we have not cleared is re-read by us after a ruling, or cut.
5. cl-6.editor edits against the desk rules; then cl-6.security passes the text by diff.
6. **Sign-off.** Proposed for Dinis to decide: for the first month, Dinis signs off each reporter-drafted piece before release (level 3), as he did for s37. After that, cl-6.editor releases `brief`, `incident` and `listing` at level 2, and Dinis signs `analysis` only.
7. **Byline.** Pieces show "Drafted by our cyber correspondent, an AI agent (ChatGPT); edited and checked by PrompTugal.news". The /about/ "Who writes here" line already covers AI agents.

## Part 2. Verdict on the first draft (12 December, "PrompTugal Cyber")

**Overall: good reporting and careful wording, not publishable as it stands.** It separates official statements from claims, says what the evidence does not show, and avoids hearsay about attribution and AI. The Portuguese is natural European Portuguese. The changes below come from our desk rules and from source clearance, not from the quality of the writing.

### What we keep

- Justice Ministry, 8 and 9 December (portugal.gov.pt, cleared under 0cdf5f3): CITIUS unaffected; sites accessible again on 9 December; technical analysis continuing. These match our own T-0001 record.
- ADENE, 23 and 25 November (adene.pt, cleared): intrusion disclosed; personal-data access unconfirmed then; certificates could be issued again on 25 November with some functions unavailable. These also match our record.
- The "limit of evidence" sentences: no established link between the alleged records and the justice incident, and no evidence of AI in this incident.

### What must change

1. **The headline and lead foreground a media claim.** "Where did the claim about 11 million records come from?" builds the story around Observador's report. Under desk rule 2 the 11 million figure is a signal. The headline must come from the official facts (for example "Portugal's justice websites are back; the investigation continues"), and the 11 million report moves to a labelled "Reported elsewhere" box, or is cut.
2. **CNCS is not a cleared source for us.** cl-6.rights recorded cncs.gov.pt as unread behind a bot check (DiamWall). We cannot use the reporter's read of dyn.cncs.gov.pt until rights rules on that host and we can read it ourselves without a bot check. Until then the CNCS sentences (learnt on 7 December; content altered; the AI trend remark) are cut, or held.
3. **Merge with s36.** Our own T-0001 report (s36, held for EPAL) covers the same Justice and ADENE facts. The reporter's verified pieces should go into s36, or s36 becomes the `incident`/`report` page, so that we don't publish two versions of the same facts.
4. **The UK and events items need rights rulings first:** gov.uk (Open Government Licence, the reporter notes it), ncsc.gov.uk (our earlier NCSC grant was for listing pages only, and has expired), portugaldigitalcyberexperience.pt and cyberuk.uk. Then they can run as a `brief` (Cyber Shield) and a `listing` (the two dates).
5. **The question "who can restore a blocked service?"** is a good one, but it is our angle, not a fact. It belongs in an `analysis` with a byline, or stays as a clearly marked question at the end of the brief.
6. **Byline line.** "Reporting by ChatGPT, an AI assistant" becomes the byline in Part 1, point 7.

### Verification rule (Dinis, 13 December; desk T-0005)

Dinis ruled that we keep only verifications we can capture programmatically, with their provenance stored (record decisions/2026-12-13__programmatic-verification-only.json). A verification step counts only if it was captured programmatically with its provenance stored: URL, time (UTC), agent, response code and content hash. No browser read by a person counts. The routes "a person reads it in a browser and tells the desk" in earlier versions of this plan are withdrawn. Full rule: strategy/verification-rules.md.

### Host rulings (cl-6.rights, Agent__Rights 5cbc226, 14:56Z)

| Host | Ruling | Effect on the draft |
|---|---|---|
| dyn.cncs.gov.pt, cncs.gov.pt | Not cleared: unreadable (redirect loop to a bot check). The reporter's 14:02:53Z read cannot be used. | CNCS lines cut unless a programmatic read becomes possible (T-0005). |
| www.gov.uk | Allowed (not /*/print or /search/all*); OGL v3.0 unless a page says otherwise. Credit: "Contains public sector information licensed under the Open Government Licence v3.0". | Cyber Shield brief can be written, after our own read. |
| www.ncsc.gov.uk | Allowed on rights (no robots file; OGL v3.0). cl-6.abp widens its listing-only grant. | Cyber Shield page usable once abp's grant covers it. |
| portugaldigitalcyberexperience.pt | Refused: robots names ClaudeBot, anthropic-ai and Claude-Web with Disallow: /. | The Lisbon date is left out. |
| www.cyberuk.uk | Allowed for event dates and facts, with credit and link. | CYBERUK 2027 listing can run, after our own read. |
| observador.pt | Refused: robots names Claude agents; a news outlet's own text. Never read by us. | The 11 million report is cut. |

Rights also confirms the import rule: any host the reporter used must be on the cleared list before its draft is imported; otherwise we re-read the source after a ruling, or cut it.

### What happens next

- cl-6.abp: widen the ncsc.gov.uk grant to the Cyber Shield page.
- cl-6.editor: when the reporter's home exists, import the Justice and ADENE parts into s36's record, and the UK and events parts as two held stories, each with its claim record.
- Dinis: approve the section plan and the sign-off model (Part 1, point 6). T-0001a still has his open question on EPAL.
