---
name: jobhunter07-theme-packs
description: Build and debug JobHunter07 self-contained theme packs, per-site selection, screenshot thumbnails, and A/B experiments. Use for themes hub, blog packs, Admin Themes.
category: design
---

# JobHunter07 Theme Packs
## Model
All formatting lives in a self-contained pack per site: `src/themes/<pack>/{manifest.json,tokens.json,theme.css}` — colors, type, spacing, radii, shadows, borders, component styles, icon style, motion, density. Components consume tokens only. Admin/hub selects and splits; it holds no formatting. New theme = drop in pack, zero component edits. Duplication across sites is intentional; no runtime cross-site dependency.
## Precedence (blog)
QA `?theme=` > personal > guest > experiment > public > Sage fallback. Pre-paint `[data-theme]`, no FOUC, query stays visible, loader URL build-versioned (stale loader cache shipped a regression).
## Thumbnails
Every theme in the hub gets a screenshot thumbnail, no exceptions: real rendered hero in that theme, edge-to-edge card top, distinguishable side by side at iPad card size, alt text, regeneration script, count thumbnails == count themes.
## A/B
Sticky hash bucketing, bots/DNT/internal excluded, GA4 theme_id/experiment_id/variant/theme_qa, engaged-reader primary metric, >=28 days AND >=200/variant, directional only, never auto-apply. Winner = one dropdown change. User theme wins over A/B.
## Verify
Journey tests: every pack ?theme=, guest pick->apply->persist->clear, signed-in pick->apply->sign-out, sign-in slot in every pack.
