# Source
- Source: https://github.com/opentech-dev/tesseract-claude-plugin (skills/make-a-video-ad)
- Author: Eightcell Labs, Inc. (ops@tesseract.dev)
- License: MIT
- Imported: 2026-12-21
- Changes: Renamed from `make-a-video-ad` to `tesseract-video-ad` (the skill only works with Tesseract). Merged the non-portable `when_to_use` key into the description; added `license`, `metadata` and a Setup section.

## Notes
- Verdict: Quickest way to get a short social video ad from a product photo when Dean has a Tesseract account; every job has a hard cost cap.
- Good at: Director-style shot plans, right aspect ratio per platform, cost agreed first with max_usd, multi-scene continuous films.
- Weak at / risks: Pay per job and prices only visible in the app; download links expire after an hour; less control than a self-hosted studio.
- Alternatives: open-higgsfield (self-hosted, pay-per-use, more model control), remotion (code-built videos, templated), fooocus (free local images); Creatify or Arcads for UGC-style avatar ads.
- Review: Read every file at commit 05f9d0d (2 SKILL.md, plugin and marketplace manifests, mcp.json, .mcp.json, gemini-extension.json, README, LICENSE; PNGs are logos). Instructions only, no scripts or hooks; the only remote host is the official MCP server https://app.tesseract.dev/api/core/tesseract/mcp (OAuth). Jobs are sent on to fal.ai or Google for generation (per its README). Not the Tesseract OCR engine. Plan prices weren't found online; check in the app.
