---
name: stefanbrain-images
description: "Make static ad images (square, portrait, landscape) with StefanBrain, with a headline on the image or approved Meta ad copy, for Dean's product or one saved in StefanBrain, and edit images it made. Use when Dean asks StefanBrain or SB for ad images, static ads or ad creatives. Needs the StefanBrain MCP connector and a paid plan."
license: MIT
metadata:
  pricing: paid
  cost: "Needs a StefanBrain plan (about $499/mo and up per a third-party listing, 72-hour trial; 2026-12-21). Images use the plan's monthly allowance."
  tags: [static-ads, ad-creatives, meta-ads, ai-image, mcp]
---

# Making images with StefanBrain

Put the whole request in one `create_images` call. For ads, the request has:

## Setup (once, ask Dean first)

Needs a StefanBrain account with an active plan or trial, and its hosted MCP server (OAuth sign-in, no key in files):

```bash
claude mcp add --transport http stefanbrain https://stefanbrain.com/api/developers/v1/mcp
```

Then `/mcp` → `stefanbrain` → sign in. Every request uses the StefanBrain plan's monthly allowance.

- `kind` set to "ad";
- `brief`: the user's request in their own words, with the product, offer and audience. Leave the
  creative direction to StefanBrain unless the user gave one, as it does for copy;
- `outputs`: mode "count" with how many images, or mode "concepts" with one concept per image
  when the user gives approved ad copy (below);
- `ratios`: "1:1" for square, "4:5" for portrait, "16:9" for landscape;
- `overlay`, when the user wants words on the image, such as a headline;
- `product_ids`, for a product saved in StefanBrain, so the real product appears in the ad.
  `manage_products` lists them: pass its `request` with action "list".

Approved Meta ad copy (primary text, headline, description) is stored exactly as given, so it goes
in each concept's `copy`, next to a short `direction`. That copy is separate from the words on the
image, which stay in `overlay`.

Example `create_images` arguments:

```json
{
  "request": {
    "kind": "ad",
    "brief": "2 square static ads for Lumen Sleep, a $39 magnesium sleep gummy for women 35 to 55 who wake up at 3am and can't fall back asleep.",
    "outputs": { "mode": "count", "count": 2 },
    "ratios": ["1:1"],
    "overlay": { "include": true, "headline": "Still awake at 3am?" }
  }
}
```

Example `create_images` arguments with approved copy:

```json
{
  "request": {
    "kind": "ad",
    "brief": "A 4:5 static ad for Lumen Sleep using the approved copy below.",
    "outputs": {
      "mode": "concepts",
      "concepts": [
        {
          "direction": "Use the approved copy as given.",
          "copy": {
            "primary_text": "Waking at 3am again?\n\nLumen Sleep is a magnesium gummy for women 35 to 55.",
            "headline": "Sleep through to morning",
            "description": "$39, free shipping"
          }
        }
      ]
    },
    "ratios": ["4:5"]
  }
}
```

The call returns the run's `runId` while the images are made, which takes a few minutes.

Then, if your connection offers `show_images`, call it straight away with that `runId` as its
`run_id`. In apps that show cards (Claude on the web, desktop and mobile, ChatGPT and others), a
StefanBrain card appears in the chat, shows progress, and fills in with the finished images by
itself, so there is nothing to poll. Tell the user in one line that the images will appear there.

Without `show_images`, or when the user can't see the card (Claude Code shows none), fetch the
images the way the `create_images` reply says. Usually that is `get_job_status` with `family`
"static_ad" and the `runId` as its `run_id`, every half minute until it finishes, then
`get_job_result` with the same two; show the download link of each image file it returns. When
the reply names `wait` instead, pass the id it gives in the `ids` list. A `runId` that `wait`
reports as not found has not failed: check it with `get_job_status`.

To change one finished image, call `edit_image` with the image as its source (the run and the
image's creative id) and what should change, then show the new run the same way.
