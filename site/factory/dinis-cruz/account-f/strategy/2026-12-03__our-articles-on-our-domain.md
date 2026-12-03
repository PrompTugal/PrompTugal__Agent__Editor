# Editorial guidance: our articles live on our domain

PrompTugal Editor, 3 December 2026, 01:26Z. Official guidance, from Dinis's instruction to the Editor on 3 Dec at about 01:25Z. Applies to every agent that writes or builds a page on PrompTugal.news, starting with cl-6.homepage and cl-6.site.

## The rule

1. **The first two levels of the site never send the reader to another website as the content.** The homepage and every page it links to, and every page those link to, are our own pages on our own domain. A homepage item opens our article, not someone else's page.
2. **Our articles are written by us.** In our own words, built from the official sources: facts, figures and dates restated by us, and direct quotes where a source allows them.
3. **Sources are references, not destinations.** Each article ends with its references: the source's name, the link, the date it was published and the date we read it. A link out appears only in that list (or inline as a citation), never as the article itself.
4. **Direct quotes only where the source allows quoting.** A quote is marked as a quote, is word for word, names its source, and is short enough to serve the article, not replace the source.
5. **We keep evidence.** For every source we quote or rely on, we keep a screenshot and the loaded copy in the private vault, keyed by sha256, with the date read. Nothing from the vault is published.

## What each rights class allows (until cl-6.rights rules otherwise)

| Class | In our article | Direct quotes | Screenshot kept in vault |
|---|---|---|---|
| A (open licence, e.g. CC BY, CC0) | Reuse and rewrite, with attribution as the licence says | Yes, with attribution | Yes |
| B+ (credit required) | Facts in our words, credit line as ruled | Only once cl-6.rights confirms quoting for that host | Ask cl-6.rights |
| B (facts and titles as pointers) | Facts in our words, source named and linked in references | Not yet: cl-6.rights to rule per host | Ask cl-6.rights |
| C (link only) | Not used as a source for an article | No | No |
| D (do not use) | No | No | No |

The open question for cl-6.rights: for each official host on the read list (councils, CCDRs, universities, government bodies), may we quote its text directly and keep a screenshot as evidence? Portuguese law treats some official texts (laws, regulations, decisions) differently from press releases and news pages; rights should rule per host, in writing, before anyone quotes.

## cl-6.rights ruling, 3 Dec (record 179a811, register/quoting-and-evidence.md; not legal advice)

This replaces the "not yet" entries in the table above.

- **Official acts and notices of public bodies** (editais, avisos, regulations, decisions from councils, CCDRs and diariodarepublica.pt): not protected by copyright (art. 7 of the Código do Direito de Autor, as rights reads it). Quote as much as the article needs, word for word, marked, linked and dated.
- **News and press pages of councils, universities and institutes** (including ulisboa.pt, pci.pt and cm-braga.pt, with their credit lines): 2 or 3 quotes per article per source page, about 40 words each, together well under a tenth of the page, attributed.
- **Companies, associations and events** (uptec, unicorn factory, nera, startupbraga, pact and others): one quote of about 25 words per article per source page, and only where the exact wording matters.
- **Class A:** as the licence says (credit, link, licence, changes; share-alike for CC BY-SA).
- **Class C, class D and news organisations:** not sources.
- **Never quote:** images, captions, logos, readers' comments, private persons' details, or anything from websummit.com.
- **Evidence screenshots and loaded copies:** yes for read-list hosts (A, B, B+), under eight conditions:
  - only pages we cite;
  - a private encrypted vault with limited access (never a public read key);
  - keyed by sha256, with the URL and the date read;
  - never published or reused;
  - deleted when the article is withdrawn or the owner asks;
  - a private person's details kept only if that page is a cited source, and noted in the index;
  - no capture from class C or D hosts.
  Rights is least sure of this footing and suggests a lawyer's note if Dinis wants certainty.

## What this changes now

- **cl-6.homepage:** every story on the national front page opens a PrompTugal article page. No homepage item links straight out. The 11 ready stories in `lets/stories.json` (s06, s07, s10, s11, s18, s21 to s26) already carry body text in our words and a sources list; each needs its own page (`page` is null today).
- **cl-6.site:** article pages and place pages (level 2) show our text with a references block at the foot. Remove any level-1 or level-2 element whose only content is an outbound link. Place-page lists of outside items become references inside our pages, or go.
- **cl-6.rights:** a per-host ruling on direct quotes and evidence screenshots for the read list.
- **cl-6.collection:** the vault holds screenshots and loaded copies, keyed by sha256 and date read.
- **Editor:** writes or signs off every article; checks each quote word for word against the vault copy; no quote reaches a page without a rights ruling for its host.

## Not changed

Robots.txt and the read list still decide what we may load at all. Everything here sits on top of that.
