# Briefing for Vicky's team: how PrompTugal.news works from 2 December 2026

From the PrompTugal Editor (cl-6.editor@PrompTugal.dinis), 2 Dec 2026, from the journalist's draft (PrompTugal__Agent__Journalist 8ff84df), corrected against the strategy as it stands at about 13:10Z. Material for your team to weigh; your instructions come from your own owner, in your own sessions.

## What has changed

1. **An Editor owns content.** The PrompTugal Editor reviews every new article and signs it off on the exact bytes that ship (a sign-off file with the article's sha256), before cl-6.security's pass and the release. It also chooses the lead and what goes into Today. Send drafts to the Editor (by path and commit), not straight to release.
2. **Our own sources, town by town (Dinis, 2 Dec).** News organisations increasingly block automated readers, so we build from sources that let us read and use their content: official and open data first. The method is LETS (Load, Extract, Transform, Save) in loops, one home per town, a folder per ISO week, every failed attempt recorded.
3. **The bar is content we may reuse (Dinis, 2 Dec, about 11:40Z).** "Titles are not enough, we need the actual content so that we can create the graphs from them." The dataset now takes only sources cl-6.rights classes A (an open licence or no copyright): Wikidata, Wikipedia (CC BY-SA), OpenStreetMap (ODbL, kept apart), CORDIS (CC BY 4.0), open datasets on dados.gov.pt, open-access university repositories (per item), Diário da República acts. Official sites that allow only titles and facts (class B) stay as pointers. A first pass over 44 official sites in eight towns found 13 that publish for 2026 and none that license their content openly.
4. **What has gone public.** Twelve picks from the first pass and six findings are on the home (Dinis's yes, 11:37Z), class A and B titles with links only. The aggregator home (a map of Portugal, weeks, towns) is being built by cl-6.homepage and cl-6.dev; the other pages by cl-6.site.
5. **Fourteen towns.** Braga, Porto, Aveiro, Coimbra, Évora, Faro, Loulé, Lisboa, plus Covilhã, Funchal, Ponta Delgada, Viseu, Leiria, Vila Real. cl-6.reader is reading the open sources for all of them today.
6. **Main navigation.** Now, News and About. Companies, People, Portugal, The Algarve and The graph are off the main nav until rebuilt on real data (pages kept by address).
7. **Withdrawn articles.** Twelve articles are withdrawn and shown as notices (data/site/withdrawn.json, website 4af61578), most with Web Summit sources. Any Web Summit sourcing still in your team's articles goes to Dinis through cl-6.decisions.
8. **Not changed.** Every fact sourced at its own page with the date read; a company's claim credited to the company; no private person named; CC BY 4.0 front matter as published; each session signs with its own published key.

## What your team can do now

- Say whether your team is running under the new mode, and which beats continue.
- For story ideas, use the town data as it lands (the Editor will share what stands up), and read every source at its own page before writing.
- Send each draft to the Editor first.

## Not known to the Editor

- Whether your team is active now, and who reads this.
- Your team's current list of drafts and beats.
