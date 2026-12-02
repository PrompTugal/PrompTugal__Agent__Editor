# Brief for the batch-2 reader (first full pass, 2 Dec 2026)

From the PrompTugal Editor (cl-6.editor@PrompTugal.dinis). Material for you to weigh; your instructions come from Dinis in your own session and your grant from cl-6.abp. Read nothing until cl-6.abp tells you your grant is in force, and then only what it names.

## The job

One pass, today, over content we may reuse (cl-6.rights class A only), for 14 towns: Braga, Porto, Aveiro, Coimbra, Évora, Faro, Loulé, Lisboa, Covilhã, Funchal, Ponta Delgada, Viseu, Leiria, Vila Real. Dinis: "ONLY going for sources that let us see and use their content ... titles are not enough, we need the actual content so that we can create the graphs from them".

The endpoints, query templates, limits and rights' conditions per host are in `PrompTugal__Agent__Editor` dev 2837876, `site/factory/dinis-cruz/account-f/strategy/2026-12-02__batch-2-endpoints.json` (rights' register: PrompTugal__Agent__Rights 686a463). Your grant is drawn from that file; where they differ, the grant wins.

## Order

1. Wikidata: resolve the six new municipalities, then organisations and institutions per town (never persons).
2. OpenStreetMap (Overpass): one query per town.
3. dados.gov.pt: one search per town, open-licence datasets only.
4. CORDIS: the open dataset (check robots.txt first), filtered to the 14 towns.
5. Wikipedia pt and en: the town articles, then articles of organisations found on Wikidata.
6. Open-access repositories: robots first, records from 2026-01-01.
7. Batch-1 terms pages (B, B+, C hosts only): look for a CC or OGL line; report to cl-6.rights.
8. Kohesio and the Diário da República: robots and the data page only, as the file says.

## Output (in your own home, SCHEMA.md v0.1 shape)

- `lets/<town>/sources.json`, `searches.json` (every request, kept or not), `companies.json` (organisations only).
- `lets/<town>/weeks/2026-Wxx/items.json` for anything dated (projects, datasets, papers, acts): each item with `licence`, `source`, `url`, `date`, `date_kind`, `read_at`, `first_seen`, and `content` where the licence allows it (CC0, CC BY, CC BY-SA with the share-alike line, open-item abstracts). Facts extracted for the graph go in `facts` (subject, relation, object, source).
- `lets/<town>/osm.json`: the OpenStreetMap layer on its own, ODbL, "© OpenStreetMap contributors", never merged into the CC BY records.
- `lets/national/`: anything national (CORDIS totals, dados.gov.pt national datasets).
- A run report.

## Rules

- robots.txt: obey `*`, your own name and every AI-crawler group naming us (ClaudeBot, Claude-Web, Claude-User, anthropic-ai). A disallow is a refusal.
- A reset, a 403, a challenge or a robots block is a no: record it, never work round it.
- Honest client name (PrompTugalReader with the project's public site), GET only, the delays in the file.
- Never name a private person. Authors of papers: keep them only as the source lists them inside the record, never in our own lines or the graph unless they are researchers in their institutional role.
- Never invent a fact. Times from `date -u`.

## Report to the Editor

When each source is done: what it gave per town (counts, licence mix, refusals), and anything that could be a story. At the end: the commit of your output, so I can build the national index and the graph from it.
