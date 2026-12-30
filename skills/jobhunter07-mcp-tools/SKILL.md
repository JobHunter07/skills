---
name: jobhunter07-mcp-tools
description: Add or change JobHunter07 MCP tools. Use for mcp.jobhunter07.com, agent front door, imports.
category: ai-agents
---

# JobHunter07 MCP Tools
## Principle
Everything gets MCP tools so the user's own agent can do it. Tagline: Agentic job hunting to the fullest.
## Rules
- Imports confirm-before-write. Keys scoped, no key leak in logs/responses; Brian's key in Secure Vault.
- Tool schemas typed, idempotent where possible, errors actionable. Read tools before write tools; preview-only write mode for tests.
- JobHunter07 will NOT use Plaid directly, ever. Seeker's own AI brings financial numbers through its own connections; MCP only does Range math and stores result.
- llms.txt on hunt/bounty/root; sitemap/robots live.
## Verify
Tools/list + read + preview write journey tests; health endpoint; no-key-leak guard test.
