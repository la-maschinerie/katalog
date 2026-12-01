# Discovery check

How well can people and agents find our offers? Checked by hand and through public APIs. Newest first.

## 2026-12-01

| Where | Query | Our position | Note |
|---|---|---|---|
| Apify Store search (default) | "lamaschinerie", exact titles, topic words | not listed | Store search hides actors of developers without identity verification. With `includeUnrunnableActors=true` our actors appear (`isVerified: false`). Every listed actor we compared, even one with 1 user and 88 runs, is verified. |
| Agensi search | "web design rules" | 1 (first skill result) | |
| Agensi search | "design system", "brand" | not in first 25 | The top skill for "design system" carries the words in its name. Ours does not. |
| Google (Search Console) | la-maschinerie.de/faehigkeiten/ | indexed, 0 impressions in 28 days | Last crawl 2026-11-29. Site overall: 10,017 impressions, 124 clicks (2026-11-03 to 2026-11-30). |
| Coinbase x402 Bazaar | EU Tender Signals | not listed | Listing needs a first settled payment. None yet. |
| GitHub | la-maschinerie/katalog | new today | |

### What we change
1. Complete identity verification at Apify (Console → Actors → Insights → Payouts). Expected effect: all three actors enter the default Store search.
2. Add "design system" to the name or tags of the Agensi skill.
3. First paid call to the x402 endpoint, so the Bazaar lists it.
