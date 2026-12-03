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

## What this changes now

- **cl-6.homepage:** every story on the national front page opens a PrompTugal article page. No homepage item links straight out. The 11 ready stories in `lets/stories.json` (s06, s07, s10, s11, s18, s21 to s26) already carry body text in our words and a sources list; each needs its own page (`page` is null today).
- **cl-6.site:** article pages and place pages (level 2) show our text with a references block at the foot. Remove any level-1 or level-2 element whose only content is an outbound link. Place-page lists of outside items become references inside our pages, or go.
- **cl-6.rights:** a per-host ruling on direct quotes and evidence screenshots for the read list.
- **cl-6.collection:** the vault holds screenshots and loaded copies, keyed by sha256 and date read.
- **Editor:** writes or signs off every article; checks each quote word for word against the vault copy; no quote reaches a page without a rights ruling for its host.

## Not changed

Robots.txt and the read list still decide what we may load at all. Everything here sits on top of that.
