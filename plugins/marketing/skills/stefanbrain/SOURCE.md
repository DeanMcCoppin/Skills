# Source
- Source: https://github.com/Stefan-Brain/stefanbrain-plugin (skills/stefanbrain)
- Author: StefanBrain / Copy and Funnel Accelerator LLC (support@stefanbrain.com)
- License: MIT
- Imported: 2026-12-21
- Changes: Kept the original body. Rewrote description; added `license`, `metadata` and a Setup section; changed the tool-prefix note from the vendor plugin's `plugin_stefanbrain_stefanbrain` to `mcp__stefanbrain__` to match the setup command here.

## Notes
- Verdict: Only worth it if Dean or a client already pays for StefanBrain; at ~$499/mo it's for agencies running a lot of paid-ad copy, not occasional landing pages.
- Good at: Direct-response method from a known copywriter, saved products and projects as context, long jobs (scripts, funnel reviews), follow-ups in the same chat.
- Weak at / risks: Expensive; output only as good as the brief; long reviews can take 15+ minutes; nothing is sent or published from chat (done in the app).
- Alternatives: Claude writing copy directly (free, decent); coleschaffer/copywritingskills-rmbc and dtc-copywriting-skills (MIT skill packs built on Stefan Georgi's RMBC method, no subscription) are worth evaluating as a free alternative; Spyglass for research before writing.
- Review: Read every file at commit 41b82ef (2 SKILL.md, plugin.json, marketplace.json, mcp.json, .mcp.json, README, LICENSE; logo.png is an image). Instructions only, no scripts or hooks; the only remote host is the official MCP server https://stefanbrain.com/api/developers/v1/mcp (OAuth). The skill tells Claude to show StefanBrain's answer verbatim and not write its own copy meanwhile: that's product positioning, not a rule override, and Claude still writes copy itself when Dean asks without StefanBrain.
