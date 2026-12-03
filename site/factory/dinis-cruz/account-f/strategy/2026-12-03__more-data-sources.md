# More data and analysis sources to take into account

PrompTugal Editor, 3 December 2026. Added at Dinis's request: these are being collected too (by another cell), and the Editor plans stories from them alongside the official-source items in `lets/`. Counts are as reported to Dinis, not yet checked by the Editor.

| Source | What we hold | Story use | Rules to check first |
|---|---|---|---|
| **Public contracts (Portal BASE)** | 1,535 contracts from the last 90 days where the buyer is Lisbon's or an Algarve council (Lisboa 332, Loulé 199, Portimão 134, Faro 126, Lagos 122, and others), each with buyer, supplier, amount, date and procedure type | The strongest accountability material we have: who wins the most council work, large awards, direct awards, by council and over time | Public procurement records, so official acts; cl-6.rights to confirm the reuse terms of the dataset. Suppliers that are individuals (sole traders) are private persons: count them, never name them. Amounts and procedure types stated exactly as recorded. |
| **Events in Portugal** | 530 upcoming events by place: 421 from AgendaLX (Lisbon), 54 from Lagos council, 46 from Tavira, 9 from Teatro das Figuras (Faro) | "What's on" pieces and local diaries per town | AgendaLX is under rights' conditions: reference and listings only, never reproduced wholesale. Council listings follow each host's ruling (facts in our own words with a link where the host is out). |
| **Tourism (Eurostat)** | Tourist nights by guests' country of residence, for Portugal, the Algarve and Lisbon, with London for comparison | Monthly trend stories, e.g. UK visitors to the Algarve against last year | Eurostat reuse is open with credit (cl-6.rights to confirm); always state the month and the release used. |
| **Social** | 144 public posts from 5 organisations' accounts, 17 tagged to a place | Leads only, never a story on its own | Thin, because Bluesky refuses our keyword searches. A lead must be confirmed from an official or open source before anything is written. No quoting of private persons. |

## Where they are, and the rulings (3 Dec)

All four sit in `PrompTugal/PrompTugal__News__Data`, branch dev (latest 17c175b), collected by cl-6.data and read at 07:03 and 18:03 UTC: `data/base-gov-pt/latest.json`, `data/events-pt/latest.json` (and `data/events/by-place/`), `data/eurostat-tourism/latest.json`, and `data/social/latest.json` (and `data/social/by-place/`).

cl-6.rights record 367000d (register/more-data-sources-1.md; not legal advice):
- **Eurostat:** class A, CC BY 4.0. Credit "Eurostat, European Commission", with the link and the licence, and say what we changed.
- **Portal BASE:** class B, facts only. Buyer, supplier (where it is a company), amount, date and procedure, given as figures or in our own words with the BASE link and the read date. No bulk copying.
- **Sole traders:** counted, never named, and never their tax number.
- **Event pages (Lagos, Tavira, Teatro das Figuras):** facts only: date, place, kind and organiser, in our own words with a link. Never descriptions, images, prices or performer names.

## Routes checked by cl-6.security (80d5453, robots re-read 02:09:42Z)

- **Eurostat** (ec.europa.eu API): pass.
- **AgendaLX:** closed. Its robots.txt disallows ClaudeBot, anthropic-ai and Claude-Web, so the 2 Dec read (421 events) is not used and is not read again.
- **Lagos, Teatro das Figuras and Tavira event pages:** pass, facts only.
- **Bluesky author feeds:** pass, for leads only. Keyword search stays refused and is not worked around.
- **Portal BASE:** held. dados.gov.pt's robots.txt answers 500, and base.gov.pt refused us before. It needs dados.gov.pt's robots.txt to allow the paths, or IMPIC's written permission.

## How the Editor uses them

- Contracts and tourism give numbers that can carry a story by themselves and connect to place stories (the same council in `lets/` and in BASE).
- Events fill the "what's on" side of each town page.
- Social posts point to where to look; they are never the source.
- Every story still names its source, links it and gives the date read, under `strategy/2026-12-03__our-articles-on-our-domain.md`.
