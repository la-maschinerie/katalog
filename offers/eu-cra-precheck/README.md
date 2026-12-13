# EU Cyber Resilience Act (CRA) Pre-Check

A paid MCP server for agents. One tool, `cra_precheck`, takes eight answers about a product with digital elements and returns whether it falls under the EU Cyber Resilience Act (Regulation (EU) 2024/2847) and its class: default, important class I, important class II or critical. Each step carries the article it rests on (German notation: Art., Abs., Anhang).

Fixed rules, no AI model: the same answers always give the same result. A pre-check, not legal advice and not a conformity assessment.

## Where
- MCP endpoint: `https://eu-check.la-maschinerie.de/mcp` (streamable HTTP, JSON answers, no session)
- PaidMCP directory: listing requested ([pull request #87](https://github.com/paidmcp/directory/pull/87)), waiting for review

## Price
0.02 USDC per `tools/call`, on Base (eip155:8453), paid over x402 v2. No account, no API key.
`initialize` and `tools/list` are free. Incomplete or invalid answers are rejected before payment and never charged. If the tool fails after payment, the payment is not settled.

## Setup
With [paidmcp-client](https://paidmcp.dev/connect) (local wallet with spend limits):

```bash
claude mcp add eu-cra-precheck -- npx -y paidmcp-client run https://eu-check.la-maschinerie.de
```

Any MCP client with its own x402 wallet can connect to `https://eu-check.la-maschinerie.de/mcp` directly. An unpaid `tools/call` answers HTTP 402 with the payment request in the `PAYMENT-REQUIRED` header; send the signed payment in `PAYMENT-SIGNATURE` and repeat the call.

## Input
```json
{
  "answers": {
    "hasDigitalElements": true,
    "commercialActivity": true,
    "excludedCategory": "none",
    "economicOperatorRole": "manufacturer",
    "productCategory": "software",
    "importantClassISignals": ["vpn"],
    "importantClassIISignals": ["none_of_these"],
    "criticalSignals": ["none_of_these"]
  }
}
```
All eight answers are required. The allowed values are in the input schema of `tools/list`.

## Output
`state`, `scopeResult`, `productClass`, `findingKeys`, `decisionTrace` (every rule step with `matched` and its article), `rulePack` (`cra-eu-2024-2847`, version 1), `evaluatorVersion`, `disclaimer`.

## Status
live since 2026-12-13

## Maintainer
La Maschinerie (Edgar Roth Solutions) · social@la-maschinerie.de · [la-maschinerie.de](https://la-maschinerie.de)

## Test record
See [TESTS.md](TESTS.md).
