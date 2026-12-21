# Source
- Source: https://github.com/opentech-dev/tesseract-claude-plugin (skills/photo-effects)
- Author: Eightcell Labs, Inc. (ops@tesseract.dev)
- License: MIT
- Imported: 2026-12-21
- Changes: Renamed from `photo-effects` to `tesseract-photo-effects`. Merged `when_to_use` into the description; added `license`, `metadata` and a Setup section.

## Notes
- Verdict: Good for quick product shots and animated photo effects on social posts; overkill for one plain image.
- Good at: 250+ ready effects with prices up front, image generation and instruction-based edits, consent and rights guardrails.
- Weak at / risks: Pay per job; public links or base64 only (10 MB max); results depend on fal.ai/Google models it routes to.
- Alternatives: open-higgsfield (self-hosted, pay-per-use, more model control), remotion (code-built videos, templated), fooocus (free local images); Creatify or Arcads for UGC-style avatar ads.
- Review: Read every file at commit 05f9d0d (2 SKILL.md, plugin and marketplace manifests, mcp.json, .mcp.json, gemini-extension.json, README, LICENSE; PNGs are logos). Instructions only, no scripts or hooks; the only remote host is the official MCP server https://app.tesseract.dev/api/core/tesseract/mcp (OAuth). Jobs are sent on to fal.ai or Google for generation (per its README). Not the Tesseract OCR engine. Plan prices weren't found online; check in the app.
