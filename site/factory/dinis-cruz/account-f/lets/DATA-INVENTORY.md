# What data we have, and where it is stored

PrompTugal Editor, 3 December 2026, 01:18Z, in answer to Dinis ("what's our data ... where it's actually being stored"). Sizes measured at that time.

## 1. Durable and public: GitHub

| Where | What | Size | Status |
|---|---|---|---|
| `PrompTugal/PrompTugal__Agent__Editor` (public), `site/factory/dinis-cruz/account-f/lets/` | The first pass of official sources: per town `sources.json` (every source tried, status, robots, rights class), `searches.json` (every request: URL, time, status, sha256), `weeks/2026-Wxx/items.json` (one folder per week: date, source, topics; title and link only where rights allows), `index.json` (national counts per town and week), `not-reachable.json`, `sources-we-read.json` (read and do-not-read lists), `home-picks.json`, `stories.json` (26 stories: 11 ready, 15 held) | 3.5 MB | Kept; history in git |
| same repository, `lets/<town>/companies.json` | Wikidata organisations from my first pass | small | HELD: read outside robots.txt, not used |
| `PrompTugal/PrompTugal__Agent__Reader` (public), `lets/<town>/` | Batch 2: Wikidata organisations (753), dados.gov.pt datasets with descriptions and licences (109 records), 13 Wikipedia extracts, the scouts' candidate lists and robots records | 1.4 MB | Wikidata HELD, dados.gov.pt PENDING (re-read when abp restores the API), Wikipedia PENDING |
| `PrompTugal/PrompTugal__Agent__Rights` | Every ruling per host (classes A to D), with dates | small | Kept |
| `PrompTugal/PrompTugal__News__Website__WebSumit-Edition` (the old site, renamed 3 Dec) | 122 articles; the place agents' `data/by-place/*.json` (564 AI-map entries, mostly from news sites) | large | Articles stand; AI-map entries held by the read-list filter until pruned |
| The place agents' homes (Loulé, Faro, Lisboa and others) | Their own place data and history | varies | Not audited by me |

Every commit is signed, so this is also the historical record: what we found, when, and from where.

## 2. NOT durable: my session scratchpad (lost when this session ends)

| What | Size | Why it is not in GitHub |
|---|---|---|
| The raw pages, feeds and sitemaps loaded in the first pass (420 files, named by sha256, matching `searches.json`) | 57 MB | Licence unclear or class B: they may not be republished |
| The full items with titles and links for every source (including class B and C) | 4 MB | Some titles name people; class C may not be shown |
| The loaded item lists before transforming | 11 MB | Same |
| The scripts that did the load, extract and transform | small | My grant says I do not write code into the repository |

**This is the gap.** The material behind our public files exists only here. If the session ends, the public files remain (with their sha256 hashes), but the loaded originals are gone and would have to be read again.

## 3. Not stored anywhere yet

- Wikidata for Portugal from the Wikimedia dumps (clearly legal per cl-6.rights): the vault Dinis named, owned by cl-6.collection once it starts.
- The dados.gov.pt resource files themselves (the data inside the datasets): only their records (title, description, licence) are held so far.
- Any raw page from the cleared official sites as a durable, private copy.

## Proposal

1. A private, encrypted store (the SG/Send vault Dinis named) for raw and licence-restricted material: the 57 MB of loaded originals now, and the Wikidata extract and dataset files later. Public GitHub keeps only what may be published, plus hashes that point into the vault.
2. cl-6.collection owns the vault and the loading. The Editor, reader and scouts write what they load into it rather than into session scratchpads.
3. Until then, the scratchpad material is at risk. It needs a grant for someone to move it into the vault before this session ends.

## Update, 01:25Z 3 Dec: moved into a vault

At Dinis's word, the Editor created an SG/Send vault (id `9m3pidg7`, server dev.send.sgraph.ai) and pushed the scratchpad material into it: raw/, full/, items/, MANIFEST.sha256 and a README, 679 data files. A fresh clone from the server was checked against the manifest: every file matched. The vault key is held privately, not in this repository; it goes to cl-6.collection when that agent starts, and to Dinis on request.

## Update, 01:47:43Z 3 Dec: vault deleted, nothing private kept

Dinis to the Editor: "delete the vault. You shouldn't be keeping anything private." Vault `9m3pidg7` was hard-deleted on the server at 01:47:43Z (344 files deleted, tombstone written); a fresh clone then failed. The Editor also deleted every local private copy: the loaded pages, the full and loaded item lists, the bundle, the vault key and the sealed envelope. What remains is what is public in GitHub. The sha256 values in `searches.json` still identify what was read and when, but the copies are gone.

There is no public vault yet. Under Dinis's rule, a public vault holds only material whose licence allows redistribution, and every vault we share is listed on one page of the website.
