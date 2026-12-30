---
name: jobhunter07-qa-journeys
description: QA JobHunter07 with visual compare and A-to-Z user-journey tests. Use before calling any feature/fix done, before deploy, and after deploy.
category: testing
---

# JobHunter07 QA Journeys
## Bar for done
Function tests alone are never done. QA = visual compare live vs expected/mock/Storybook desktop/iPad/phone light/dark + complete user journeys end-to-end, signed-in and guest.
## Journeys that must exist
Seeker entering info (21-step wizard, gates, Range, never-want, availability), Talent Hunter posting a Need, match on seeker, match on talent, reveal->reply->48h expiry, Inbox Hunts draft->review->invite, auth email/password/Google/SSO carry-over/recovery, theme set in hub -> applies on each site, ?theme= per pack, sign-in slot/avatar/fallback, Support ticket -> drawer -> reply, blog read/subscribe/share, Admin themes/experiment, MCP tools, Founding trial/checkout.
## Rules
- Every item Brian mentions gets regression/E2E tests, red first, in the A-to-Z suite (JobHunter07/e2e). Gaps named in COVERAGE.md, never faked.
- Specs map requirement -> test or GAP. Signed-in journeys need seeded TEST accounts (test<->real matching blocked, excluded from counts); secrets only in CI/Secure Vault.
- Playwright gate before deploy; E2E live test after every deployment with per-item evidence.
- Report test names + counts + evidence. Name iPad/live-Google/Stripe checks as Brian's.
