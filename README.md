# JobHunter07 Skills

Original agent skills for building [JobHunter07](https://jobhunter07.com) — One-and-Done Matching where either side hunts, neither is prey, and the target is always the role.

Built for Tom (Brian's Muse agent) and any coding agent working on JobHunter07. Format follows the open Agent Skills convention (`SKILL.md` with `name` + `description` frontmatter), modeled on [Awesome Muse Skills](https://aicodedecode.github.io/awesome-muse-skills/skills/) (3,486 skills: 951 originals + 2,535 curated imports).

## Search before you work

Standing rule (Brian, Dec 30, 2026): **before starting work, search skills to see if one can be used** — local/custom skills, this repo, and [Awesome Muse Skills](https://aicodedecode.github.io/awesome-muse-skills/skills/). Our reviewed shortlist from that catalog is in [`docs/awesome-shortlist.md`](docs/awesome-shortlist.md).

## Catalog — 12 original skills

| Skill | Category | Use when |
| --- | --- | --- |
| [jobhunter07-design-system](skills/jobhunter07-design-system/SKILL.md) | design | Any UI, mock, Storybook story, visual change |
| [jobhunter07-qa-journeys](skills/jobhunter07-qa-journeys/SKILL.md) | testing | Before calling anything done; before/after deploy |
| [jobhunter07-theme-packs](skills/jobhunter07-theme-packs/SKILL.md) | design | Theme packs, hub, thumbnails, A/B experiments |
| [jobhunter07-og-media](skills/jobhunter07-og-media/SKILL.md) | marketing | OG/Twitter cards, sharing links, X cache |
| [jobhunter07-matching](skills/jobhunter07-matching/SKILL.md) | product | Gates, Fit Score, cards, Range |
| [jobhunter07-blog-post](skills/jobhunter07-blog-post/SKILL.md) | content | Blog posts, Building In Public, release notes |
| [jobhunter07-support-tickets](skills/jobhunter07-support-tickets/SKILL.md) | support | Support site, Admin Help drawer |
| [jobhunter07-deploy-e2e](skills/jobhunter07-deploy-e2e/SKILL.md) | engineering | Every deploy to any JobHunter07 site |
| [jobhunter07-clarity-loop](skills/jobhunter07-clarity-loop/SKILL.md) | analytics | Clarity recordings, frustration signals |
| [jobhunter07-mcp-tools](skills/jobhunter07-mcp-tools/SKILL.md) | ai-agents | MCP server tools, agent front door |
| [jobhunter07-recruiter-outreach](skills/jobhunter07-recruiter-outreach/SKILL.md) | marketing | Before drafting/sending recruiter email |
| [jobhunter07-settings-db](skills/jobhunter07-settings-db/SKILL.md) | engineering | Any configurable value/default/price/limit |

Machine-readable index: [`skills.json`](skills.json).

## Install / use

**Tom / Muse:** copy a skill folder into `~/workspace/custom-skills/<name>/` (or symlink it), then it is findable via skill search. Read the `SKILL.md` before the task it covers.

**Other agents (skills.sh format):**

```bash
npx skills add JobHunter07/skills --skill jobhunter07-qa-journeys
```

**Manual:** open `skills/<name>/SKILL.md`, paste into chat, say when to use it.

## Safety

Skills are instructions your agent will follow — read before installing, wherever they come from. These skills contain no secrets, no credentials, no installers. Guardrails inside them (stop-all-emails, no spending, Brian-only surfaces) are part of the skill; do not strip them when adapting.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Every skill: original writing, tight and actionable, references canonical docs (e.g. design repo `DESIGN.md`) instead of forking them, no secrets.

## License

MIT — see [LICENSE](LICENSE). Shortlist entries link to their sources; imported skills elsewhere keep their own licenses.
