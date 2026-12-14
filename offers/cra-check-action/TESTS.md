# Test record: CRA Check (GitHub Action)

| Date | What | Result |
|---|---|---|
| 2026-12-14 | Own tests (`node test/run-tests.js`): three sample profiles, skip without key, rejected key, network error, missing profile, `fail-on`, key masking, same input = same report | 10 of 10 passed |
| 2026-12-14 | Counter-check: skip logic broken on purpose (no key → allowed) | test turned red, as expected |
| 2026-12-14 | Real run with our own Apify token and sample profile 1 | checked, 3 missing evidence points found, JSON + Markdown written, token only in the mask command |
| 2026-12-14 | Real run with a wrong Polar key | rejected by Polar (HTTP 404), step skipped, exit code 0 |
| open | First purchase | not yet |

Not tested yet: a real Polar key (would need a purchase), a run on a GitHub-hosted runner.
