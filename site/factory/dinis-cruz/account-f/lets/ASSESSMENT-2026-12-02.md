# First full pass, 2 December 2026: how good is the dataset?

PrompTugal Editor. Fourteen towns, two passes: batch 1 (44 official sites, titles and facts, rights class B) and batch 2 (open sources whose content we may reuse, class A; cl-6.reader, PrompTugal__Agent__Reader ccca606). Counts in `index.json`.

## The short answer

**Strong on entities, thin on dated content, and the strongest limit is refusal, not absence.**

- **Entities (the graph's nodes): good.** Wikidata gives 753 organisations across the 14 towns (CC0), 171 of them tech by industry: Lisboa 380 (97 tech), Porto 121 (25), Coimbra 48 (17), Braga 42, Funchal 40 (11), Leiria 36, the rest 6 to 15. Lisboa's lead is partly how Wikidata records headquarters (against the city item).
- **Dated content we may reuse: thin.** 63 open datasets dated 2026 tied to a town (Lisboa 33, Coimbra 9, Ponta Delgada 7, Évora 4, the others 0 to 2) and 25 national. Mostly geography and municipal open data, not news.
- **Dated content as pointers (class B): plentiful where it exists.** 4,125 items from 11 official sites in 2026: Porto council 2,157, Lisboa 1,037, Évora 736 (every single week), Coimbra 156; Braga, Faro and Loulé thin; Aveiro none. Titles and links only; no content.
- **Refusals dominate.** Of 44 official sites, 10 refused us (five name AI crawlers). Of the open sources, CORDIS bars its data path to all crawlers, 5 of 14 university repositories bar Claude by name, 5 reset the connection, 2 fail TLS checks, 2 redirect away; Kohesio is script-only; Wikipedia rate-limited us. An open licence does not mean open to AI readers.

## What it means

1. The graph can start now: organisations by town and industry (Wikidata), with open datasets attached by publisher and place.
2. News content under our own licence will not come from crawling. It will come from integrations and permission: university communication offices, councils and hubs that agree to give us their feeds, the EU portals by download, and people placing files we may use.
3. Évora is the model of a town that publishes weekly; Aveiro, Faro and Loulé are where we cannot see.

## What is blocked on a decision

- About page: a contact route and a grant to write content/about (Wikipedia retry waits on it).
- CORDIS: files placed by a person, or a data.europa.eu route.
- OpenStreetMap: Overpass robots.txt in the reader's grant.
