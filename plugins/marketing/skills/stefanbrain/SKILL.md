---
name: stefanbrain
description: "Get direct-response marketing copy from StefanBrain (Stefan Georgi's AI copywriter) through its connector: hooks, angles, ad copy, video ad scripts, landing page and email copy, and line-by-line reviews or rewrites of existing copy, grounded in products saved in the StefanBrain account. Use when Dean asks StefanBrain or SB for something, or wants high-converting ad or sales copy for a product he keeps in StefanBrain. Needs the StefanBrain MCP connector and a paid plan."
license: MIT
metadata:
  pricing: paid
  cost: "Needs a StefanBrain plan: about $499/mo Base or $999/mo Elite per a third-party listing, with a 72-hour free trial (2026-12-21; confirm on stefanbrain.com). Requests use the plan's monthly allowance."
  tags: [copywriting, direct-response, ad-copy, hooks, mcp]
---

# Working with StefanBrain

StefanBrain is an expert direct-response copywriter that runs on its own servers, with the user's
saved products, projects and brand details. Each request uses the user's StefanBrain plan. Your
part is to hand it the request with the facts it needs, wait for its answer, and show that answer.
StefanBrain's work is what the user came for, so present it as StefanBrain wrote it rather than
rewriting it or adding copy of your own.

## Setup (once, ask Dean first)

Needs a StefanBrain account with an active plan or trial, and its hosted MCP server (OAuth sign-in, no key in files):

```bash
claude mcp add --transport http stefanbrain https://stefanbrain.com/api/developers/v1/mcp
```

Then `/mcp` → `stefanbrain` → sign in. Every request uses the StefanBrain plan's monthly allowance.

Its tools come from the StefanBrain connector; hosts show them under the connector's name (Claude
Code shows them as mcp__stefanbrain__<tool> when added with the setup command above). When the user wants
something written here without StefanBrain, write it yourself.

## Asking

Call `ask_stefanbrain` with a `message` that holds:

- the user's request, in their own words;
- the facts StefanBrain can't see: the product, offer, price, audience, links, where the copy will
  run and its character limits, and anything the user required.

Leave out writing instructions the user didn't give, such as a framework, structure, length, tone,
angles or sample copy. StefanBrain applies its own copywriting method, and added instructions
override it, which usually makes the copy weaker.

When the user names a product or project they keep in StefanBrain, say its name in the message and
StefanBrain uses what is saved there. If you have the project's id from `query_projects`, also pass
it as `project`.

Attachments, at most 10 per ask across both lists:

- Public image links go in `image_urls`.
- Video and web page links go in the `message`; StefanBrain opens them itself.
- For a file the user gave you, call `stage_file` with its public `url`, or with its `base64_data`,
  `filename` and `content_type`, then pass the returned `upload_id` in `file_ids`.

## Follow-ups

Later requests continue the same StefanBrain chat, which already holds the brief and the earlier
answers. Pass the `chat` id the last answer returned, and send only the change, for example "make
hook 3 shorter" or "same angle, for men over 50". The id matters because StefanBrain sometimes
answers a request in a fresh chat; without it, the follow-up could land in another one. For
unrelated work, pass `chat` set to "new" so the old brief doesn't carry over.

## Long answers

Short requests answer within about a minute. Longer work, such as a full script or a review of a
funnel, comes back still running, with a `run_id` and a `next_action`. Then:

1. Tell the user in one line that StefanBrain is working on it.
2. Follow the `next_action`. For `wait`, pass the `run_id` in its `ids` list. For the job tools,
   call `get_job_status` with the `family` and `run_id` the ask returned until it finishes, then
   `get_job_result` with the same two.
3. Repeat while the work is queued or running. Most answers take 1 to 4 minutes; a full review can
   take 15 minutes or more.

Waiting is the only way to get this answer. Asking `ask_stefanbrain` again for the same request
starts a second turn that the user pays for too, and writing your own version in the meantime
replaces the work the user asked StefanBrain for.

Stop waiting when the work finishes, fails, is cancelled, or needs the user:

- A question: put it to the user, then send their reply the way the result says: `answer` with
  the work's `id` and the question's `asked_at`, or, on older connections, `answer_request` with
  its `request_id`.
- An approval: give the user its link, since approvals are only given in the StefanBrain app.
- A failure or cancellation: tell the user what the result says; try again only when the user
  agrees or the error says a retry is safe.

## Showing the answer

Show StefanBrain's answer in full, keeping its wording and structure: the `answer` of an inline
reply, or the result text of finished work. Give the `app_url`, where the user can open the same
chat in StefanBrain and carry on; keep the one from the first reply when the finished work has
none. Add your own comments after the answer only when the user asks for them.

## What stays in the StefanBrain app

StefanBrain prepares emails, posts and ad launches but does not send or publish them from a chat;
the user finishes them in the app through the `app_url`. Plans and usage are managed in the app
too. When a call says the account has no access or has used its allowance, tell the user so and
point them to stefanbrain.com; another try gives the same answer.
