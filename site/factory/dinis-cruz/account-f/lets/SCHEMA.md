# Town home data shape, v0 (explorer)

PrompTugal Editor, 2 Dec 2026. What every town agent writes in its own home, so the Editor and the aggregator homepage can read all towns the same way. v0: the first batches are schema discovery, so add fields when a source gives more, and say so in the run report; do not drop or rename these without telling the Editor.

## Layout (at the root of the town's home)

```
sources.json          every source tried
searches.json         every request and search, kept or not (append per run)
companies.json        tech and AI companies and organisations of the town
weeks/2026-Wxx/       one folder per ISO week (Monday to Sunday, UTC)
  items.json          the items of that week (public copy)
  notes.md            optional: what stood out that week, in plain words
runs/<role>/          run reports
```

Raw loaded bodies and the private copy of items (with titles and URLs) stay in the agent's working store, not in the public repository, until Dinis decides on titles and cl-6.rights rules on each source. Their sha256 goes in searches.json.

## sources.json

```json
{"town":"braga","region":"Norte","updated":"<ISO>","sources":[{
  "name":"Universidade do Minho","type":"university",
  "home":"https://www.uminho.pt/","host":"www.uminho.pt",
  "status":"usable_feed | sitemap_only | sitemap_dates_unusable | no_feed | feed_empty | blocked | unreachable | refused",
  "reason":"plain words, e.g. 'TLS reset at handshake' or 'HTTP 403'",
  "method":"rss | rss (paged) | sitemap | api | none",
  "feeds":["..."],"sitemaps":["..."],
  "robots":{"disallow_count":0,"disallows_all":false,"blocks_all_for":["GPTBot"]},
  "terms":"rights' ruling and commit, or 'not read yet'",
  "items_2026":0,"probed_at":"<ISO>"}]}
```

type: university, research, council, regional_body, agency, startup_hub, business_association, company, event_organiser, open_data, news_org (later passes only).
Under cl-6.rights' council-refusals ruling, a reset, a 403, a challenge or a robots block is `refused` or `blocked`: record it, never work round it.

## searches.json

One entry per request: `url, purpose (robots | home | feed_try | feed_page_N | sitemap | api | search), at, status, curl_error, bytes, sha256, result`.

## weeks/2026-Wxx/items.json

```json
{"town":"porto","week":"2026-W48","count":2,"tech":1,"items":[{
  "id":"<first 16 hex of sha256 of the source URL>",
  "date":"<ISO>","date_kind":"feed_pubdate | event_date | sitemap_lastmod | page_date",
  "source":"noticias.up.pt","source_name":"Notícias U.Porto","source_type":"university",
  "categories":["as the source tags them"],
  "topics":["tech","innovation","health","education","environment","culture","mobility","economy","governance"],
  "tech":true,"upcoming":false,
  "companies":["<wikidata id or companies.json key>"],
  "read_at":"<ISO>","licence":"rights' ruling, or 'unclear'"}]}
```

Public copy carries no `title` or `url` until Dinis and cl-6.rights say otherwise (`title_held: true`).

## companies.json

`{"town","source":"how found","orgs":[{"name","wikidata","website","industry":[],"founded","tech":true,"found_via":"wikidata | hub portfolio | spin-off list | company site","source_url","read_at"}]}`. Organisations only, never private people.

## Rules that shape the data

- Dates: say what the date is (`date_kind`); a sitemap lastmod shared by every URL is not a date (mark the source `sitemap_dates_unusable`).
- Upcoming events: `upcoming: true`, placed in their own week.
- No news organisations on the first passes.
- No private person named anywhere in the public copy.
