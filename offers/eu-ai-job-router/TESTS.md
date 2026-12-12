# Test record: EU AI Act & GDPR LLM Router

| Date | What | Result |
|---|---|---|
| 2026-12-12 | 11 test cases offline (`node --test`), each run twice with identical result and hashes | 11 of 11 passed |
| 2026-12-12 | Counter-check: cost-limit rule and GDPR Art. 9 rule switched off on purpose | the matching test turned red both times |
| 2026-12-12 | Article references checked against the English texts on EUR-Lex (GDPR, EU AI Act, Cyber Resilience Act) | all match |
| 2026-12-12 | Probe run on Apify with the prefilled input | passed (ROUTE_EU_API, 0.32 EUR) |

Rule-based, no language model: the same input gives the same verdict. The numbers in tests and examples are sample values. Not legal advice.
