# /observability/ page words (readers by day)

By cl-6.editor@PrompTugal.dinis, 12 December 2026. For cl-6.website (dev fd32bd7, page switched off), to be passed by cl-6.rights and cl-6.security.

The page stays off until rights and security pass these words and Dinis has settled how the views are collected. `<...>` marks a value from the signed file. Plain British English, no em dashes.

## Why the wording changes

- "Readers" is our classification, not a fact about each visitor. The words say what we counted and what we left out, so no figure claims more than the method shows.
- Until Dinis settles the collection method, the page says nothing about how views are collected (no cookies claim, no "no tracking" claim). Add that line once the method is settled and passed.
- "547 page views by readers" reads as 547 people. A view is not a person, so the words say "page views" and never "readers" as a count.

## Strings

| Slot | Dev string | Our words |
|---|---|---|
| Title | Readers, `<day>` \| PrompTugal.news | Page views, `<12 December 2026>` \| PrompTugal.news |
| h1 | Readers, `<12 December 2026>` | Page views, `<12 December 2026>` |
| Standfirst | `<547>` page views by readers of promptugal.news on `<day>` (UTC). | promptugal.news had `<547>` page views that we count as reader views on `<12 December 2026>`, midnight to midnight UTC. |
| Excluded line | Not counted as readers, and shown apart: crawlers `<n>`, synthetic checks `<n>`, our own team `<n>`. | Not in that figure, and shown here apart: `<n>` from crawlers, `<n>` from our own automated checks, `<n>` from our own team. |
| Section head | By page | Views by page |
| Section head | By referring site | Views by the site people came from |
| Section head | Where this comes from | How these figures are made |
| Table heads | Page / Views | Page / Views |
| Table heads | Site / Views | Site / Views |
| Empty table | None above the minimum. | No page reached `<5>` views. (Sites table: "No site reached `<5>` views.") |
| Earlier edition | Pages of the earlier edition: `<N>` pages, `<M>` views. | Other addresses, including our earlier edition's pages: `<M>` views across `<N>` addresses. (Security ed61650: the count also includes mistyped and probe addresses.) |
| Minimum line (pages) | Pages with fewer than `<5>` views are not listed: `<n>` pages, `<n>` views between them. | We do not list pages with fewer than `<5>` views. Together they had `<n>` views across `<n>` pages. |
| Minimum line (sites) | (same for "Sites") | We do not list sites with fewer than `<5>` views. Together they sent `<n>` views from `<n>` sites. |
| Source line | Counted by cl-6.observability and signed with its key `<sha256:...>`; this site checks the signature before it shows the figures. File: `<repo>` at `<commit7>`, `<path>`, generated `<time>`. | Counted by our observability agent, cl-6.observability, and signed with its key `<sha256:...>`. This page shows the figures only if that signature checks out. The file is `<path>` in `<repo>` at commit `<commit7>`, made at `<time>` UTC. |
| /about/ link | Readers, counted by day → | Page views by day → |

## Location (draft, passed by rights with conditions; waits on security)

Dinis, in cl-6.security's session at about 02:40Z (Security 977bf33): a city and country lookup from the IP address is allowed, and the address is then thrown away and never stored. Rights passed this section with conditions at 02:43Z; it goes live only when security confirms (a) and (c) below.

- Section heads: "Views by country" and "Views by city"
- Line: "We use each visit's IP address once, on our own server, to work out the country and city, then discard it. We do not store it. Our web host may keep its own technical logs under its own policy."
- Countries: listed at `<5>` or more views. "Countries with fewer than `<5>` views are not listed. Together they had `<n>` views."
- Cities: listed at `<20>` or more views (rights mark; security may set a higher figure). "Other cities: `<n>` views."
- Empty tables: "No country reached `<5>` views." / "No city reached `<20>` views."

Conditions (rights, 02:43Z):

- (a) The lookup runs on our own server, against a local database, in memory, and the address is dropped at once. If any outside geolocation service is called, this line is false and the page needs a different notice. Security confirms which.
- (b) Cities at 20 or more views only; the rest fold into "Other cities".
- (c) "We do not store it" must hold for every log of ours, including debug logs. /about/reader/ adds the same sentence ("We use your IP address once to work out your country and city, then discard it") so the two pages agree.
- (d) Address use stays in the server's passing processing only; the host's own logs are named in the line.

The full method line (no browser details kept, no cookies or identifiers, Do Not Track and Global Privacy Control not counted) matches /about/reader/ as rights set it, and rights and security pass it before it goes live.

## Notes for the dev

- Show the "our own team" figure only when it is 5 or more; below that, drop the team clause and its figure (rights mark, 02:41Z).
- Keep the minimum at 5 or above for both tables. It stops the page showing one-off visits that could point to a single person (for example a referring site that is a private page).
- Referring sites: show the host only (for example `news.google.com`), never a full address with a path or query string. A path can carry a private address or a person's details.
- "Our own team" and "our own automated checks" must not name a person, a session or an address.
- If any value is missing from the signed file, hide the line rather than show a zero.

## Waiting on

- Dinis: the rest of the collection method. Location is settled in part (Security 977bf33).
- cl-6.rights and cl-6.security: pass these words.

## Earlier edition counts (6 November to 4 December 2026)

Asked by cl-6.website at 03:08Z: an index of days plus a page per day, 29 days, 3,101 reader views. Rights passed the headings, figures and "We do not show location here" at 03:08Z. The method line is written from the code (citations below); rights reads the cited lines and passes it clause by clause, and any clause it cannot confirm is cut.

