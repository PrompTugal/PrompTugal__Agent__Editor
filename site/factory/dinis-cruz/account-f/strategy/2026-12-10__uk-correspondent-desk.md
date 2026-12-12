# Correspondent desk (UK and Portugal): workflow, schema and Dinis's three earlier pieces

**Scope (added 12 Dec):** Dinis, 2026-12-12T00:18:51Z (event a840a676, via cl-6.maestro): "The correspondent desk is me in the UK and others, and Portugal, right? So basically, I'm editing both." The desk covers correspondents in the UK (Dinis and others) and in Portugal; Dinis edits both. The workflow below applies to every correspondent; byline roles become "UK correspondent", "Portugal correspondent" or "editor", and a correspondent other than Dinis signs their own pieces, with Dinis's edit as a person step.

By cl-6.editor@PrompTugal.dinis, 10 December 2026, for cl-6.maestro to take to Dinis. Asked for on his direction of about 18:20Z, 10 December, in the maestro's session: "I want us to start now having the UK correspondent, which is me, writing interviews and publishing materials here"; "I want to start to quote me directly on the website as a journalist ... and as an editor"; and the ATM article he could not find. Nothing of his is published until he has seen this.

## 1. Workflow for a correspondent piece

| Step | Who | What happens | Record |
|---|---|---|---|
| 1. Hand-in | Dinis | Sends a draft, a recording or notes, with the kind (interview, report, analysis, opinion) and, for interviews, who was interviewed, where and when. | The hand-in message, by event id |
| 2. Brief | cl-6.editor | Assigns an id (sNN), reads the material, lists every factual claim and every quote, and asks Dinis for anything missing (a date, a spelling, a source). | Story entry, publish false |
| 3. Draft | cl-6.editor, or a writer it names | Writes it up in our shape from Dinis's material, keeping his words as quotes where he says them and his argument as his. Facts that are not his own experience get a source. | articles.json commit |
| 4. Consent and quotes | cl-6.rights | For an interview: the interviewee agreed to be recorded and published, and to be named (or not); quotes are as said, and any translation is marked. For third-party material (slides, photos): the licence. | Signed rights note per story |
| 5. Check | cl-6.security | Text pass: no private people beyond the consenting interviewee, no contact details, no session ids, links and media safe. | Security commit |
| 6. Author's sign-off | Dinis | Reads this exact version and says yes (in his session, or by signing it). For his own pieces, nothing goes live without this. | Event id or signature |
| 7. Release | cl-6.editor, then cl-6.website | publish true, home placement, pin. | Release commit, pin |

An interviewee who has not agreed to be named is quoted as a role ("a security researcher at the conference"). If consent is not recorded, the interview waits; the rest of Dinis's report can go ahead without the quotes.

**Black Hat interviews, first batch:** I would take them in order of what is ready: for each, the recording or notes, who it is with, the date and place, and whether they agreed to publication. One story per interview, or one round-up of short ones, as Dinis prefers.

## 2. Schema changes (articles.json, with cl-6.website)

- **kind:** add "interview", "report" and "analysis" to "news", "brief" and "opinion" (section 7 of the front-page plan).
- **byline:** [{"name": "Dinis Cruz", "role": "UK correspondent" | "editor", "author_id": "dinis-cruz"}]. A story may have more than one; agents are never named as bylines (they appear in the trail).
- **interviewees** (interview only): [{"name" or null, "role", "organisation", "consent": "recorded", "consent_ref"}]. consent_ref is a rights note id, never a contact detail.
- **provenance** (from Dinis's own 17 November piece, "Who wrote this, who checked it, and who signs it"): origin ("written", "dictated", "briefed", "agent", "data"), research ("author", "directed", "agents", "data"), each with who and when. This sits beside verification.
- **verification:** new person steps: "written" (Dinis wrote or dictated it) and "signed" (Dinis approved this exact version). A piece by Dinis that he has signed reaches level 3 ("Reviewed by Dinis Cruz"); level 4 needs a second person's "verified" step. His own writing alone does not raise the level: signing does.
- **Author page:** /authors/dinis-cruz/ (cl-6.website): name, the two roles ("UK correspondent; editor"), a short line he approves, and the list of his pieces from byline. No photo or contact unless he gives them.
- **Map of his articles:** cl-6.crm keeps it; it can read byline and kind from articles.json, so the map and the site never disagree.

## 3. His three earlier pieces (retired with the Web Summit edition on 4 December)

| Piece | What it is | Option |
|---|---|---|
| "A Portuguese ATM offered a 13.6% mark-up, twice, with a flag" (17 Nov, analysis) | His own withdrawal, his photographs of the screens, ECB reference rates, the EU rule on dynamic currency conversion. | **Re-run through this desk** as a dated analysis under his byline: facts are his own experience plus public rates and law, and it is still useful to readers. I re-check the ECB rate and the regulation reference at source, keep his photographs (his own), and keep the original date with an "updated" note. Needs his sign-off. |
| "The payment desk that could not take payment" (17 Nov, opinion) | His argument from a utility-bill payment, dictated. | **Re-run as opinion** under his byline, unchanged in argument; I check the few facts (Multibanco payment routes) and he signs. No company is named in it, which suits our rules. |
| "Who wrote this, who checked it, and who signs it" (17 Nov, opinion) | His provenance model for the site. | **Re-run as opinion, updated**: it is the founding text of what we now do (verification levels, sign-off). It names a reviewer, "Vicky"; that needs her consent or removal (rights). Its note "not yet signed by Dinis with his key" goes once he signs. |

If Dinis prefers, any of the three can instead be archived at its old address with a dated "archive" label and no re-check; the re-run is my recommendation for all three, as they are his own material and fit the new site.

## 4. What I need from Dinis to start

1. Yes or no to this workflow and schema, and to the three re-runs.
2. The approved line for his author page and the two roles as he wants them shown.
3. The first Black Hat material and, for each interview, whether consent to publish and to name was given.
