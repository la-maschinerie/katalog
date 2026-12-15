# Receipt Slip and CRA Rule Check (MPP)

Two deterministic checks for AI agents in one HTTP service, paid per call over MPP (HTTP 402). No account, no AI model, same input gives the same output.

## POST /slip
Your agent describes an action and gets back exactly one status:

| Status | Meaning |
|---|---|
| `requested` | The change is on the allowed list. It is requested, not executed. |
| `refused` | Not released: field not allowed, success claimed without matching evidence, or a new payment address. |
| `evidenced` | At least one supplied piece of evidence matches its SHA-256 fingerprint. |
| `unknown` | Something is missing or not recognised. Nothing is guessed. |

Action types: `change`, `success_claim`, `payment_address_change`. The slip executes nothing and adds nothing.

## POST /check
Rule-based pre-check for the EU Cyber Resilience Act (Regulation (EU) 2024/2847): scope, product class, findings and the full decision trace. Questions and allowed answers are free at `GET /rulepacks`. Article citations are partly in German.

## Where
- Endpoint: https://cra-check.la-maschinerie.de ([openapi.json](https://cra-check.la-maschinerie.de/openapi.json), [llms.txt](https://cra-check.la-maschinerie.de/llms.txt))
- MPPScan: [listing](https://www.mppscan.com/server/fba1373c412afebf4d1d9677afe57dfca0aa1b4b572ad83cad46d2688545cecb), listed since 2026-12-15
- mpp.dev directory: requested, not listed yet ([PR #1388](https://github.com/tempoxyz/mpp/pull/1388))
- Product page (German): [la-maschinerie.de/faehigkeiten/pruefzettel-ki-agenten](https://www.la-maschinerie.de/faehigkeiten/pruefzettel-ki-agenten/)

## Price
0.01 USDC per call, paid over MPP on Tempo. Invalid input gets 400 before any payment is requested. `unknown` and `INCOMPLETE_INPUT` are results and are charged.

## Limits
- The slip checks that evidence and fingerprint match. It cannot know whether the evidence itself is true.
- It does not stop your agent. What happens after `refused` is up to you.
- The CRA check is not legal advice and not a conformity assessment.

## Status
live since 2026-12-15

## Maintainer
La Maschinerie (Edgar Roth Solutions) · social@la-maschinerie.de · [la-maschinerie.de](https://la-maschinerie.de)

## Test record
See [TESTS.md](TESTS.md). Example: [EXAMPLE.md](EXAMPLE.md).
