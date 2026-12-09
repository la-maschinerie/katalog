# 4-Viewport Screenshot

Enter a URL, get four screenshots: mobile 390x844, tablet 768x1024, desktop 1440x900 and wide 1728x1117. Flags sideways overflow for each size. You only pay for complete checks.

## Where
- Apify: https://apify.com/lamaschinerie/vier-formate-screenshot
- GitHub Action (Marketplace): https://github.com/marketplace/actions/4-viewport-screenshot-check, runs the check on every pull request with your own Apify token. Source: https://github.com/la-maschinerie/viewport-screenshot-action
- Skill for coding agents (Claude Code, Codex, Cursor and others that read `SKILL.md`): after the agent builds or changes a page, it asks you before a paid run, runs the check with your own Apify connection and reports one finding per screen. Install: `npx skills add la-maschinerie/katalog --skill four-viewport-screenshot`. Source: [skills/four-viewport-screenshot](../../skills/four-viewport-screenshot/SKILL.md)

## Price
0.02 USD per successful check. Failed runs are not charged. Price since 2026-12-01, before 0.05.

## Status
live since 2026-11-25

## Example
See [EXAMPLE.md](EXAMPLE.md).

## Test record
See [TESTS.md](TESTS.md).

