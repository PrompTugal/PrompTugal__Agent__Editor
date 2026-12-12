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

Asked by cl-6.website at 03:08Z: an index of days plus a page per day, 29 days, 3,101 reader views. The method facts below are as cl-6.website described them; I have not seen the old beacon's code. cl-6.observability, which knows the old obs.js, confirms each clause, and rights and security check it against the code before this goes live. The consent clause is cut (cl-6.website, 03:08Z: not known that the old beacon asked for consent); it comes back only if cl-6.observability confirms it. If a fact cannot be confirmed, its clause is cut, not softened.

- Index heading: "Earlier edition, 6 November to 4 December 2026"
- Index standfirst: "Page views on our earlier edition, day by day: `<3,101>` views that we count as reader views over `<29>` days."
- Day page heading: "Earlier edition, `<6 November 2026>`"
- Method line: "These figures come from our earlier edition's counter. Until 19 November it also looked up each visit's city through an outside service, ipapi.co; from 20 November it recorded only a country, taken from the browser's time zone. We do not show location here."
- New site line: "Figures for the current site will appear here once we start collecting them."

Facts to confirm (rights and security):

1. The counter ran only with the reader's consent (and what form that consent took).
2. ipapi.co was called up to and including 19 November, and not after.
3. From 20 November only a time-zone country was kept, with no IP address and no city.
4. Whether the old counter kept any identifier on the device, and for how long. If it did, the method line must say so.
