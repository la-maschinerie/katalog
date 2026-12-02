# Getting started: calling La Maschinerie offers from code

This guide shows how to call our hosted offers from your own code or from an AI coding agent. Three of them run on Apify, one is a plain HTTP endpoint paid over x402.

| Offer | How you call it | Price | Guide |
|---|---|---|---|
| 4-Viewport Screenshot | Apify actor `lamaschinerie/vier-formate-screenshot` | 0.02 USD per successful check | [4-viewport-screenshot.md](4-viewport-screenshot.md) |
| CRA Rule Check | Apify actor `lamaschinerie/cra-rule-check-mcp`, also as MCP server | 0.10 USD per assessment | [cra-rule-check.md](cra-rule-check.md) |
| Branded Slide Video Maker | Apify actor `lamaschinerie/branded-slide-video-maker` | 0.10 USD per rendered video | [branded-slide-video-maker.md](branded-slide-video-maker.md) |
| EU Tender Signals | `GET https://vergabe.la-maschinerie.de/signals`, x402 | 0.02 USDC per call | [eu-tender-signals-x402.md](eu-tender-signals-x402.md) |

Prices and status are kept in [`catalog.json`](../catalog.json). If this guide and `catalog.json` ever disagree, `catalog.json` is right.

## What you need for the Apify actors
- An Apify account and its API token (Apify Console → Settings → API & Integrations).
- The charge goes to your Apify account. Each actor charges only for a finished result; runs that fail because of bad input or a broken page are not charged.

Keep the token in an environment variable, never in your code:

```bash
export APIFY_TOKEN="your-apify-token"
```

## Call an actor and wait for the result (HTTP)
`run-sync-get-dataset-items` starts a run, waits for it and returns the dataset items in one request. It waits up to 300 seconds; all three actors usually finish well within that.

```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/lamaschinerie~vier-formate-screenshot/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "ganzeSeite": false, "wartezeitSekunden": 1}'
```

The answer is a JSON array with one item per run.

## Call an actor with the Apify client (JavaScript)
```bash
npm install apify-client
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

// Start the run and wait until it has finished.
const run = await client.actor('lamaschinerie/vier-formate-screenshot').call({
  url: 'https://example.com',
  ganzeSeite: false,
  wartezeitSekunden: 1,
});

// Read the result.
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items[0]);
```

## Call an actor with the Apify client (Python)
```bash
pip install apify-client
```

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

# Start the run and wait until it has finished.
run = client.actor("lamaschinerie/vier-formate-screenshot").call(
    run_input={"url": "https://example.com", "ganzeSeite": False, "wartezeitSekunden": 1}
)

# Read the result.
items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items[0])
```

The same pattern works for every actor in this catalog: change the actor name and the input.

## The x402 endpoint
EU Tender Signals needs no account. It answers `HTTP 402` with the payment requirements, an x402 v2 client pays 0.02 USDC on Base and repeats the request. See [eu-tender-signals-x402.md](eu-tender-signals-x402.md).

## Who is behind this
Edgar Roth Solutions, Rosenweg 3, 74858 Aglasterhausen, Germany · [la-maschinerie.de](https://la-maschinerie.de) · social@la-maschinerie.de. Security reports: [SECURITY.md](../SECURITY.md).
