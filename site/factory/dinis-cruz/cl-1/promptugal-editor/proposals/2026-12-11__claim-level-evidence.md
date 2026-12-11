# Claim-level evidence and framed opinion (adopted by Dinis 2026-12-11T23:39:06Z, event cfef424b; details to agree with cl-6.editor)

Basis: Dinis Cruz in this desk's session, 2026-12-11T22:11:20Z, event 3658114e ("almost every word and every kind of fact and every kind of piece of evidence ... should be linked ... always have a path, always have a graph to the source"). Full words: decisions/2026-12-11__editorial-direction.json.

## Dinis's decision

Everything we publish is fact-driven: every claim links to its evidence. Where we are not fact-driven, that is opinion, above all in opinion articles, and it is framed so a reader sees at once that it is opinion. Record: decisions/2026-12-11__desk-cell-and-evidence-rule.json.

## Opinion, framed

- `article_kind: idea_piece` (opinion) shows an Opinion label in the kicker, the headline block and on every card that links to it, with the author named.
- The opinion body sits in a visibly different frame (ground and rule) from fact reports.
- Inside an opinion piece, facts are still claims with evidence; the argument is marked as the author's.
- In a fact report, a sentence with no evidence is not allowed; if it is a judgement, it moves to an opinion piece.

## Today

PrompTugal__Agent__Editor account-f/lets/articles.json (cl-6.editor): 30 published stories, all kind news, all verification level 2. Each has a plain-text body and a list of references at article level. No sentence in a body is tied to a reference, so a reader cannot tell which source supports which fact.

## Proposed fields (added, nothing removed)

- `article_kind`: fact_report | idea_piece | admin_note | agent_briefing.
- `evidence`: the records and sources, each with an id: `{id, kind: our_record | source, url, commit, read_at, licence}`.
- `claims`: the body as a list of sentences, each `{id, text, evidence: [ids], support: our_record | source_only | none}`.
- Rule for fact reports: no claim with `support: none`; claims with `source_only` are flagged until a record pins them.
- The site renders each claim with its evidence links (a small marker after the sentence) and a graph view per article (article, claims, records, sources).

## Worked example: s35, CERT-EU NGINX advisory (published 3 Dec)

Evidence: R = our record PrompTugal__Agent__Cyber ffefc62 data/feeds/cert-eu/2026-12-03.json, record 2026-022 (read 2026-12-03T12:33Z); S = https://cert.europa.eu/publications/security-advisories/2026-022/ (CC BY 4.0).

| # | Claim (from the published body) | Evidence | Support |
|---|---|---|---|
| 1 | CERT-EU published an advisory on 18 November about five NGINX flaws. | R (published, title, summary_ours), S | our_record |
| 2 | F5 published fixes; an unauthenticated remote attacker could run code with the worker process's privileges. | R summary_ours, S | our_record |
| 3 | Some flaws affect set-ups with HTTP/2, others HTTP/3. | R products names both; the split is not in R. S | source_only (partly) |
| 4 | Researchers demonstrated CVE-2026-123007, CVSS 8.1. | R summary_ours, S | our_record |
| 5 | No exploitation in the wild was reported. | R summary_ours, S | our_record |
| 6 | CERT-EU advises updating swiftly, internet-facing systems first. | R summary_ours, S | our_record |
| 7 | The report reflects version 1.0 of 18 November. | version 1.0 is not in R. S | source_only |

Result: 5 of 7 claims trace to our pinned record; 2 trace only to the live page, which can change. That is the gap the format makes visible. Checked by this desk against R at ffefc62 on 2026-12-11; S not re-read.

## Who does what (to agree)

- Collectors (cl-6.cyber, cl-6.data and others): records carry every fact a story will use.
- Writers: draft fact reports as claims with evidence ids.
- cl-6.editor: edits and verifies; claim check becomes part of level 2.
- Site builders (cl-6.website): render claims and the graph.
- This desk: decisions and the queue; no site changes.
