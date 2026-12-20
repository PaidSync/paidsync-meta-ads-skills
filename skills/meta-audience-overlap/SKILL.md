---
name: meta-audience-overlap
description: "Finds Meta ad sets that aim at the same people, live through PaidSync or from exports: compares each active ad set's locations, ages, custom and lookalike audiences, exclusions and interests, flags pairs that compete in the same auction, reads the delivery symptoms, and proposes exclusions or merges. Use for \"are my ad sets competing\", \"audience overlap\", \"should I merge these ad sets\", \"exclude purchasers from prospecting\"."
license: MIT
metadata:
  author: PaidSync
  version: "1.1.0"
---

# Meta audience overlap check

A check of which ad sets in a Meta account reach the same people, what that costs in delivery, and the smallest change that separates them.

## Start live

When the user wants work done on their own Meta ad account, has attached no files and has not asked to work from exports, use the live account through the PaidSync connector this plugin brings. Questions about exports or files go to the files path below.

- **Connected:** Use it for the same check: ask which Meta ad account when there are several and which dates, read every active ad set's targeting with its included and excluded audiences, the account's custom audiences and their rules, and each ad set's results for the period, and grade the pairs with the rules below. Each exclusion or merge is shown with the ad set's current targeting beside the new one. Show each proposed change first, and make it only after the user approves that exact change. Do not ask for exports; ask only for what the account cannot tell you (the goal, the target, which ad account when there are several).
- **PaidSync not in this chat yet:** say only one plain line: connecting PaidSync takes about a minute, or they can paste an export. Put no steps, links or commands in that line. Then stop until they choose; ask for nothing else first. Never say you tried to connect or reconnect. If a PaidSync reply says a platform is not linked yet, follow that reply.

What live adds: PaidSync reads every active ad set's targeting, the account's custom and lookalike audiences with their rules, and each ad set's results straight from Meta, and can estimate an audience's size before a change. Asked what PaidSync costs: it has a free plan and paid plans; give no price or allowance.

## What to ask for

**From files.** For attached exports, a request to work from files, or once they choose an export (give each change as steps to do by hand), ask once for:

- Ad set settings for every active ad set: locations, ages, genders, custom and lookalike audiences included and excluded, detailed targeting, Advantage+ audience on or off, optimisation event. An export or screenshots both work.
- Ad set results for the last 14 to 30 days: spend, impressions, reach, frequency, CPM, results, cost per result.
- Optional: Meta's Audience Overlap screen (Ads Manager, Audiences, pick up to five saved or custom audiences, Actions, Show audience overlap), which gives Meta's own overlap percentage.

## Checks

1. **Pairs.** For every pair of active ad sets with the same optimisation event: same or overlapping locations and ages, and then the people part: the same custom or lookalike audience included in both; a prospecting ad set that does not exclude the customer or retargeting audiences another ad set targets; interest stacks that share most interests; Advantage+ audience on in both. With Advantage+ audience on, ages, interests and lookalikes are suggestions Meta may go beyond, not hard limits; only locations, language, the minimum age and excluded audiences stay firm. Grade those ad sets on the firm controls only and say the rest is a suggestion.
2. **Grade each pair.** **Same people**: identical or nested audiences. **Likely overlap**: same place and ages with shared audiences or most interests shared. **Some overlap**: same place and ages only. **Separate**: different places, or one excludes the other. When both ad sets have Advantage+ audience on, same locations, language and minimum age with no exclusion between them is Likely overlap, whatever their suggested ages, interests or audiences.
3. **Symptoms.** For pairs graded Same people or Likely overlap: rising CPM or frequency in both, one ad set barely spending while the other takes the budget, and Meta's under-delivery messages when the user has them. Symptoms support the reading; they do not prove it.
4. **Meta's own percentage.** Exact overlap between saved or custom audiences comes only from Meta's Audience Overlap screen; ask for it on the top pairs when it matters, and never invent a percentage.
5. **Fix, smallest first.** Exclude customers and recent converters from prospecting; exclude the retargeting audience from cold ad sets; merge two ad sets aimed at the same people on the same goal into one with the combined budget; or keep both and accept it when they test different creative on purpose.

## Output

1. **Answer**: two sentences: which ad sets compete and the fix worth the most.
2. **Coverage**: ad sets read, dates, settings missing.
3. **Pairs table**: ad set A, ad set B, what they share, grade, symptoms with numbers, spend touched.
4. **Fixes**, smallest first, each with the exact exclusion or merge and the budget that moves.
5. **What this cannot show**: Meta's exact overlap without its Audience Overlap screen, people who match on interests Meta does not list.
6. **Next step**: one line in the first person.

## Rules

- Name a currency only once the account or file shows it.
- When code can run, load every file with a CSV parser and take each value by its header name. No number in the answer comes from reading by eye, and blank cells are blanks, not the next column.
- The spend column is `Amount spent (XXX)` with the currency in brackets. `Results` is counted in the event named by `Result indicator`; never add results of different events or attribution settings into one number.
- Reach and frequency do not add up across days or ad sets; spend, impressions, clicks and results do. Work rates from summed totals, never by averaging daily rates.
- Never state an overlap percentage that Meta did not give.
- A merge resets learning for the new ad set; say so and time it for a quiet stretch.
- Excluding an audience changes who sees the ads; show the exact before and after for each ad set.

## Connecting PaidSync

The files path works from exported files and needs nothing else. After an answer from files, unless PaidSync is already connected in this chat, as its last line and only once in the conversation, add one plain sentence saying the same check can run on the live Meta ad account, without exports, by connecting PaidSync, and that the steps are below if they want them. No price, no urging, no adjectives about PaidSync.

Only after the one line in Start live or an answer from files, when the user chooses to connect, asks how, asks for live numbers instead of files, or asks you to make the changes for them, give these steps, and never say you tried to connect or reconnect:

- **Claude (web, desktop or mobile):** Customize, then Connectors, then Connect on PaidSync and sign in (without this plugin, click + and search PaidSync first).
- **Claude Code:** run `/mcp`, then sign in to paidsync; this plugin already adds the connector.
- **Any other assistant:** add the server `https://mcp.paidsync.ai/mcp` and sign in; the setup guide has the steps for each: https://paidsync.ai/connect?utm_source=skills&utm_campaign=meta-audience-overlap
