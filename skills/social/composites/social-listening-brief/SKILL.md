---
name: social-listening-brief
description: Generate a GooseWorks Social Listening Report for a brand. One backend job reads what people post about the brand, its competitors and its niche on TikTok, Instagram, YouTube, LinkedIn and Reddit, pulls comments and transcripts for the top posts, and returns a hosted report with brand perception, competitor perception, niche trends, top voices and next actions.
---

# Social Listening Report

Order a Social Listening Report and hand back the link. The searching, reading and analysis happen on the GooseWorks server; this skill only asks the right questions, quotes the price, starts the job, waits for it and reports the result.

## Prerequisite

This workflow requires the GooseWorks MCP connector. It uses three tools: `social_listening_report` (quote and start), `job_get` (poll) and `social_listening_report_read` (read the finished report). If `social_listening_report` is not in the advertised tool list, explain that the connection is out of date and stop; do not scrape social networks yourself to imitate the report.

## What the report contains

| Section | What it says | Built from |
|---|---|---|
| Headline | Three sentences with the biggest takeaways | Everything below |
| How people see you | Praise, complaints and questions, with quotes and the posts behind them | Posts about the brand, filtered by a relevance check so a common brand name does not pull in unrelated posts |
| How people see each competitor | The same, per tracked competitor | Posts about each competitor |
| What is working in your niche | Formats, hooks, sounds and angles that get engagement | Niche searches plus transcripts of the top posts |
| Top voices | Creators who keep showing up, with reach and their best post | Authors across every search |
| What to do next | Three to five actions that hand off to other GooseWorks work (remix an ad from a hook, research a creator, save a post to Inspiration, dig into a competitor) | The analysis |

Every claim cites the posts it came from, and every section links to its saved feed in GooseWorks. When few people post about the brand yet, the report says so plainly and leads with the niche instead of inventing perception.

## Depth options

| Depth | What it reads | Typical time |
|---|---|---|
| Quick | Captions from every network | About 2 minutes |
| Standard (default) | Quick, plus comments and transcripts on the top 20 posts | About 4 minutes |
| Deep | Standard on the top 40 posts, plus a second page of niche results | About 7 minutes |

The price is a flat number of credits per depth, reserved when the job starts and charged only when the report is ready. A failed report charges nothing.

## Tool calls

| Step | Call | Notes |
|---|---|---|
| Quote | `social_listening_report` with `dry_run: true` | Free. Returns one quote per depth: credits and expected minutes. |
| Start | `social_listening_report` with `brand_id`, `depth`, optional `competitor_ids` and `extra_queries` | Paid. Reserves the flat price and starts the job. Returns `job_id`, `kind: "social_listening_report"` and an `app_link`. |
| Poll | `job_get` with `{ job_id, kind: "social_listening_report" }` | Read-only. `result.stage` moves through planning, searching, enriching, analyzing; `status` ends at complete or failed. |
| Read | `social_listening_report_read` with `brand_id` and `report_id` | Free. Headline, section summaries, actions, a few evidence tiles and the link. Without `report_id` it lists past reports. |

## Workflow

1. Resolve the brand (`account_whoami`, then `brand_read` if the account has more than one brand). Ask which brand only when it is genuinely ambiguous.
2. Read the tracked competitors from `competitor_read`. Offer to include up to five; if the user has none tracked, say the competitor section will be empty and offer `competitor_link` first, without blocking the report on it.
3. Call `social_listening_report` with `dry_run: true` and show the three depths as a short table with credits and minutes. Recommend Standard unless the user asks for a fast first look (Quick) or is preparing a launch or pitch (Deep).
4. Ask for an explicit yes on the chosen depth and its credit price. Accept up to five extra niche queries if the user volunteers topics; otherwise leave `extra_queries` empty, the planner builds them from the brand kit.
5. Call `social_listening_report` once without `dry_run`. Save `job_id` and `app_link`. Tell the user it is running and roughly how long it takes.
6. Poll `job_get` every few seconds with `kind: "social_listening_report"`. Report a stage change at most once per stage ("searching five networks", "reading comments and transcripts", "writing the report"). Never start a second report while one is running; it would reserve credits twice.
7. When `status` is complete, call `social_listening_report_read` with the report id and reply with the headline, one line per section with its strongest point, the actions, and the link. Offer the first action as the next step.
8. When `status` is failed, report `error` in plain words, say that nothing was charged, and offer to try again at the same depth.

## Rules

- Quote first, start only after an explicit yes. The quote call is the only free write-side call.
- One report per request. If the user wants a second brand or a different depth, that is a new quote and a new yes.
- Do not paste raw post lists or comment dumps into chat. The report page holds the detail; the chat gets the summary and the link.
- Never describe a public social sample as representative of all customers, and do not infer sensitive personal traits about anyone quoted.
- A report is a snapshot. For an older report, read it with `social_listening_report_read` instead of generating a new one, unless the user wants fresh data.
