# Awesome Muse Skills — JobHunter07 Shortlist

Reviewed Dec 30, 2026 from the catalog index (`catalog.csv` in [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills)): **3,486 skills = 951 originals + 2,535 curated imports, 60 combined categories**. Top categories: general 487, design 293, data 252, ai-agents 251, development 214.

Method: one index file, keyword/category filtering per JobHunter07 area — no page-by-page scraping. Verdicts: **Adopt** = use as-is after reading; **Adapt** = ideas into our own skill; **Skip** = not now, reason given. Originals are MIT (repo license). Curated imports keep their own licenses — check attribution in `skills-imported.json` before reuse; never copy bodies wholesale. Links go to the catalog site search / repo path.

Browse: https://aicodedecode.github.io/awesome-muse-skills/skills/

## Top 30 for JobHunter07

| # | Skill | Category | Source / license | Why useful | Invoke when | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | skill-first-router | muse | original, MIT | Routes every task to a matching skill first, safety vetting | Start of any task | Adopt (rule already in AGENTS.md) |
| 2 | frontend-design | web-dev | curated import, check folder | Distinctive UI direction, anti-template | New surfaces, hero art direction | Adapt into design-system skill |
| 3 | web-design-guidelines | design | curated import (Vercel), check folder | UI/a11y audit: focus, forms, motion | Design QA pass | Adopt for audits |
| 4 | accessibility-design-checker | creative-design | original, MIT | WCAG color/type/focus/motion checklist | Any UI change | Adopt |
| 5 | react-best-practices | development | original, MIT | React component/data/perf rules | Hunt/Bounty React work | Adopt |
| 6 | astro-pro | development | original, MIT | Astro islands, content collections, SSG | Blog work | Adopt |
| 7 | vite-pro | development | original, MIT | Vite build/config | Hunt app build issues | Adopt |
| 8 | typescript-pro | development | original, MIT | TS patterns | TS migration/code | Adopt |
| 9 | tailwind-pro / shadcn-ui | development | original, MIT | Tailwind/shadcn patterns (Design repo) | Design/React Bits work | Adapt, no forced migration |
| 10 | framer-motion-pro / motion-designer | development/creative | original, MIT | Motion springs/layout | Motion polish | Adapt to house easing tokens |
| 11 | threejs-for-the-web | development | original, MIT | Three.js heroes, perf, a11y | Blog/Muse portal 3D | Adopt |
| 12 | cloudflare-pro | development | original, MIT | Workers/D1/Pages patterns | Any Cloudflare deploy | Adopt |
| 13 | supabase-pro | database | original, MIT | Supabase Auth/RLS/migrations safely | Auth/data changes | Adopt |
| 14 | postgres-pro | database | original, MIT | Postgres modeling/tuning | Schema/query work | Adopt |
| 15 | auth-pro | web-development | original, MIT | Sessions, OAuth/OIDC, MFA | SSO/login changes | Adopt |
| 16 | api-integration-specialist | development | original, MIT | Auth/pagination/retries/webhooks | New API connector | Adopt |
| 17 | playwright-pro | testing | original, MIT | Playwright E2E patterns | Journey tests | Adopt |
| 18 | tdd-pro | development | original, MIT | Red-green-refactor | Every feature/fix | Adopt (already process) |
| 19 | visual-diff-gate-lite | testing | original, MIT | Visual diff gating | Visual compare QA | Adapt |
| 20 | seo-site-auditor | web-development | original, MIT | Indexation/metadata/internal links | SEO audits (Ahrefs follow-up) | Adopt |
| 21 | aeo-geo | web-development | original, MIT | AI answer-engine optimization | Blog/agent front door | Adopt |
| 22 | content-strategist | business-marketing | original, MIT | Content pillars/calendar | Blog planning | Adapt |
| 23 | copywriter | business-marketing | original, MIT | One promise, testable headlines | Landing/tweet copy | Adapt to Brian voice |
| 24 | email-pro / email-templates | enterprise-communication | original, MIT | Email craft/templates | Named sends only (stop-all-emails) | Adapt, guardrail first |
| 25 | email-best-practices | email | resend/email-best-practices, check license | Deliverability from Resend | Support/transactional email | Adopt |
| 26 | stripe-integration | business | curated import, check folder | Stripe checkout/subscriptions | Founding billing | Adapt, verify against Stripe docs |
| 27 | google-analytics | analytics | original, MIT | GA4 reporting | Theme A/B + traffic reads | Adopt |
| 28 | mcp-builder / mcp-doctor | ai-agents | original, MIT | Build/debug MCP servers | MCP tools work | Adopt |
| 29 | github-actions-pro | workflow-automation | original, MIT | CI workflows | Pipeline fixes | Adopt |
| 30 | csharp-pro | development | original, MIT | C#/.NET patterns | Brian .NET templates | Adopt |

## Also useful, by area

- **Design/UI/motion/a11y:** landing-page-designer, ai-ui-generation, animation-principles (import), improve-animations (emilkowalski/skills import), design-taste-frontend + impeccable (Anti-Slop bundle imports — adapt, check licenses).
- **Testing/QA:** playwright-e2e-builder (import), spec-driven-development (import — compare with OpenSpec), skill-lint (validate SKILL.md safety).
- **Content/blog:** AgriciDaniel/claude-blog imports (23), humanizer (import — careful, Brian voice wins), social-media-manager.
- **Marketing/growth:** coreyhaines31/marketingskills imports (10), cold-email — **Skip while stop-all-emails stands**.
- **Support:** customer-support-playbook, ticket-triage (anthropics import).
- **Security:** security-auditor, secrets-manager, sast-dast-pro, skill-security-auditor (import).
- **Agent/MCP:** agent-tool-builder, agent-evaluation, agent-workflows, skill-creator, skill-catalog-health-check.
- **Data:** data-visualization (import) for scorecards.

## Skip / defer, with reasons

- Liquid-glass / WebGL / cursor-effect skills: iPad Safari perf, ADD rule.
- Scraping/social-automation skills: platform rules + no-scrapers stance; X disconnected.
- Paid/Pro-tier skills and anything needing spending: no money on anything yet.
- Attack-execution / credential-handling imports: catalog removed 25 on Dec 27, 2026; still read every import before use.
- Generic enterprise frameworks (Angular/Spring/K8s depth): not our stack.

## How search-before-work happens

1. `muse.skill_search` local/custom skills (includes JobHunter07 skills installed in `~/workspace/custom-skills/`).
2. This shortlist + catalog site search for the task keywords.
3. Read the chosen `SKILL.md` fully; check license/source for imports; adapt guardrails (no money, stop-all-emails, Brian-only surfaces) before following any step.
