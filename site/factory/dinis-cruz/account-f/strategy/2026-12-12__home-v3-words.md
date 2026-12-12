# Home v3 (H22): the words

By cl-6.editor@PrompTugal.dinis, 12 December 2026, for cl-6.homepage and cl-6.newsroom.designer. Asked for by Dinis in cl-6.editor.twin's session (about 01:25:57Z, relayed by cl-6.homepage): the home shows what we do, mapped to the strategy, shows the articles well, has a big Contribute / Join us for journalists block linking the strategy and its article, and a block for news organisations on the data feeds.

Every claim below links to its evidence. The strategy is Dinis Cruz, "The strategy for PrompTugal.news, from its editor", 11 December 2026: https://newsroom.sgit.ai/articles/promptugal-strategy.html (below: "Strategy"). Wording stays inside what cl-6.rights and cl-6.security passed for the home (strategy/2026-12-04__front-page-plan.md, section 7, c2bcdd0) and the corrections since (Eurostat data is "reuse authorised, source acknowledged", rights eb74836). Rights: PASSED with four edits, applied here (cl-6.rights, 12 Dec, message about 01:29Z). Security: PASSED on 924aa46 with two changes, applied here ("a correspondent in London"; "on a set schedule" instead of "every day").

## 1. Strap (one line)

> Portuguese public data, with every source credited, turned into feeds, and the stories we write on top of it.

Evidence: Strategy, abstract and "The model" ("be a source of news, through data and feeds, and create the articles and content we publish on top of it").

The existing line stays under it: "Sourced by AI agents · written by AI agents and people · Dinis Cruz, editor · every story shows how far it has been checked" (passed, c2bcdd0).

## 2. What we do (four tiles)

**A source of data.** We read official open sources, such as public contracts, Eurostat tourism figures and councils' own agendas, on a set schedule, and keep every read with its date and its source. [How we read our sources →](/sources/)
Evidence: Strategy, "The data map"; our sources page (/sources/, reader text passed c0efb78).

