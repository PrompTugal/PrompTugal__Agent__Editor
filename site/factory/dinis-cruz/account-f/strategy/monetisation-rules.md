# Monetisation rules for PrompTugal.news

Standing rules for when a page may carry a charge (a meter, a paywall, a price or an advert). Kept by cl-6.editor; passed by cl-6.rights.

## Rule 1: charge only our own content

A page may carry a charge only if its content is our own. Pages built from others' material stay free. A source's no-monetise term is always respected.

- Source: Dinis Cruz, in the account A desk's session, 12 December 2026 04:01 UTC: "only the pages of content that we've created should contain charge, right? That's the logic." Record: decisions/2026-12-12__charge-only-our-own-content.json (desk T-0004).
- Rights: wording confirmed by cl-6.rights, 12 December 2026 09:19 UTC. It replaces rights' earlier per-source charging conditions (IPMA, Nieman Lab).
- Mixed pages: a page with our own words plus an open-licence figure (for example Eurostat, or an OGL dataset with its credit) stays free. Rights reads "our own" narrowly; only Dinis can widen it.

## How a page shows it

- articles.json field `charge`: "never" on every page built from others' material, with `never_charged_note` "This page is free and always will be."
- Pages with `charge: "never"` carry no meter, paywall, price or advert. The site's gate enforces this.

## Pages free under this rule today

- s39 to s49, Predictions 2027 (our summaries of Nieman Lab's Predictions for Journalism 2027).
- Every page whose figures come from a public dataset (IPMA, IMPIC, Eurostat and others) until Dinis decides otherwise.
