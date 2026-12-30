---
name: jobhunter07-design-system
description: Apply the JobHunter07 design system: six-systems spec, sage/burnt-orange, DM Serif/Sans, Material Symbols Rounded, motion tokens, ADD-friendly one-thing-per-screen UI. Use for any JobHunter07 UI, mock, Storybook story, or visual change.
category: design
---

# JobHunter07 Design System
## Before you start
Search skills first (local/custom + Awesome Muse Skills). Read design repo `DESIGN.md` — it is canonical; this skill is the checklist, not a fork of it.
## Rules
- Editorial journal, not SaaS landing. Sage `#446B54` family, burnt-orange `#C75109`, page `#F5F7F6`, white cards (never cream), DM Serif Display Title Case headings, DM Sans sentence-case body.
- Same logo everywhere: compass in dark square + wordmark + site subline. Material Symbols Rounded only — no Lucide/Hugeicons/emoji-as-icons. Check no literal ligature text (`expand_more`) renders.
- Six-systems spec: Apple HIG primary; spacing 4/8/12/16/24/32/48/64/80; breakpoints <600/600-839/840-1199/>=1200; wizard column max 720px; type 40/48,32/40,24/32,20/28 headings, 16/24,14/20,12/16 body floor; touch 48px min, 56px primary; contrast 4.5:1 text, 3:1 large, never color alone, sage<->orange never paired.
- Button radius 12, card radius 16. Motion: durations 0/120/200/320ms, easings trail-out/gate-in/spring-soft/spring-snappy; reduced-motion always instant; one moving thing; transform/opacity only; CLS 0.
- Assume seeker ADD/short attention: one thing per screen, one entry at a time, hand-holding, never hide a fail or skip a hard gate.
- Mock -> design Storybook (design.jobhunter07.com, all sites/images) -> OpenSpec -> TDD -> build -> visual compare -> deploy. options.md desktop-only, append-only, collect first.
- Measure alignment in real pixels, never eyeball.
## Verify
Visual compare live vs mock/Storybook desktop/iPad/phone light/dark; divergences fixed or named with compare shots + regression test. Brian iPad/signed-in/phone = his check, never claim it.
