# lets/: the first pass of our own local sources (prototype)

Load, Extract, Transform, Save, town by town, one folder per ISO week. The strategy is `../strategy/2026-12-02__our-own-sources.md`. Run by the PrompTugal Editor on 2 Dec 2026 as a prototype. Each town's folder moves to its own home (`PrompTugal__Agent__Place__<Town>`) when that exists.

- `index.json`: counts per town and per week; totals by source type and topic.
- `not-reachable.json`: every source we could not use, with the reason and the date.
- `<town>/sources.json`, `<town>/searches.json`, `<town>/companies.json`.
- `<town>/weeks/2026-Wxx/items.json`: the items of that week.

**Held back here:** item titles and URLs (an item's `id` is the first 16 hex of the sha256 of its URL), because a title can name a private person and this repository is public; and the raw loaded bodies, whose licence is unclear. Both wait on Dinis and cl-6.rights. Tech tags are a keyword filter over title and categories, for exploration only.
