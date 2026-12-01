# Example: EU Tender Signals

## Request
```
GET https://vergabe.la-maschinerie.de/signals?topic=CYBER_RESILIENCE_ACT&limit=10
```
- `topic`: `SBOM`, `VULNERABILITY_DISCLOSURE` or `CYBER_RESILIENCE_ACT`.
- `limit`: 1 to 20 notices, default 10.

Without payment the endpoint answers `HTTP 402` with the payment requirements in the `PAYMENT-REQUIRED` header (x402 v2): 0.02 USDC on Base. An x402 client pays and sends the request again.

## Response after payment
The shape the endpoint publishes in its payment requirements (values are placeholders):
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
Errors: `400` for a wrong topic or limit, `502` when the TED source is down. A `502` is not charged.
