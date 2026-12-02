# EU Tender Signals: paid per call over x402

The newest EU public tenders from TED (Tenders Electronic Daily) on one cyber security topic: SBOM, vulnerability disclosure or the Cyber Resilience Act. Use it to find public buyers in Europe who tender for these topics. No account, no API key: each call is paid with 0.02 USDC on Base over the x402 protocol (version 2).

- Endpoint: `GET https://vergabe.la-maschinerie.de/signals`
- Price: 0.02 USDC per call (`amount` `20000` with 6 decimals), network Base (`eip155:8453`), asset USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
- Errors are not charged: `400` for a wrong topic or limit, `502` when the TED source is down.

## Parameters
| Parameter | Values | Default |
|---|---|---|
| `topic` | `SBOM`, `VULNERABILITY_DISCLOSURE`, `CYBER_RESILIENCE_ACT` | required |
| `limit` | 1 to 20 notices, newest first | 10 |

## Step 1: ask without paying
```bash
curl -s -D - -o /dev/null \
  "https://vergabe.la-maschinerie.de/signals?topic=CYBER_RESILIENCE_ACT&limit=10"
```

The endpoint answers `HTTP 402`. The header `PAYMENT-REQUIRED` carries the payment requirements as base64-encoded JSON:

```bash
curl -s -D - -o /dev/null \
  "https://vergabe.la-maschinerie.de/signals?topic=SBOM&limit=1" \
  | grep -i '^payment-required:' | cut -d' ' -f2 | tr -d '\r' | base64 -d
```

Decoded (shortened):

```json
{
  "x402Version": 2,
  "error": "Payment required",
  "resource": {
    "url": "https://vergabe.la-maschinerie.de/signals",
    "mimeType": "application/json",
    "serviceName": "EU procurement signals"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:8453",
      "amount": "20000",
      "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
      "payTo": "0x5dd572F80031243e83956251B36E1952Bab7f8AF",
      "maxTimeoutSeconds": 300,
      "extra": { "name": "USD Coin", "version": "2" }
    }
  ]
}
```

## Step 2: pay and repeat the request
Any x402 version 2 client does this for you: it reads `PAYMENT-REQUIRED`, signs a USDC payment of `amount` to `payTo` on the given network with your wallet, and repeats the same request with the signed payment in the `PAYMENT-SIGNATURE` header. The answer then comes with `HTTP 200`, the data in the body and the settlement in the `PAYMENT-RESPONSE` header.

The wallet needs USDC on Base. Keep its private key in your environment or a key store, never in code or in a prompt.

## Response after payment
```json
{
  "topic": "CYBER_RESILIENCE_ACT",
  "retrieved_at": "2026-11-26T10:00:00.000Z",
  "source": "TED - Tenders Electronic Daily, Publications Office of the European Union (ted.europa.eu). Reused under the EU reuse policy (Commission Decision 2011/833/EU).",
  "disclaimer": "Results of a text search in public EU procurement notices. Not complete, not legal advice. Only the notices published in the Official Journal (OJ S) are authentic; check the linked notice.",
  "count": 1,
  "notices": [
    {
      "publication_number": "000000-2026",
      "title": "Example title of a notice",
      "buyer_name": "Example authority",
      "buyer_country": "DEU",
      "cpv_codes": ["72000000"],
      "publication_date": "2026-11-20",
      "notice_url": "https://ted.europa.eu/en/notice/-/detail/000000-2026",
      "matched_topic": "CYBER_RESILIENCE_ACT"
    }
  ]
}
```

The values above are placeholders from the shape the endpoint publishes. Always link the user to `notice_url`: only the notice in the Official Journal is authentic.

## Notes
- The results come from a text search in public notices. They are not complete.
- Test record: [offers/vergabesignale](../offers/vergabesignale).
