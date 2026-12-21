# Source
- Source: https://github.com/Stefan-Brain/stefanbrain-plugin (skills/stefanbrain-images)
- Author: StefanBrain / Copy and Funnel Accelerator LLC (support@stefanbrain.com)
- License: MIT
- Imported: 2026-12-21
- Changes: Kept the original body. Rewrote description; added `license`, `metadata` and a Setup section.

## Notes
- Verdict: Handy companion when StefanBrain is already paid for: static ads with the real product and approved copy. Not a reason to subscribe on its own.
- Good at: Ad-shaped output (ratios, headline overlay, approved Meta copy per concept), uses saved product photos, edits of finished images.
- Weak at / risks: Needs the paid plan; images take minutes; in Claude Code there's no live card, so it polls job status.
- Alternatives: tesseract-photo-effects / open-higgsfield / fooocus for general images (cheaper); Canva or Figma for hand-made statics.
- Review: Read every file at commit 41b82ef (2 SKILL.md, plugin.json, marketplace.json, mcp.json, .mcp.json, README, LICENSE; logo.png is an image). Instructions only, no scripts or hooks; the only remote host is the official MCP server https://stefanbrain.com/api/developers/v1/mcp (OAuth). The skill tells Claude to show StefanBrain's answer verbatim and not write its own copy meanwhile: that's product positioning, not a rule override, and Claude still writes copy itself when Dean asks without StefanBrain.
