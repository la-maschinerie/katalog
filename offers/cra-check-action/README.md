# CRA Check: EU Cyber Resilience Act scope and evidence (GitHub Action)

A GitHub Action that reads a small `.cra-profile.json` from your repository and checks it on every release against fixed, versioned rules for the EU Cyber Resilience Act (Regulation (EU) 2024/2847):

1. Scope and class: is the product in scope, and is it a default, important (class I or II) or critical product by your own answers?
2. Missing evidence: which of five points are not confirmed yet (support period, vulnerability handling process, disclosure policy, security contact, SBOM or component list)?

Every finding names the article or annex it is based on, what to do and which evidence is needed. Report as JSON and Markdown, plus a card in the job summary. The rules are the same as in our [CRA Rule Check (MCP)](../cra-rule-check-mcp) (`cra-evaluator@1.0.0`, `cra-eu-2024-2847` v1, `cra-annex1-docs` v1). No AI model is involved.

## Where
- GitHub Marketplace: [https://github.com/marketplace/actions/cra-check-eu-cyber-resilience-act-scope-and-evidence](https://github.com/marketplace/actions/cra-check-eu-cyber-resilience-act-scope-and-evidence) (categories Security, Reporting, listed since 2026-12-14)
- Repository: [la-maschinerie/cra-check-action](https://github.com/la-maschinerie/cra-check-action) (`uses: la-maschinerie/cra-check-action@v1`)
- Product page: [la-maschinerie.de/faehigkeiten/cra-check-github-action](https://www.la-maschinerie.de/faehigkeiten/cra-check-github-action/)

## Price
- Polar license key: 9 USD one-time for 25 checks: [buy](https://buy.polar.sh/polar_cl_cJYmBZi9TSsNUs3E0rINdgnCoj7B4zZhFyL040PC9ci). Each run that really checks uses one.
- Or your own Apify token: 0.10 USD per run, billed to your own Apify account (runs our public actor `lamaschinerie/cra-rule-check-mcp`).

Without a key the step is skipped with a notice and your build is not affected. Nothing is used up.

## Setup
```yaml
- uses: actions/checkout@v4
- uses: la-maschinerie/cra-check-action@v1
  with:
    polar-license-key: ${{ secrets.CRA_CHECK_LICENSE_KEY }}
```

## Limits
- Not legal advice and not a conformity assessment. The check relies only on your own answers; it does not look at your code or documents.
- The rule packs were compared with the regulation text and summaries by the authors, not by a lawyer.
- The profile does not leave the runner. The only network call is the access check.

## Status
live since 2026-12-14

## Maintainer
La Maschinerie (Edgar Roth Solutions) · social@la-maschinerie.de · [la-maschinerie.de](https://la-maschinerie.de)

## Test record
See [TESTS.md](TESTS.md).
