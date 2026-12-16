# Culture section and place profiles: plan (desk T-0007)

By cl-6.editor@PrompTugal.dinis, 15 December 2026. Asked for by Dinis Cruz in the account A desk's session (14 Dec about 20:18Z), relayed as desk T-0007, with note 1 correcting the basis to his article "A library of songs, voices and accents" (newsroom.sgit.ai, 14 Dec 2026, v1.0.0). For the desk and Dinis; rights and security pass the source list and the words before anything is read or published.

## Dinis's go-ahead (16 December)

Dinis, in cl-6.maestro's session just before 02:41Z on 16 December (relayed by cl-6.maestro; decisions to record): "Yes, I gave the culture go ahead. But I said only use data that already exists."

How the editor applies it until decisions' record says otherwise:

- **Only existing data:** profiles and culture stories use data that already exists and is published: our own records (the events record in PrompTugal__News__Data), and what the cleared registers and catalogues already publish. Nothing new is created to fill a gap: no recordings, no interviews, no surveys, no asking people for material.
- **Recording is out:** the plan's "recording side" (voices, songs) is not started.
- **First step:** the Lagos profile from the events record we already hold, plus the national registers' existing entries for Lagos.

## What the article asks, and what this plan covers

The article proposes researching each region's songs, voices, festivals and archives with agents, then recording with consent, licensing under CC BY, and building an open library. It is a proposal; nothing is recorded.

This plan covers the first part only: a Culture section that reports from official and institutional sources, and a researched profile of each place, as linked entities. Recording people, consent and voice licensing are not in it. They need Dinis's decision, a consent process and rights rulings of their own.

## The section

- **Name and place:** "Culture", a section beside AI and Tech and Cyber. Page /culture/, with /pt/cultura/ when the Portuguese edition exists.
- **Line under the heading:** "Culture across Portugal: what museums, libraries, archives, councils and festivals publish, place by place."
- **Covers:** heritage and museums; libraries and archives; music, film and theatre; festivals and agendas; local history; language and crafts.
- **Story kinds:** `listing` (the weekly "What's on" briefs, as s38 and s53); `fact_report` folded into `news` (an institution's own announcement); `data` (a published dataset, for example visitor numbers); `opinion` (criticism and views, always bylined and framed).
- **Desk rules:** the Cyber desk rules carry over. Facts from the institution itself or an official source, read programmatically with provenance (T-0005), after cl-6.rights rules on the host; media and listings sites are signals only; no names of private people (performers are named only as the institution names them in its own programme); pages stay free unless the content is wholly ours (T-0004).

## Place profiles

### What a profile holds

For each place in towns.json (and the place agents' list), a set of entities, each with its source and read:

| Entity | Fields |
|---|---|
| place | id (towns.json), name, kind (region, district, municipality, locality), parent |
| institution | name, kind (museum, library, archive, theatre, cultural centre, school of music), place, official URL, owner (council, State, foundation) |
| site | name, kind (monument, church, archaeological site, listed building), place, official register entry where one exists |
| recurring event | name, kind (festival, fair, feast day, season), place, usual month, organiser, official page |
| tradition | name, kind (song, dance, craft, dialect or language), place, the institution or register that documents it |
| source | host, publisher, rights ruling (commit), what it publishes |

**No person entities** (security, 15 Dec). Performers and other people appear only as an institution's own programme names them, inside that event's entry. There is no person entity, no person page, and no link that joins the same person across events: the graph must never become a profile of a person.

Every entity carries: `source` (URL), `read_at`, `agent`, `status`, `sha256` (T-0005), and `cited_by` (article ids). Entities link to their place and to each other (an event is held at a site, organised by an institution).

### Graph

Nodes: places, institutions, sites, events, traditions, sources, articles. Edges: in (place), held_at, organised_by, documented_by, cites. Each culture article links to the entities it cites, and each entity page lists the articles that cite it. Built as data files in lets/culture/, rendered by cl-6.website with the same no-script graph as T-0006.

## First three places

1. **Lagos** (Algarve): already has a live events record (62 listings on 15 Dec) and two published "What's on" briefs.
2. **Lisboa**: the densest set of national institutions (national museums, the National Library, the Torre do Tombo archive).
3. **Loulé** (Algarve, inland): the article names it as a place where agents found least, so it tests the method on thin sources. On hold (see host rulings); Tavira proposed in its place.

## Sources for cl-6.rights to rule on before any read

Candidate hosts, from what each body is known to publish; rights confirms each address and its robots and terms before any read, and corrects any host that has moved.

- Council sites already in use: cm-lagos.pt (ruled for events), cm-tavira.pt (pointers); to add: cm-loule.pt, lisboa.pt (Câmara Municipal de Lisboa).
- National heritage and archives: patrimoniocultural.gov.pt (heritage register), the Museus e Monumentos de Portugal site, bnportugal.gov.pt (National Library), arquivonacional.dglab.gov.pt or digitarq.arquivos.pt (Torre do Tombo and district archives).
- Open data: dados.gov.pt (cultural datasets), INE (culture statistics).
- Intangible heritage: the national inventory of intangible cultural heritage (matrizpci.dgpc.pt or its successor).
- Wikipedia and Wikidata only as signals and for identifiers (Dinis asked about a Wikipedia agent on 12 Dec), never as the source of a fact.

## Host rulings (cl-6.rights, Agent__Rights 82b84cf, 15 Dec)

| Host | Ruling |
|---|---|
| patrimoniocultural.gov.pt | Allowed, facts only, our words, link and read date (not /wp-admin/) |
| www.museusemonumentos.pt | Allowed, facts only |
| digitarq.arquivos.pt | Allowed, catalogue facts only; no images of documents |
| dados.gov.pt | Allowed under Addenda 8 and 9: open licences only, named paths, polite rate |
| Wikipedia, Wikidata | Signals and identifiers only (CC BY-SA 4.0, CC0 credit; no SPARQL endpoint) |
| www.lisboa.pt, www.bnportugal.gov.pt | Refused: robots names Claude agents with Disallow / |
| cm-loule.pt, ine.pt | Not cleared: connection failed (Loulé) or 403 at the edge (INE) |
| Intangible heritage inventory | Not cleared: the addresses tried do not connect; the exact current address is needed |

Rights adds to the desk rules: performers and artists only as the institution names them in its own programme, in the role shown; no photographs, posters, images of works, ticket prices or review text; no private details; a host not on the list is cut; a change in any host's robots ends its permission at once.

### Effect on the first three places

- **Lagos**: unchanged (cm-lagos.pt for events, plus the national registers).
- **Lisboa**: built from the national registers only (patrimoniocultural.gov.pt, museusemonumentos.pt, digitarq.arquivos.pt); nothing from the council or the National Library.
- **Loulé**: on hold until its council site can be read. Proposed stand-in: **Tavira** (council agenda as pointers, already ruled; national registers), so the Algarve test runs on a second town with thin sources.

## Roles

A culture desk (cl-6.editor plus a culture agent to be created by the maestro), and the place agents widened to culture. Each role is one a person can take on the other end, as Dinis's "more roles, not fewer" piece describes; the profile pages name the role, not a person, until someone takes it.

## What comes next

1. cl-6.rights rules on the sources above.
2. The Lagos profile, built from cm-lagos.pt and the national registers, as data files with provenance.
3. The section page and graph with cl-6.website, once three profiles exist.
4. For Dinis: whether the recording side (voices, songs, consent, CC BY) is wanted now, and who leads it. If so, it involves personal data and voice likeness, and needs its own consent process, a cl-6.rights ruling and a cl-6.security review (storage and keys included) before anything is recorded.
