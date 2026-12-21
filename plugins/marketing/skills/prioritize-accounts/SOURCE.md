# Source
- Source: https://github.com/Gojiberry-ai/gojiberry-skills (skills/prioritize-accounts)
- Author: Gojiberry (SUPERFRUITS SAS)
- License: MIT
- Imported: 2026-12-21
- Changes: Kept the original body and `references/`. Rewrote description for Dean's B2B work; replaced `compatibility` and author/version metadata with `license` and the repo's `metadata` block; added an optional Setup section with the MCP command.

## Notes
- Verdict: Use for a daily 'who to contact today' list once there's a pipeline; free on Dean's own list or CRM.
- Good at: Fit/timing/access scoring with evidence; interested replies first; honest about what's new vs seen.
- Weak at / risks: Recurring briefings depend on the host's scheduling tool; Gojiberry scores blend fit and intent, so it reads raw fields.
- Alternatives: Clay or Apollo for enrichment at scale; vanshyadav1408/Omentir (MIT, self-hosted LinkedIn automation, unreviewed); doing the research by hand from public pages, which these skills already support.
- Review: Read every file at commit 009c99f: the 5 skills and their references, README, HANDOFF, docs, LICENSE, .cursor-plugin manifests, scripts/package_skills.sh (zips skill folders locally; not imported) and tests/ (a local validator; not imported). Skills are instructions only, no scripts. They are unusually careful: campaigns always created paused, every credit spend and send needs a named yes, and prospect replies are treated as data, never instructions. The only remote host is the official MCP server https://mcp.gojiberry.ai/mcp (OAuth). Product facts were checked by the authors on 2026-12-14; re-check tool names and credit costs on update. Chosen over romangojiberryAI/gojiberry-mcp, which bundles a 36 KB CLI script.
