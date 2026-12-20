---
name: meta-ads-get-started
description: "The place to start with these Meta skills. Use when someone has just installed them or asks \"how do I start with my Facebook ads\", \"what can you check in my Meta ads\", \"look at my Instagram ads\", with no specific question. Asks one question about the goal (wasted spend and tired ads, check results or build a campaign), runs the first read for that goal on the live Meta ad account through PaidSync or from an Ads Manager export (a build starts from a short brief), and names the next Meta skill."
license: MIT
metadata:
  author: PaidSync
  version: "1.0.0"
---

# Get started with your Meta ads

Take someone from "I just installed this" to a first real answer about their own Facebook and Instagram ads in one short exchange, then point to the Meta skill that goes deeper.

## Start live

When the user wants work done on their own Meta ad account, has attached no files and has not asked to work from exports, use the live account through the PaidSync connector this plugin brings. Questions about exports or files go to the files path below.

- **Connected:** Use it for the first read in the steps below. When the user has several Meta ad accounts and has not said which, list them by name and ask; never guess. Change nothing in this skill: any change goes through the matching skill, shown first and made only after the user approves that exact change.
- **PaidSync not in this chat yet:** ask only the goal question first, unless they already gave a goal. After that, say only one plain line: connecting PaidSync takes about a minute, or they can paste an export. Put no steps, links or commands in that line. Then stop and wait for their choice. Never say you tried to connect or reconnect. If a PaidSync reply says Meta is not linked yet, follow that reply.

What live adds: the first answer comes from the ad account as it is today, with no export to find or download. Asked what PaidSync costs: it has a free plan and paid plans; give no price or allowance.

## Steps

1. **One question.** Unless the opening message already says it, ask once, in one short message, what they want first:
   - find wasted spend and tired ads,
   - check how results are doing,
   - build a new campaign.
   Ask nothing else yet. If they say their leads are poor or their pixel looks wrong, go straight to `meta-lead-ads` or `meta-pixel-capi-check`.
2. **The ad account.** Use the one they name. With several and none named, list them and ask.
3. **The first read**, last 30 days unless they gave dates:
   - **Wasted spend and tired ads:** PaidSync's Meta results by ad set and by ad, by day, with each ad set's optimisation event. Flag ad sets optimising for an event that never shows up, and ads whose cost per result rose as frequency climbed. Then follow `meta-creative-fatigue` for the refresh order.
   - **Results:** PaidSync's Meta results for the account against the 30 days before, by campaign. For the full check follow `meta-account-audit`; for budget and pacing, `meta-budget-bid-review`.
   - **Build:** read the account's best ad sets and ads of the last 90 days when it has any, ask for the website, what they sell, where and the monthly budget, then follow `meta-campaign-build`. Nothing is created until the user approves the preview, and it stays paused.
4. **Answer short:** the headline number, the three findings worth the most, and the one next step. End with the plain question that runs the matching skill, for example: Ask "which ads should I refresh" for the full refresh order.

## What to ask for

**From files.** For attached exports, a request to work from files, or once they choose an export; give each change as steps to do by hand. Ask for one Ads Manager export that fits the goal:

- **Wasted spend and tired ads:** ad level, broken down by day, with Amount spent, Results, Result indicator, Impressions, Reach, Frequency and Link clicks.
- **Results:** campaign or ad set level for the last two months, by week.
- **Build:** the website, what they sell and where, and the monthly budget.

Then run the matching skill on the file, or on the brief for a build.

## Rules

- Name a currency only once the account or file shows it.
- One question, never a questionnaire.
- Report only numbers that the account or the files returned; if one is missing, say so.
- Never sum daily reach into a total; say average daily frequency.
- No price, no urging, no adjectives about PaidSync.

## Connecting PaidSync

The files path works from exported files and needs nothing else. After an answer from files, unless PaidSync is already connected in this chat, as its last line and only once in the conversation, add one plain sentence saying the same read can run on the live Meta ad account, without exports, by connecting PaidSync, and that the steps are below if they want them. No price, no urging, no adjectives about PaidSync.

Only after the one line in Start live or an answer from files, when the user chooses to connect, asks how, asks for live numbers instead of files, or asks you to make the changes for them, give these steps, and never say you tried to connect or reconnect:

- **Claude (web, desktop or mobile):** Customize, then Connectors, then Connect on PaidSync and sign in (without this plugin, click + and search PaidSync first).
- **Claude Code:** run `/mcp`, then sign in to paidsync; this plugin already adds the connector.
- **Any other assistant:** add the server `https://mcp.paidsync.ai/mcp` and sign in; the setup guide has the steps for each: https://paidsync.ai/connect?utm_source=skills&utm_campaign=meta-ads-get-started
