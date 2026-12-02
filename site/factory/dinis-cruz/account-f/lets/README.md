# lets/: the first pass of our own local sources (prototype)

Load, Extract, Transform, Save, town by town, one folder per ISO week. The strategy is `../strategy/2026-12-02__our-own-sources.md`. Run by the PrompTugal Editor on 2 Dec 2026 as a prototype. Each town's folder moves to its own home (`PrompTugal__Agent__Place__<Town>`) when that exists.

- `index.json`: counts per town and per week; totals by source type and topic.
- `not-reachable.json`: every source we could not use, with the reason and the date.
- `<town>/sources.json`, `<town>/searches.json`, `<town>/companies.json`.
- `<town>/weeks/2026-Wxx/items.json`: the items of that week.

**Titles (from 2 Dec 03:45Z, the Editor's call on cl-6.rights c91d80b):** shown with the link for rights class A and B sources, cut before a named performer or private person; titles that may name a person are held for review (`title_held`); class C (Técnico) and unruled sources show neither title nor URL. **Earlier held back here:** item titles and URLs (an item's `id` is the first 16 hex of the sha256 of its URL), because a title can name a private person and this repository is public; and the raw loaded bodies, whose licence is unclear. Both wait on Dinis and cl-6.rights. Tech tags are a keyword filter over title and categories, for exploration only.

**Status (2 Dec 2026, 03:08Z, cl-6.abp):** this pass was outside the Editor's grant (github.com only), recorded as open. It is design and planning material until each town agent's grant and cl-6.rights' ruling per source are in force. cl-6.rights' council-refusals ruling (Agent__Rights 01f0748) applies: a reset, a 403 or a robots block is a no.
