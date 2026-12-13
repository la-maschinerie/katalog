# Test record: EU Cyber Resilience Act (CRA) Pre-Check

| Date | What | Result |
|---|---|---|
| 2026-12-13 | Unit tests (rules, free discovery, 402, invalid input not charged, empty call) | 8 of 8 passed |
| 2026-12-13 | Rule core compared line by line with the evaluator it was ported from (cra-evaluator@1.0.0) | same logic |
| 2026-12-13 | PaidMCP endpoint check (`check-endpoints.mjs`) against the live endpoint | passed: payment required over HTTP 402, invalid payment rejected |
| 2026-12-13 | Coinbase x402 pre-check | valid, 24 of 26 checks (the two open ones are optional output examples) |
| not yet | First settled payment | open |