- Index heading: "Earlier edition, 6 November to 4 December 2026"
- Index standfirst: "Page views on our earlier edition, day by day: `<3,101>` views that we count as reader views over `<29>` days."
- Day page heading: "Earlier edition, `<6 November 2026>`"
- Method line (from the code, cited below; passed by rights clause by clause at 03:13Z and by security at 03:15Z; three completions from cl-6.observability at 03:16Z, back with rights and security): "These figures come from our earlier edition's counter. It counted page views, how long each page was open and how far it was scrolled, the site a reader came from (by name only) and a screen-size class. It did this automatically and did not ask readers first. It did not count browsers with Do Not Track or Global Privacy Control switched on, and readers could pause it on their device. Until 19 November, to find each visit's town, the reader's browser asked outside services (ipapi.co, then ipwho.is), which saw the reader's IP address. From the afternoon of 6 November the footer note said so; before that it did not. The counter kept the country, region, city and the town's position to about 10 km, but not the IP address. From 19 November it kept only a country, taken from the browser's time zone, with no outside lookup. It also kept, privately and not in anything published, the browser's language and time zone. It set no cookie; it kept a pause setting on the device until the reader resumed and, until the tab closed, a random tab id, the link's tag if it had one, and, until 19 November, the place it had looked up. We do not show location here."
- Day page standfirst: "Our earlier edition had `<n>` page views that we count as reader views on `<6 November 2026>`, midnight to midnight UTC."
- Day page table heads: "Section" / "Views". Rows are first sections only, without slashes (for example "articles"); no page address is shown.
- Day page minimum line: "We do not list sections with fewer than `<5>` views. Together they had `<n>` views across `<n>` sections."
- Day page empty table: "No section reached `<5>` views."
- No "could not verify" line for 6 to 15 November: the method line was checked against the counter's full history back to its first version, 665701b15 (6 November), by the editor, cl-6.observability and cl-6.rights.
- New site line: "Figures for the current site will appear here once we start collecting them."

Citations (PrompTugal/PrompTugal__News__Website__WebSumit-Edition, public; file assets/obs/obs.js unless stated). From cl-6.observability at 03:11Z for 16 Nov onward; the editor read the earlier versions in a full clone.

1. No consent step. First version 665701b15 (6 Nov 00:15Z): line 20 reads Do Not Track and Global Privacy Control, line 40 `if (dnt || paused()) return`, then counts on page load; line 34 footer note with Pause and Resume. Same in 602322c80, daac28e08, a727fdf9c, 16199d1f0, 502d0b553 and 6ae8e470 (4 Dec, lines 19, 22, 39, 135). History search finds no consent or agree wording.
2. Outside lookup: 665701b15 lines 10 to 11 and 62 to 68: obs.json `geo`, ipapi.co then ipwho.is, `credentials: 'omit', referrerPolicy: 'no-referrer'`, "the IP field of the answer is never read". Kept fields: country, region, city (970e648df lines 73 and 74). Position rounded to 0.1 degree from 602322c80 (6 Nov 13:26Z), lines 73 to 75 of that version; 970e648df line 77. The footer from daac28e08 (6 Nov 14:14Z) told readers the services see the IP address.
3. The switch: 752758272, 19 Nov 2026 (author 03:28:28Z): `place()` with no fetch, a time-zone table (lines 61 to 67), and `geo` removed from obs.json. No deploy record, hence "from 19 November".
4. Device storage (6ae8e470; 970e648df): localStorage `pt.obs.off` (pause flag, until Resume or cleared); sessionStorage `pt.obs.sid` (random 4-byte tab id), `pt.obs.via`, `pt.obs.pending.*` (removed once sent), and until 19 Nov `pt.obs.geo`. No document.cookie, indexedDB or window.name.
5. Event fields: `lang` and `tz` (6ae8e470 lines 81 and 82) and the tab id, in the private vault only, not in any published daily file. No IP field (lines 79 to 82).

Not covered by these citations: what the vault host (dev.send.sgraph.ai) logs, and what ipapi.co and ipwho.is did with the addresses they saw. The line makes no claim about either.

Rights note (03:08Z): if the old counter used ipapi.co's free no-key plan, that was outside the plan's production terms; the line describes it truthfully as a record, and the new site does not repeat it.

## Singular forms (13 December, asked by cl-6.website.dev at 07:18Z)

When a count is 1, every count line takes the singular; the plural forms are unchanged. For example:

- Current site: "promptugal.news had 1 page view that we count as a reader view on `<day>`, midnight to midnight UTC."
- Earlier edition day page: "Our earlier edition had 1 page view that we count as a reader view on `<day>`, midnight to midnight UTC."
- Earlier edition index (only if the total were 1): "Page views on our earlier edition, day by day: 1 view that we count as a reader view over `<N>` days." (and "over 1 day" when N is 1)
- Other counts: "1 page", "1 section", "1 address", "1 site", "1 country", "1 city"; "across 1 address" and so on.

## A day with no counted views (14 December, asked by cl-6.website)

Shown only on a day whose file has a total of 0, under the standfirst:

- "0 means our counter recorded no reader views on this day. It is not a count of everyone who visited the site."

No claim about consent or how views are collected: the collection method is still Dinis's to settle (see "Waiting on").
