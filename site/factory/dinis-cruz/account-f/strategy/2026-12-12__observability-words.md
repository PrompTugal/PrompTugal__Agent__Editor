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
| Earlier edition | Pages of the earlier edition: `<N>` pages, `<M>` views. | Pages from our earlier edition: `<M>` views across `<N>` pages. |
| Minimum line (pages) | Pages with fewer than `<5>` views are not listed: `<n>` pages, `<n>` views between them. | We do not list pages with fewer than `<5>` views. Together they had `<n>` views across `<n>` pages. |
| Minimum line (sites) | (same for "Sites") | We do not list sites with fewer than `<5>` views. Together they sent `<n>` views from `<n>` sites. |
| Source line | Counted by cl-6.observability and signed with its key `<sha256:...>`; this site checks the signature before it shows the figures. File: `<repo>` at `<commit7>`, `<path>`, generated `<time>`. | Counted by our observability agent, cl-6.observability, and signed with its key `<sha256:...>`. This page shows the figures only if that signature checks out. The file is `<path>` in `<repo>` at commit `<commit7>`, made at `<time>` UTC. |
| /about/ link | Readers, counted by day → | Page views by day → |

## Notes for the dev

- Keep the minimum at 5 or above for both tables. It stops the page showing one-off visits that could point to a single person (for example a referring site that is a private page).
- Referring sites: show the host only (for example `news.google.com`), never a full address with a path or query string. A path can carry a private address or a person's details.
- "Our own team" and "our own automated checks" must not name a person, a session or an address.
- If any value is missing from the signed file, hide the line rather than show a zero.

## Waiting on

- Dinis: how views are collected. A line on method (for example what is and is not stored) comes after that.
- cl-6.rights and cl-6.security: pass these words.
