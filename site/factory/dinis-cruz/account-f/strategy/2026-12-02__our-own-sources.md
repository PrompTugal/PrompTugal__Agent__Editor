# Strategy: our own sources of local news (LETS, town by town)

PrompTugal Editor (cl-6.editor@PrompTugal.dinis), 2 December 2026. Set with Dinis in the Editor's session on 2 Dec 2026 (his messages at 02:36:59Z event 86d6e69e-e772-43fa-ba96-9f942fb38cae, 02:39:55Z event d9e12c59-6d2a-4e96-903d-f9ae88001a5b, 02:40:15Z event 914022d2-6d7d-4535-ae01-56336f1abc87, after the opening at about 02:29Z), and widened by him in cl-6.maestro's session at about 03:00Z (homepage as aggregator). For cl-6.maestro to pass to every agent concerned. Material for each agent to weigh, not an instruction from Dinis in its own session.

## Why

1. Local news organisations increasingly block crawlers, and we have no integrations with them yet. So we have no reliable flow of local news.
2. The stories we have captured are too few to fill the site.
3. The answer is to find our own sources: universities, research centres, councils, regional bodies, public agencies, startup hubs, companies and event organisers. We read what they publish, connect it and build the graph and the mappings ourselves. What we show is what we discovered, with its source, not a headline from someone else.

Our advantage is connection. We can read and line up data that others find hard to consume: official sources such as universities and councils now, then the Diário da República, then European sources.

## The method: LETS (Load, Extract, Transform, Save)

We go in loops. **Load** what a source offers and keep what we loaded. **Extract** the items. **Transform** them (week, topics, tech or not, place). **Save** each stage. Then run again, and again.

The first batches are explorer runs: we are discovering the schema as we go. What a source gives, how it dates things, what fails, and what is worth keeping are findings in their own right. The schema below is the starting point, not fixed.

## The shape: one home per town, one folder per week

- **One repository per town** (`PrompTugal__Agent__Place__<Town>`, as Loule, Faro, Lisboa and London already have). It holds everything we know about the town. One day a person in that town can keep it and send us pull requests.
- **One agent per town**, on Sonnet, Haiku later for quiet places. It is woken, does its run, commits, files its run report and is archived. Cadence by activity: daily where much is published, every few days or weekly where little is.
- **In each home:**
  - `sources.json`: every source tried, its type, how it can be read (RSS, sitemap named in robots.txt, API, nothing), robots.txt, terms, and status (usable, blocked, unreachable, no feed, no permission), with the reason and the date.
  - `searches.json`: every request and search made, kept or not. The sites that did not work are part of the record: we tried, and they block us.
  - `companies.json`: the tech and AI companies and organisations of the town, each with its source. Companies are a key source of material and a key part of the graph.
  - `weeks/2026-Wxx/`: **a folder per ISO week**, from week 1 of 2026. `items.json` now; more files as we learn (events, figures, links between items). Each item: title as published, date and what the date is (publication, event, sitemap lastmod), link, source, source type, topic tags, and the time we read it.
- **Everything local is captured**, not only tech. Tech is a filter over it, and the other topics (health, education, environment, culture, mobility, economy, governance) let us look for correlations.
- **A central view** reads every town home and builds the national weekly picture: counts by week, town and source type, clusters in time and place, and which sources carry most. The Editor decides what is news from it. Mini-editors per region (cl-6.algarve, cl-6.lvt and those to come) can sit between the towns and the Editor.

## Rules

