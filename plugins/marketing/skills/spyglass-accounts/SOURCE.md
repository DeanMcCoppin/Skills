# Source
- Source: https://github.com/spyglass-so/claude-plugin (skills/spyglass-accounts)
- Author: Spyglass (support@spyglass.so)
- License: MIT
- Imported: 2026-12-21
- Changes: Kept the original body. Rewrote description; added `license`, `metadata` and a Setup section with the MCP command.

## Notes
- Verdict: Needed alongside spyglass-media: resolves the right brand (it warns about substring and homonym collisions) and indexes missing ones.
- Good at: Batch lookups, niche discovery with follower and demographic filters, on-demand indexing with polling limits.
- Weak at / risks: Indexing takes minutes and can fail on unreachable domains; creator filters use Instagram follower counts only.
- Alternatives: Manual Meta Ad Library / TikTok Creative Center (free, no hooks or angle analysis); Foreplay or utopis/open-ad-spy (self-hosted swipe file, MIT) for saving ads rather than researching them. Pairs with stefanbrain for writing copy from what wins.
- Review: Read every file at commit 3b589b9 (2 SKILL.md, plugin.json, .mcp.json, README, LICENSE). Instructions only: no scripts, hooks or telemetry; the only remote host is the official MCP server https://mcp.spyglass.so/mcp (OAuth). spyglass-media mentions an HTTP API (`GET https://api.spyglass.so/v2/account/posts`) that its own text says currently returns 501; re-check on update.
