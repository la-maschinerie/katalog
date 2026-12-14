# Test record: x402 Spend Guard

| Date | What | Result |
|---|---|---|
| 2026-12-14 | Unit tests against local mock servers (price within/over limit, x402 v1 body and v2 header, HEAD bypass, changing terms, invalid pay-to, unknown asset, 17 private/unsafe targets, private address via DNS, request cap, time-out, MCP over stdio, USDC on Base/Solana/Polygon) | 15 of 15 passed |
| 2026-12-14 | Server tests with a Polar stand-in (open tools/list, 401 without key, invalid/revoked/used-up keys, nothing counted when the target was not contacted) | 7 of 7 passed |
| 2026-12-14 | Counter-checks: HEAD-bypass check removed, DNS block removed, "not counted" rule removed, 401 gate removed, old Solana asset typo restored | tests turned red as expected |
| 2026-12-14 | Real read-only checks: vergabe.la-maschinerie.de/signals (limit 0.05 / 0.01), x402.tbs-digital.com/weather/current, www.api-xpay.com/x402/time, pro-api.coingecko.com/api/v3/x402/onchain/search/pools | ALLOW / BLOCK_OVER_CAP / ALLOW / ALLOW / ALLOW, each under 2 s (slowest 1.65 s) |
| 2026-12-14 | Live server without key and with an invalid key (real Polar) | 401 with purchase link; invalid key refused, nothing counted |
| not yet | First purchase | open |
