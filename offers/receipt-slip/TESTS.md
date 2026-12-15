# Test record: Receipt Slip and CRA Rule Check

| Date | What | Result |
|---|---|---|
| 2026-12-15 | Own tests: all four slip statuses, CRA rules, invalid input, price and currency, empty price request, replay protection across a restart | 24 of 24 passed |
| 2026-12-15 | Counter-checks: payment rule for empty requests removed, currency setting removed | tests turned red as expected |
| 2026-12-15 | `mppx validate` against the live service | no failures; real payment skipped |
| 2026-12-15 | MPPScan registration check | 3 of 3 resources registered |
| not yet | First paid call | open |
