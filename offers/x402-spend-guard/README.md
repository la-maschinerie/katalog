# x402 Spend Guard: pre-pay check for agent payments (MCP)

An MCP server for AI agents that pay x402 services on their own. One tool, `check_payment_target`, asks the paid endpoint what it would charge **before** your agent pays, and returns one verdict with the HTTP evidence:

| Verdict | Meaning | What your agent should do |
|---|---|---|
| `ALLOW_UNDER_CAP` | Every announced price is within your limit, HEAD does not bypass the paywall, terms were identical on two requests. | May pay. |
| `BLOCK_OVER_CAP` | Every announced price is above your limit. | Do not pay. |
| `BLOCK_UNSAFE_ENDPOINT` | Not https, private/internal address (also via DNS), HEAD bypass, terms changing between requests, invalid pay-to address. | Do not pay. |
| `UNKNOWN_NEEDS_HUMAN` | Not decidable: no answer in time, redirect, no 402, unknown asset, options on both sides of your limit. | Ask a person. |

It never pays, never signs and needs no wallet. At most 3 read-only requests per check (GET, HEAD, GET), time budget 1.8 s.
Known USDC assets: Base, Base Sepolia (testnet), Solana, Polygon. Prices are compared as exact integers.

## Where
- MCP endpoint: `https://x402-spend-guard.la-maschinerie.de/mcp` (streamable HTTP, JSON answers)
- Official MCP Registry: `de.la-maschinerie/x402-spend-guard` ([registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/de.la-maschinerie%2Fx402-spend-guard/versions/latest), listed since 2026-12-14)
- Product page: [la-maschinerie.de/faehigkeiten/x402-spend-guard](https://www.la-maschinerie.de/faehigkeiten/x402-spend-guard/)

## Price
9 USD one-time for a license key with 250 checks, sold through Polar: [buy](https://buy.polar.sh/polar_cl_4rMlYoiMBsLbZl2rcJ4CO66VOAnCt6CXDFALI2seyJ1).
A check is counted only when the target was actually contacted (a bad limit or a blocked private address is free). `initialize` and `tools/list` are free.

## Setup
Send the key as `Authorization: Bearer <license key>` (or `X-API-Key`). Without a key `tools/call` answers HTTP 401 with the purchase link.

```bash
claude mcp add --transport http x402-spend-guard https://x402-spend-guard.la-maschinerie.de/mcp --header "Authorization: Bearer <license key>"
```

## Input
```json
{ "url": "https://example.com/paid-endpoint", "limit_usdc": "0.05" }
```

## Output
`verdict`, `reason`, `url`, `limit_usdc`, `offers[]` (each `network`, `asset`, `pay_to`, `scheme`, `known_usdc`, `price_usdc`), `requests[]` (method, status, ms), `request_count`, `elapsed_ms`, `note`, `counted`, `checks_remaining`.

## Limits
- The verdict covers what the service announces at the moment of the check. It cannot promise what the service will really charge, or whether it delivers.
- It does not keep a total budget across payments. Pass the remaining amount as `limit_usdc`.
- Redirects are not followed.

## Status
live since 2026-12-14

## Maintainer
La Maschinerie (Edgar Roth Solutions) · social@la-maschinerie.de · [la-maschinerie.de](https://la-maschinerie.de)

## Test record
See [TESTS.md](TESTS.md). Example: [EXAMPLE.md](EXAMPLE.md).
