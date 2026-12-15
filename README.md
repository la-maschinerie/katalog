# La Maschinerie catalog

Everything La Maschinerie offers, in one place: what each offer does, where to get it, what it costs and how it was tested.

- **Machine-readable:** [`catalog.json`](catalog.json), the single source for names, prices, versions and checksums.
- **Guides for developers and coding agents:** [`docs/`](docs), starting with [getting started](docs/getting-started.md): how to call each offer from code, with inputs, outputs and examples.
- **Skills for coding agents:** [`skills/`](skills). Install with `npx skills add la-maschinerie/katalog`.
- **One folder per offer:** [`offers/`](offers), each with a README, an example (`EXAMPLE.md`) and a test record (`TESTS.md`).
- **What changed:** [`CHANGELOG.md`](CHANGELOG.md).
- **Publisher:** Edgar Roth Solutions, Rosenweg 3, 74858 Aglasterhausen, Germany · [la-maschinerie.de](https://la-maschinerie.de) · social@la-maschinerie.de

## Rules we keep
1. Only facts. Prices, dates and test results are written down as they happened.
2. Every folder here links to its listing. The Apify listings link back to their folder here. Agensi does not allow links to other websites, so its listing has no link back.
3. A status only says "live" when the listing answers today.
4. Files sold through our own checkout carry a SHA-256 checksum, so you can check that you got exactly this package.

## Offers
| Offer | Status | Price |
|---|---|---|
| [4-Viewport Screenshot](offers/vier-formate-screenshot) | live | $0.02 per successful check |
| [CRA Rule Check (MCP)](offers/cra-rule-check-mcp) | live | $0.10 per assessment |
| [Branded Slide Video Maker](offers/branded-slide-video-maker) | live | $0.10 per video |
| [Brand Web Design Rules](offers/brand-web-design-rules) | live | $8.29 one-time |
| [ScrollFilmStage for Framer](offers/scrollfilmstage) | checkout in review | $15 one-time |
| [EU Tender Signals (x402)](offers/vergabesignale) | live | 0.02 USDC per call |
| [EU AI Act & GDPR LLM Router](offers/eu-ai-job-router) | live | $0.02 per decision |
| [EU CRA Pre-Check (paid MCP)](offers/eu-cra-precheck) | live | 0.02 USDC per call |
| [Viewport QA (MCP)](offers/viewport-qa) | live | $9 for 100 checks |
| [CRA Check (GitHub Action)](offers/cra-check-action) | live | $9 for 25 checks |
| [x402 Spend Guard (MCP)](offers/x402-spend-guard) | live | $9 for 250 checks |
| [Receipt Slip and CRA Rule Check (MPP)](offers/receipt-slip) | live | 0.01 USDC per call |

