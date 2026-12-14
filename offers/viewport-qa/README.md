# Viewport QA: responsive screenshot check (MCP)

An MCP server for AI assistants. One tool, `viewport_check`, opens a public web page in four screen sizes and returns, for each size, a screenshot link, a flag for sideways scrolling and the HTTP status of the page.

Sizes: phone (`handy`) 390×844, tablet 768×1024, desktop 1440×900, large desktop (`desktop-gross`) 1728×1117. The screenshots are taken by our [4-Viewport Screenshot](../vier-formate-screenshot) actor; you do not need an Apify account.

## Where
- MCP endpoint: `https://viewport-qa.la-maschinerie.de/mcp` (streamable HTTP, JSON answers)
- Official MCP Registry: `de.la-maschinerie/viewport-qa` ([registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/de.la-maschinerie%2Fviewport-qa/versions/latest), listed since 2026-12-14)
- Product page: [la-maschinerie.de/faehigkeiten/viewport-qa](https://www.la-maschinerie.de/faehigkeiten/viewport-qa/)

## Price
9 USD one-time for a license key with 100 checks, sold through Polar: [buy](https://buy.polar.sh/polar_cl_9ZjL3c36SQ88pYd5cImJ7d5RidT3yDWYipGjf3a9DWy).
A check is counted only when the run succeeded. `initialize` and `tools/list` are free.

## Setup
Send the key as `Authorization: Bearer <license key>` (or `X-API-Key`). Without a key the server answers HTTP 401 with the purchase link.

```bash
claude mcp add --transport http viewport-qa https://viewport-qa.la-maschinerie.de/mcp --header "Authorization: Bearer <license key>"
```

## Input
```json
{ "url": "https://www.example.com/" }
```
Public http(s) addresses only. Private and internal addresses are refused before any browser starts.

## Output
`url`, `formats[]` (each `format`, `width`, `height`, `imageUrl`, `sidewaysScroll`, `httpStatus`), `checksRemaining`, `counted`.
Image links point to `viewport-qa.la-maschinerie.de/bild/<id>`, hold no key and are valid for one hour.

## Limits
- One run takes about 35 seconds. After 55 seconds the run is aborted and nothing is counted.
- Screenshots come from Chrome on our server; Safari on a real iPhone can differ.
- Two calls with the same key run one after the other.

## Status
live since 2026-12-14

## Maintainer
La Maschinerie (Edgar Roth Solutions) · social@la-maschinerie.de · [la-maschinerie.de](https://la-maschinerie.de)

## Test record
See [TESTS.md](TESTS.md). Example: [EXAMPLE.md](EXAMPLE.md).
