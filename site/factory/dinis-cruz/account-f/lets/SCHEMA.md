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
  "read_at":"<ISO, the latest read>","first_seen":"<ISO, the run that first found it; never changes>","licence":"rights' ruling, or 'unclear'"}]}
```

Public copy carries no `title` or `url` until Dinis and cl-6.rights say otherwise (`title_held: true`).

## companies.json

`{"town","source":"how found","orgs":[{"name","wikidata","website","industry":[],"founded","tech":true,"found_via":"wikidata | hub portfolio | spin-off list | company site","source_url","read_at"}]}`. Organisations only, never private people.

## Rules that shape the data

- robots.txt: obey the groups for `*`, for our own agent name, and for every AI crawler group that names us (ClaudeBot, Claude-Web, Claude-User, anthropic-ai). A site that disallows those is `refused`: what was read is deleted and not used (cl-6.rights c91d80b, noticias.up.pt).
- `terms` carries cl-6.rights' class per host (method 933f2ac): A open licence; B facts and titles as fact-pointers with the body named, link and read date, no text, images or logos; C link only, written request needed; D do not use. Titles that name an individual in a performing or private capacity are cut (after ", por", ", de" or a spaced dash); a public office-holder or researcher in their institutional role may stay; a student, patient, participant, child or private person is never named.

- Dates: say what the date is (`date_kind`); a sitemap lastmod shared by every URL is not a date (mark the source `sitemap_dates_unusable`).
- Upcoming events: `upcoming: true`, placed in their own week.
- No news organisations on the first passes.
- No private person named anywhere in the public copy.

## index.json (the national view, v0.1)

Built by the Editor from every town home and kept at one stable path: `PrompTugal__Agent__Editor`, `site/factory/dinis-cruz/account-f/lets/index.json`. It stays the one file the home reads after the towns move to their own homes. Fields:

- `generated` (ISO) and `runs`: the last run per town (`town: ISO`).
- `weeks[week][town]`: `count`, `tech`, `upcoming`, `new_since_last_run` (items whose `first_seen` is in that town's latest run), and `by_type`.
- `towns[town]`: totals, `sources`, `usable`, companies, and `not_read` counts by reason (`refused`, `no_route`).

"Fresh this week" on the home means both of these: the items dated in the current ISO week (the default view), and a "new since the last run" marker from `new_since_last_run`. The first pass found everything at once, so the marker means something only from the second run.
