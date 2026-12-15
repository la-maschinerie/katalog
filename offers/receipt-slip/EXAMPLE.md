# Example: Receipt Slip

## Input
```
POST https://cra-check.la-maschinerie.de/slip

{ "action": { "type": "success_claim" } }
```

## Output
```json
{
  "slipVersion": 1,
  "slipId": "96ea72820eab8b1c",
  "status": "refused",
  "reason": "Success is claimed, but no piece of evidence matches its fingerprint. No evidence is added.",
  "evidencedBy": [],
  "executed": false,
  "supplemented": false
}
```
Real output of the rule code on 2026-12-15, run locally. Over the network the service first answers HTTP 402 with the payment details.