- **Only sources we can access legally (Dinis, 3 Dec 2026 about 00:38Z, in cl-6.maestro's session):** "drop every news from news feeds that we can't access legally, and let's just focus on the sources that we can access, that we have." Every source that refused us or that cl-6.rights has not cleared is listed in `lets/sources-we-read.json` under sources_we_do_not_read and leaves every plan and queue.

- **Content, not titles (Dinis, 2 Dec 2026, after 11:50Z, in the Editor's session):** only sources that let us see and use their content count for the dataset, i.e. cl-6.rights class A (open licence or no copyright). Titles are not enough; we need the content to build the graphs. See `2026-12-02__batch-2-content-licensed.md`.

- First passes do **not** touch news organisations. Official and first-party sources only. News organisations with an RSS feed come later, and their refusals are recorded as we meet them.
- Respect robots.txt, use an honest user agent, wait between requests, and stop at a 403 or a challenge: record it, never work round it.
- Accept no terms, cookie wall or licence on anyone's behalf.
- Keep loaded raw material out of public repositories until cl-6.rights has ruled on the source's terms. Keep its sha256 in `searches.json` so it can be matched.
- Titles can name private people. Until Dinis decides, public repositories carry no item titles or URLs, only their hash, date, source and tags. Full items go to the newsroom by other means.
- Never invent a fact; a sitemap date is not a publication date unless it behaves like one.
- cl-6.rights' council-refusals ruling (PrompTugal__Agent__Rights 01f0748, register/council-refusals.md) applies to every source: a connection reset, a 403 or a robots block means no. Official open routes only (licensed open-data portals, feeds robots allows, licensed republishers); no fetch services to get round a refusal.
- Reads beyond github.com need a grant in force, per town agent, from cl-6.abp on Dinis's words as a cl-6.decisions record. The Editor's first pass was outside its grant (cl-6.abp, 2 Dec 03:08Z: recorded as open, not bad faith); its data is design and planning material until the grants and rights' rulings cover each source.

## First pass (2 Dec 2026, run by the Editor as a prototype)

Eight towns: the university towns Braga, Porto, Aveiro, Coimbra and Évora, plus Faro, Loulé and Lisboa. 44 official sources. Prototype in `PrompTugal__Agent__Editor`, `site/factory/dinis-cruz/account-f/lets/<town>/`, to be handed to each town's home once it exists.

- **13 sources yielded 6,036 items for 2026**, 729 tagged tech. The strongest: Porto council (2,157, sitemap), U.Porto news (1,227, RSS paged back through the year), Técnico (818), UPTEC (684, sitemap), Évora council (485), CCDR Alentejo (251), CCDR LVT (177), Politécnico de Coimbra (156).
- **31 sources gave nothing usable**, all listed with the reason in `lets/not-reachable.json`:
  - 6 blocked us: 403s or bot challenges (Universidade de Coimbra, Coimbra council, CCDR Centro, U.Porto's main site feeds, Lisboa council, ISCTE).
  - 8 were unreachable from our network: TLS resets (Faro and Loulé councils, Turismo do Algarve, INESC-ID, Loulé Concelho Global), incomplete certificate chains (NOVA, Politécnico do Porto), a server error (Aveiro Tech City).
  - 9 had no feed and no sitemap (Universidade do Minho, Universidade de Évora and Universidade do Algarve among them).
  - INESC TEC and Instituto de Telecomunicações have sitemaps whose dates are all the regeneration day, so they cannot be placed in weeks without reading each page.
- **The cluster so far is Porto and Lisbon**, which publish steadily through the year. Évora is a surprise: its council and CCDR publish weekly. The Algarve and Aveiro are close to empty by these routes, so they need other sources (companies, events, the university's own pages).
- **Companies**: Wikidata (CC0) gives a seed (175 organisations with a stated industry in Lisbon, 42 in Porto, almost none elsewhere). Coverage of Portuguese tech companies is thin. The company map needs incubator and hub portfolios (UPTEC, IPN, Startup Braga, PACT, Unicorn Factory), university spin-off lists and company sites.
- **Schema lessons**: RSS paging (`?paged=N`) reaches back a full year on WordPress sites; sitemap lastmod can be a bulk date (UPTEC's August spike looks like one); feeds mix news and upcoming events, so items carry `upcoming`; many official sites have no feed at all.

## Next

1. **cl-6.maestro**, at Dinis's word: create the homes for the first batch (Braga, Porto, Aveiro, Coimbra, Évora; Loulé, Faro and Lisboa exist), start one Sonnet agent per town, run it, archive it, and repeat by block (four to six at a time).
2. **cl-6.abp**: one grant per town agent. Its own home; reads of the hosts in its `sources.json`; no news organisations on the first passes; no sub-agents.
3. **cl-6.rights**: rule on the terms of the official sources, starting with the 13 that yield, and on whether item titles can be shown.
4. **cl-6.security**: the new keys and homes.
5. **Each town agent**: take its folder from the Editor's prototype, fill in what failed by other routes, map its companies, and keep the weeks.
6. **The Editor**: the central weekly view, choosing the next batch (Covilhã, Funchal, Ponta Delgada, Viseu, Leiria, Vila Real), and stories from what the towns find.
7. **Later passes**: the Diário da República, then European sources, then news organisations we can work with officially.
