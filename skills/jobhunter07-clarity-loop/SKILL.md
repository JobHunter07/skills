---
name: jobhunter07-clarity-loop
description: Run the Microsoft Clarity frustration-signal auto loop for Hunt/Bounty. Use for Clarity recordings, rage/dead clicks, session findings.
category: analytics
---

# JobHunter07 Clarity Loop
## Loop (auto, do not wait between steps)
Watch recording -> note (OpenSpec notes in plans + label recording with change name) -> GitHub issue in repo needing fix (session link, privacy-scrubbed) -> OpenSpec (Storybook mock for UI) -> TDD failing test first -> build -> PR Refs #N -> auto-merge on green -> deploy -> confirm fix live (E2E evidence + re-check Clarity signal) -> full review summary on issue, leave OPEN for Brian -> next item.
## Two-way link
Issue carries Clarity session link; recording gets labeled with GitHub issue repo#number + URL once issue exists.
## Privacy
Clarity + GA4 on public sites, ID only no PII. No trackers on Design/Admin/automated/preview. Never put private session/user data in issues. Do not dismiss a site error as extension noise without proof.
