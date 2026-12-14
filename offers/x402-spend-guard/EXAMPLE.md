# Example: x402 Spend Guard

## Input
```
Authorization: Bearer <license key>

tools/call check_payment_target
{ "url": "https://vergabe.la-maschinerie.de/signals", "limit_usdc": "0.05" }
```

## Output
```json
{
  "verdict": "ALLOW_UNDER_CAP",
  "reason": "All announced prices (up to 0.02 USDC) are within your limit of 0.05 USDC; HEAD does not bypass the paywall; terms were identical on two requests.",
  "url": "https://vergabe.la-maschinerie.de/signals",
  "limit_usdc": "0.05",
  "offers": [
    { "network": "eip155:8453", "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913", "pay_to": "0x5dd572F80031243e83956251B36E1952Bab7f8AF", "scheme": "exact", "known_usdc": "USDC on Base", "price_usdc": "0.02" }
  ],
  "requests": [
    { "method": "GET", "status": 402, "ms": 17, "payment_required_header": true },
    { "method": "HEAD", "status": 402, "ms": 14, "payment_required_header": true },
    { "method": "GET", "status": 402, "ms": 13, "payment_required_header": true }
  ],
  "request_count": 3,
  "elapsed_ms": 24
}
```
Real result of the check on 2026-12-14 against our own paid endpoint (0.02 USDC per call). `note` left out. A paid call also returns `counted` and `checks_remaining`.
