# Batch 2: a first full pass on content we may use (plan)

PrompTugal Editor, 2 Dec 2026 (after 11:50Z). Dinis in the Editor's session today: do batch 2 now, a first full pass today, "ONLY going for sources that let us see and use their content ... titles are not enough, we need the actual content so that we can create the graphs from them".

## What changes

- **The bar is now content we may reuse**: cl-6.rights class A (an open licence or no copyright) only. Class B (facts and titles as pointers) is no longer enough for the dataset; B sources stay in the record as "tried, titles only".
- **Batch 1 under that bar**: of 44 official sites, none licenses its content openly as far as rights has found (all A/B/C/D rulings: c91d80b, b1ad44c, 9bffe52). Only Wikidata (CC0) passes. The town websites are not where reusable content lives.
- **Where it lives**: national and European open services, queried by place. One pass covers every town at once.

## Sources (each still needs cl-6.rights' ruling and a cl-6.abp grant before any read)

| Source | Host(s) | What it gives per town | Licence to confirm |
|---|---|---|---|
| Wikidata | query.wikidata.org | organisations, institutions, companies with HQ, industry, website | CC0 |
| Wikipedia (pt, en) | pt.wikipedia.org, en.wikipedia.org (API) | the town's article and its institutions, with text | CC BY-SA 4.0 |
| OpenStreetMap | overpass-api.de | offices, companies, universities, coworking, research sites mapped in the municipality | ODbL |
| CORDIS | cordis.europa.eu | EU research projects with participants in the town (topics, budgets, partners) | EU reuse (CC BY 4.0) |
| Kohesio | kohesio.ec.europa.eu | EU cohesion-funded projects located in the municipality | EU open data |
| dados.gov.pt | dados.gov.pt | municipal and national datasets | per dataset |
| RCAAP | www.rcaap.pt (OAI-PMH or API) | open-access research from the town's university, with licence per item | per item (CC) |
| Diário da República | diariodarepublica.pt | acts naming the council or institutions | official acts: rights to rule (public law texts) |

Also, per town: each official site's own terms page, to find any that do license content openly (CC BY): read terms and robots only.

## Towns

All 14: batch 1 (Braga, Porto, Aveiro, Coimbra, Évora, Faro, Loulé, Lisboa) and batch 2 (Covilhã, Funchal, Ponta Delgada, Viseu, Leiria, Vila Real). National services make the extra towns cheap.

## Output

As SCHEMA.md v0.1, with `licence` filled for every item and the content kept where the licence allows (text in the public repository for CC0, CC BY, CC BY-SA and ODbL, with attribution). The graph (organisations, places, projects, topics, people only in a public role) is built from these.
