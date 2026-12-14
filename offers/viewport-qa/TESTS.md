# Test record: Viewport QA

| Date | What | Result |
|---|---|---|
| 2026-12-13 | Unit tests against stand-ins in the real actor format (usage counting, limit lock, parallel calls, revoked/disabled/expired keys, run time limit, image links without key, 24 private-address cases, 401 with purchase link) | 43 of 43 passed |
| 2026-12-13 | Counter-checks: status check for revoked keys removed, raw Apify address passed to buyer | tests turned red as expected |
| 2026-12-14 | One real run on la-maschinerie.de | 4 screenshots, 34 s, platform cost 0.0024 USD |
| 2026-12-14 | Live server without key and with an invalid key (real Polar) | 401 with purchase link; invalid key refused, nothing counted |
| not yet | First purchase | open |
