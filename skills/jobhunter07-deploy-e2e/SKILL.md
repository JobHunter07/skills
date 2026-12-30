---
name: jobhunter07-deploy-e2e
description: Deploy JobHunter07 sites safely: Playwright gate, single-purpose commits, E2E live verification. Use for every deploy to any JobHunter07 site.
category: engineering
---

# JobHunter07 Deploy + E2E
## Gate
We are live and cannot afford regressions. Full Playwright suite green against preview before deploy, live after. GitHub pipelines per repo: build+harness+Playwright, deploy only after green. Blog lanes: spec/docs-only = no build/deploy; content = gates+build+smoke; code = full Playwright.
## Commits
Single-purpose, always split code/tests/spec. PR auto-merge on green gate; issue left OPEN for Brian review; Refs #N never Closes.
## After deploy
E2E live test, report pass/fail per item with evidence: home, post/page touched, share, footer version stamp, forum/chat/book where relevant, plus the surface the change touched. Any fail = fix, redeploy, retest before reporting.
## Honesty
Never report deployed/done on build success alone. Name iPad/signed-in/phone items as Brian's check. app.jobhunter07.com do-not-touch. No money/spending without Brian's word.
