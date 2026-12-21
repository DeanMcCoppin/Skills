# Source
- Source: https://github.com/spyglass-so/claude-plugin (skills/spyglass-media)
- Author: Spyglass (support@spyglass.so)
- License: MIT
- Imported: 2026-12-21
- Changes: Kept the original body. Rewrote description to say when to trigger; added `license` and the repo's `metadata` block; added a Setup section (the plugin's bundled `.mcp.json` is replaced by a `claude mcp add` command, since this marketplace doesn't ship MCP configs).

## Notes
- Verdict: The go-to for competitor ad research when a client runs paid social; skip it for a one-off look at one brand (the free Meta Ad Library is enough).
- Good at: Paid Meta + organic IG/TikTok in one index; hooks, angles and campaign clusters; very specific guardrails against common query mistakes (channel vs placement, status defaults, taxonomy guessing, cost of big pulls).
- Weak at / risks: Billed per creative, and an unbounded pull can cost ~$1 and ~200k tokens in one call; only indexed accounts are searchable; no published plan prices.
- Alternatives: Manual Meta Ad Library / TikTok Creative Center (free, no hooks or angle analysis); Foreplay or utopis/open-ad-spy (self-hosted swipe file, MIT) for saving ads rather than researching them. Pairs with stefanbrain for writing copy from what wins.
- Review: Read every file at commit 3b589b9 (2 SKILL.md, plugin.json, .mcp.json, README, LICENSE). Instructions only: no scripts, hooks or telemetry; the only remote host is the official MCP server https://mcp.spyglass.so/mcp (OAuth). spyglass-media mentions an HTTP API (`GET https://api.spyglass.so/v2/account/posts`) that its own text says currently returns 501; re-check on update.
