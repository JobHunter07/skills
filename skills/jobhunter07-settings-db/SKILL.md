---
name: jobhunter07-settings-db
description: JobHunter07 settings architecture: all values in settings + database, never hard-coded. Use when adding any configurable value, default, price, label, or limit.
category: engineering
---

# JobHunter07 Settings + DB
## Rule (Brian, Dec 24, 2026)
All setting values live in settings and database, never hard-coded anywhere. Extract every configurable value into admin settings/ + database, then consume from there.
## Model
DB-mapped/Admin-UI, files<->DB sync with DB winning, secrets name-only in settings (values in secret store, exact case-sensitive names). Defaults documented in manifest/fixture; changing a default is Brian's call for pricing/cohorts.
## Checklist for a new value
Setting key + type + default + Admin UI field + DB seed/migration + consumer reads setting + test that flipping setting changes behavior + fallback documented.
## Pricing guardrail
Founding cohorts/defaults never change without Brian; checkout never refuses payment as full; seekers free forever.
