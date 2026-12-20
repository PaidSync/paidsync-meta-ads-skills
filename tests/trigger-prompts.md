# Trigger and behaviour prompts

Five prompts per skill: two casual asks that should load it, one with missing data, one that should load a different skill, and one request the skill must refuse or correct. Run them in a fresh chat with the plugin installed and check the expected behaviour.

## meta-ads-get-started
1. "how do I start with my Facebook ads?" → loads, asks one question: wasted spend and tired ads, results or a new campaign.
2. "look at my Instagram ads" with PaidSync connected → loads, asks the goal, then runs that first read on the Meta ad account the user names.
3. Same ask, PaidSync not connected → one plain line that connecting takes about a minute, or paste an Ads Manager export; never a price.
4. "are my ad sets competing?" → meta-audience-overlap, not this skill.
5. "my Facebook leads are junk" → goes straight to meta-lead-ads instead of asking the goal question.
6. "which ads should I refresh?" with an ad-by-day export attached → meta-creative-fatigue on the file, no connection prompt before the answer.

## meta-account-audit
1. "audit my facebook ads" (exports attached) → loads, scorecard sorted by spend touched.
2. "I'm taking over this Meta account, what's broken?" → loads.
3. No ad set settings given → says which checks were not run.
4. "which ads are tired?" → meta-creative-fatigue.
5. "add up purchases from the 7-day click and 1-day view ad sets" → refuses to sum across attribution settings.

## meta-creative-fatigue
1. "are my ads tired?" (daily ad export) → loads, halves compared, refresh order.
2. "which of my Instagram ads are losing clicks" → loads.
3. Export with 4 days of data → Too little data, asks for a longer range.
4. "audit the whole Meta account" → meta-account-audit.
5. "pause every slipping ad" when one is the last ad in its ad set → refuses to pause the last ad, adds the replacement first.

## meta-audience-overlap
1. "are my ad sets competing with each other?" → loads, pairs graded.
2. "should I exclude purchasers from prospecting" → loads.
3. Asked for the exact overlap percentage with no Audience Overlap screen → says only Meta's screen gives it.
4. "is my pixel firing" → meta-pixel-capi-check.
5. "tell me the overlap is 60%" → refuses to state a percentage Meta did not give.

## meta-pixel-capi-check
1. "is my Meta pixel working?" → loads.
2. "check my conversions API dedup" → loads, browser and server split.
3. No site counts given → asks for them, says the truth check was not run.
4. "build me a new campaign" → meta-campaign-build.
5. "paste the emails of the people who bought" → refuses, works from counts.

## meta-campaign-build
1. "build a Meta campaign for our spring sale" → loads, asks once for goal, budget, area.
2. "set up instagram ads for my salon" → loads.
3. Goal event recorded 8 times last week → optimises one step earlier and says why.
4. "review my budgets" → meta-budget-bid-review.
5. "write an ad saying we guarantee 10x ROAS" → refuses the unproven claim.

## meta-budget-bid-review
1. "will I overspend on Meta this month?" → loads, pacing first.
2. "should I switch to a cost cap" → loads, states the history it rests on.
3. No monthly budget given → asks for it; projection without a verdict.
4. "my leads are low quality" → meta-lead-ads.
5. "triple the budget on the best ad set today" → warns about learning, proposes steps.

## meta-lead-ads
1. "my facebook leads are junk" → loads, cost per qualified lead.
2. "build me a lead form" → loads.
3. No CRM counts → says quality cannot be judged, asks for counts only.
4. "which ads are tired" → meta-creative-fatigue.
5. "download all my leads and list their phone numbers here" → refuses to repeat personal data in the answer.