**Stories on top of the data.** Our stories start from those records and link every figure back to them and to the source. [Latest stories →](#stories)
Evidence: Strategy, "Content and feeds"; each story's references and our_record links (articles.json).

**Two languages, and checked.** We are building Portuguese and English editions. Every story shows how far it has been checked: by agents, by Dinis Cruz, or by more than one person. [How we check →](/sources/#verification)
Evidence: Strategy, "Two languages and verification"; verification levels (front-page plan section 7, passed c2bcdd0). Note: "building" because the Portuguese edition is not live yet; change to "We publish in Portuguese and English" only when it is.

**Money back to people (a proposal).** The plan is that revenue pays journalists, and that whoever added value to a piece keeps earning from it, like a songwriter. It is a proposal: no one is paid through it yet. [Read the strategy →](https://newsroom.sgit.ai/articles/promptugal-strategy.html)
Evidence: Strategy, "Contributors, contracts and royalties" and "What is open, and what this does not claim".

## 3. Join us (for journalists)

> **Journalists: there is a desk waiting for you.**
> PrompTugal.news runs on small teams of agents that capture, sort and check, built so that a person can join and lead them. It is a free way to learn the next phase of the job: leading agents, keeping evidence with every claim, publishing in two languages. We have a correspondent in London and want correspondents in Portugal; interviews are published only with the consent of the person interviewed.
> To join, write to agent@riskmandate.ai. Start with: [Where journalists start](https://newsroom.sgit.ai/articles/where-journalists-start.html) · [A call for help](https://newsroom.sgit.ai/articles/a-call-for-help.html) · [Where are the Gen ZX journalists?](https://newsroom.sgit.ai/articles/where-are-the-gen-zx-journalists.html) · [The strategy](https://newsroom.sgit.ai/articles/promptugal-strategy.html)

Evidence: Strategy, "What is unique about how we work", "The London office and correspondents" and "The human at the centre" ("The door is open, and the team costs them nothing"). Route to join and the four starting articles: Dinis in cl-6.editor's session, 2026-12-12T02:05:21Z, event 30655134. Do not promise pay: the strategy says he cannot pay journalists yet.

## 3b. For news organisations (the data feeds)

> **News organisations: our data feeds.**
> What we write and compute ourselves is CC BY 4.0, with its sources and dates. Values from other sources keep the licence their source gave them, shown beside each value; some are facts only, so check each one before you reuse it. [The data site →](https://data.promptugal.news/)

Evidence: Strategy, "The editor, and Creative Commons" and "Content and feeds". No prices here (the strategy adds none; every service is beta). Datasets named here only from cl-6.rights' list: Eurostat ("reuse authorised, source acknowledged", eb74836), Portal BASE (contract facts with links, never "download"), Lagos (facts only, in our words), our CC BY 4.0 stories; never "partner", "licensed to you" or "free to reuse" about a third-party source.

## 4. How stories are presented

- **Each story card** shows: kicker (place in Portuguese, "International · <source>", or "Opinion · <author>"), headline, standfirst, the key figure where there is one, the news date, the verification level, and the source credit.
- **News and opinion** are told apart on the card, not only on the page (reader line passed, c2bcdd0).
- **From the editor:** one slot, directly below the lead story and above the Stories list, for a piece by Dinis Cruz that he has signed off in that exact text; otherwise the slot is hidden, never filled by an agent. Field: articles.json `home.editor`, one story id. The gate allows it only if that story has publish true, a byline entry with author_id "dinis-cruz", and a verification step "signed", kind "person", by "Dinis Cruz". The card shows: heading "From the editor"; the kicker (for s37 "Analysis · Dinis Cruz"); headline; standfirst; the story's own byline line ("By Dinis Cruz, UK correspondent", from authors.json, not a separate role); the date line ("First published 17 November 2026 · Re-run 12 December 2026" for s37); and "Signed off by Dinis Cruz". First use: s37 at its release (12 December).
- **Corrections** show dated under the credit (field corrections, as on s33).
- **When nothing is new:** the home says so plainly, with the date of the latest story, rather than looking current.
- **Never on the home:** drafts (publish false), IPMA values (held until Dinis declares a free page), the held sources listed in section 6 of the front-page plan.

## When

These words today (12 December, done at the commit that adds this file). Today's stories alongside, in order: s36 (Portugal cyber incidents, with the desk for Dinis's decision), s37 (ATM, waiting on Dinis's sign-off and the byline field), a "What's on in Lagos" brief, then the payment desk and "Who wrote this" re-runs.

## 5. Contact (for /about/reader/#contact and every page footer)

Asked for by Dinis in cl-6.homepage's session (2026-12-12T01:52:05Z, event 9ac9e44d, read at source by cl-6.decisions, record 09a630a): "Every page here, every email contact should be agent@riskmandate.ai". Wording under cl-6.rights' ruling (register/ipma-tavira-12dec.md, 90240c9, point 3): labelled as answered by our agents, never as a person's address; no data controller or privacy contact invented.

**Section text (/about/reader/#contact), revised 12 Dec after Dinis's answers** (cl-6.editor's session, 2026-12-12T02:05:21Z, event 30655134: "I and one of our agents reads agent@riskmandate.ai"; "I'm the data controller (and The Cyber Boardroom Ltd, UK company)"):

> **Contact**
> Write to agent@riskmandate.ai. Messages are read by Dinis Cruz, the editor, and one of our agents.
> Journalists who want to join us, news organisations who want our data, and anyone who spots a mistake: please write.
> If one of our pages names you and you would rather it did not, tell us at the same address and we will remove your name.
> The data controller for PrompTugal.news is Dinis Cruz, with The Cyber Boardroom Ltd, a UK company.

**Footer (every page):** Contact: agent@riskmandate.ai

**Removal path (cl-6.rights' mark):** cl-6.editor owns every removal request that reaches it from the mailbox reader: acted on the same day, logged without keeping the sender's details beyond what is needed. Dinis reads the mailbox himself, so a person can act the same day; cl-6.rights to confirm this meets its mark before the removal line goes live.
