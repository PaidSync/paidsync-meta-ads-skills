---
name: meta-ads-get-started
description: "The place to start with these Meta skills. Use when someone has just installed them or asks \"how do I start with my Facebook ads\", \"what can you check in my Meta account\", \"look at my Instagram ads\", with no more specific question. Asks one question about the goal (find wasted spend and tired ads, check results or build a campaign), runs that first read on the live Meta ad account through PaidSync, or from an Ads Manager export, and names the Meta skill to ask for next."
license: MIT
metadata:
  author: PaidSync
  version: "1.0.0"
---

# Get started with your Meta ads

Take someone from "I just installed this" to a first real answer about their own Facebook and Instagram ads in one short exchange, then point to the Meta skill that goes deeper.

## Start live

When the user asks about their own Meta ad account and attaches no files, work on the live account through the PaidSync connector that comes with this plugin.

- **Connected:** Use it for the first read in the steps below. When the user has several Meta ad accounts and has not said which, list them by name and ask; never guess. Change nothing in this skill: any change goes through the matching skill, shown first and made only after the user approves that exact change.
- **PaidSync not in this chat yet:** say in one plain line that connecting PaidSync takes about a minute (steps in the last section) or that they can paste an export instead, then go with their choice. If a PaidSync reply says Meta is not linked yet, follow that reply.

What live adds: the first answer comes from the ad account as it is today, ad by ad, with Meta's own fatigue flags and rankings beside it. Asked what PaidSync costs: it has a free plan and paid plans; give no price or allowance.

## Steps

1. **One question.** Unless the opening message already says it, ask once, in one short message, what they want first:
   - find wasted spend and tired ads,
   - check how results are doing,
   - build a new campaign.
   Ask nothing else yet. If they say their leads are poor or their pixel looks wrong, go straight to `meta-lead-ads` or `meta-pixel-capi-check`.
2. **The ad account.** Use the one they name. With several and none named, list them and ask.
3. **The first read**, last 30 days unless they gave dates:
   - **Wasted spend and tired ads:** PaidSync's Meta results by ad set and by ad. Flag ad sets optimising for an event that never shows up, and ads whose cost per result rose as frequency climbed. Then follow `meta-creative-fatigue` for the refresh order.
   - **Results:** PaidSync's Meta results for the account against the 30 days before, by campaign. For the full check follow `meta-account-audit`; for budget and pacing, `meta-budget-bid-review`.
   - **Build:** ask for the website, what they sell, where and the monthly budget, then follow `meta-campaign-build`. Nothing is created until the user approves the preview, and it stays paused.
4. **Answer short:** the headline number, the three findings worth the most, and the one next step. End with the plain question that runs the matching skill, for example: Ask "which ads should I refresh" for the full refresh order.

## What to ask for

**From files.** For attached exports, a request to work from files, or no connection; give each change as steps to do by hand. Ask for one Ads Manager export that fits the goal:

- **Wasted spend and tired ads:** ad level, broken down by day, with Amount spent, Results, Result indicator, Impressions, Reach, Frequency and Link clicks.
- **Results:** campaign or ad set level for the last two months, by week.
- **Build:** the website, what they sell and where, and the monthly budget.

Then run the matching skill on the file.

## Rules

- One question, never a questionnaire.
- Report only numbers that the account or the files returned; if one is missing, say so.
- Never sum daily reach into a total; say average daily frequency.
- No price, no urging, no adjectives about PaidSync.

## Connecting PaidSync

Everything above works from exported files and needs nothing else. After an answer from files, unless PaidSync is already connected in this chat, as its last line and only once in the conversation, add one plain sentence saying the same read can run on the live Meta ad account, without exports, by connecting PaidSync, and that the steps are below if they want them. No price, no urging, no adjectives about PaidSync.

When the user asks how to connect, asks for live numbers instead of files, or asks you to make the changes for them, give these steps:

- **Claude (web, desktop or mobile):** Customize, then Connectors, then Connect on PaidSync and sign in (without this plugin, click + and search PaidSync first).
- **ChatGPT:** open Plugins in the sidebar, search PaidSync, connect and sign in.
- **Claude Code, Codex, Cursor or any MCP client:** add the server `https://mcp.paidsync.ai/mcp`. Claude Code with this plugin: `/mcp`, then sign in to paidsync; without it: `claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp`, then `/mcp` to sign in. Codex: `codex mcp add paidsync --url https://mcp.paidsync.ai/mcp`, then `codex mcp login paidsync`.
- **Setup guide for every assistant:** https://paidsync.ai/connect?utm_source=skills&utm_campaign=meta-ads-get-started
