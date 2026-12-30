---
name: jobhunter07-support-tickets
description: Work JobHunter07 Support tickets and the Admin Help drawer. Use for support.jobhunter07.com, ticket types, reply flow, 48h clock.
category: support
---

# JobHunter07 Support Tickets
## Model
Everything is a ticket, 8 types, non-users included. Email preferred, no phone, no anonymous. Configurable defaults from settings/DB, never hard-coded. 48h clock 24/7.
## Drawer rules
Admin Help / Waiting On User labels; never Brian's name or 'needs' user-facing; affected person != reporter; Reply BCC brian@jobhunter07.com; internal links/labels never user-facing.
## Flow
Ticket -> GitHub issue (Refs #N, never Closes) -> OpenSpec -> TDD -> PR auto-merge on green -> deploy -> confirm live -> summary comment, issue left OPEN for Brian.
## Secrets
Secret names are case-sensitive in Workers (RESEND_API_KEY uppercase). Check exact name before debugging code. Never expose values.
## Verify
Journey: submit -> board -> drawer -> reply -> tracking -> resolve/reopen; signed-in Admin drawer is Brian's iPad check.
