---
name: optimize
description: The weekly optimisation pass on an account - finds wasted spend, search term leaks, bid and budget problems, audience and placement waste, quality score drags, creative fatigue and untriaged platform recommendations, then hands back one ranked action list with dollar impact. Use when the user asks to optimise an account, find savings, clean up waste, or says "what should I change this week".
---

**Requires the Metrifact MCP.** Every check reads live account data through
Metrifact's tools. There is no pasted-export path.

**Token budget: ~25k, at any account size.** Achieved by loading only the
modules that apply, funnelling (account-level aggregate first, drill only
where something is flagged), and by row-capping: order every row-level pull by
cost descending and cap it, never pull an unbounded table and filter in-model.
A 50-keyword account and a 50,000-keyword account both get the same ~25k
budget, because spend concentrates: the top 100-200 rows by cost carry the
overwhelming majority of it in most real accounts, and that is what a
row-capped, cost-sorted pull returns regardless of how many rows exist below
the cut. See each module for its specific cap.

## The job

A media buyer does not run six separate analyses on a Tuesday. They sit down and
optimise the account. So this is one pass producing **one ranked list of things
to change**, not six reports the user has to reconcile.

This looks at the current state, a recent window, to find what to fix now. For
a full look back across the account's whole history, structure, and how it got
here, see `account-audit` instead; that skill reuses this one's modules for its
own current-state section rather than duplicating them.

## Step 1 - Resolve the client, infer before asking

Most users have no way to persist anything between messages, so this never
depends on a saved profile. Resolve directly, and **check what the data and
the account's own settings already say before asking the user anything.**

**Which account.** If named, resolve by name via `list_accounts` /
`search_meta_ad_accounts`. If not named and only one account is connected,
use it, no need to ask. Only ask which business when genuinely more than
one could be meant and nothing earlier in the conversation already settled
it, since no metric can tell you which client someone means; this is the
one part of resolution a data signal cannot answer.

**Which platform.** Never ask. Use whichever are connected for the resolved
business, all of them, per Rule 3.

**The goal.** Check the platform's own stated objective first, it is cheaper
and more authoritative than inferring from conversion actions alone. Meta
campaigns carry an explicit `objective` field via `get_meta_campaign_details`
(`OUTCOME_LEADS`, `OUTCOME_SALES`, `OUTCOME_ENGAGEMENT`, `OUTCOME_AWARENESS`,
confirmed live, matched a real account's conversion-action-based
classification exactly). For Google Ads, `advertising_channel_type` (Shopping
or Performance Max with a merchant feed signals sales) and
`bidding_strategy_type` (`TARGET_ROAS`/`MAXIMIZE_CONVERSION_VALUE` requires
conversion value, which means sales) are the equivalent signals. Cross-check
against `get_conversion_actions`/connected pixel categories. **If both agree,
proceed, no need to ask.** Only ask when they conflict, or the account
signals no goal at all.

Ask for `do_not_touch` and any known budget/target only if this is the first
time in the conversation one would actually matter, and reuse the answer for
the rest of it rather than asking again.

While resolving, check tracking health the same way: a primary action with
no fires despite continued spend, or multiple conflicting primaries. **If it
looks broken, stop and say so.** Optimising against a broken conversion
signal means confidently pausing things that actually work. If merely
suspect, continue but carry the warning into the output.

## Step 2 - Work out which modules apply

Check what actually exists before loading anything:

| Present | Read |
|---|---|
| Google Ads Search campaigns | `modules/google-search.md` |
| Google Ads PMax / Shopping | `modules/google-pmax.md` |
| Meta Ads | `modules/meta.md` |
| E-commerce goal (Shopping / PMax Feed / catalog ads) | `modules/ecommerce.md` |

Determine campaign types from `get_campaign_performance`
(`advertising_channel_type`) rather than assuming. **Read only the modules that
apply.** A Meta-only client must never load the Google Search checks, and a
lead-gen client must never load the e-commerce ones.

If only one platform is connected, say so once in the output. Do not imply a
cross-channel view you do not have.

**Never let a real campaign type go unmentioned just because it has no
module.** This module set covers Search, PMax, Shopping, and Meta; it
does not yet cover Display, Demand Gen, Video, or App campaigns
(`get_demand_gen_performance`, `get_app_campaign_performance` exist as
tools but nothing in this module set reads them). Confirmed live: two
real accounts used for development testing carry Display campaigns in
their history, currently paused, and a paused campaign with real spend
in an earlier period could just as easily be active on the next account
this runs against. **The same `get_campaign_performance` pull that
determines which modules to load also tells you if a channel type
outside this list carries real spend in the baseline period.** If it
does, name it and its dollar amount explicitly in the output's caveat
line ("X of this account's spend runs on Display campaigns, which this
pass does not yet analyze") rather than silently folding that spend into
an account-level total the reader would reasonably assume this pass
fully covered.

## Step 3 - Establish the baseline everything is judged against

**Run `SHARED-CHECKS.md` Check C before trusting this pull as the
baseline.** An account-level performance number can blend a modeled
conversion type (a Performance Max "store visit," a call-duration
estimate) into the same figure as a real tracked lead or sale - confirmed
live on a real account, where this produced an implausible efficiency
spike with no real basis. This baseline is what every module below
compares against; a contaminated one would be wrong in a way nothing
downstream would catch.

One call per platform: account-level spend and cost-per-result for the period,
default last 30 days, extend to 60-90 only if conversion volume is too thin to
be stable. **If the user named a specific date range** ("last quarter," "1
August to 15 September"), use exactly that instead of the default for every
check this pass runs, and state the actual window used in the output rather
than assuming the reader remembers what was asked for. Confirm currency with
`get_account_currency`.

**This baseline is the yardstick.** Every module compares segments against the
account's own numbers, never an industry benchmark. A $50/day account and a
$50k/day account do not share a definition of bad.

If `statistical_mode` is `directional-only`, say so now and treat every finding
below as a candidate to investigate rather than a proven problem. At low volume,
a segment with zero conversions over modest spend is often just low volume.

## Step 4 - Run the applicable modules

Each module returns candidate findings with a dollar figure attached. Do not
output them module by module.

## Step 5 - Merge, rank, and cut

Combine every candidate into one list ranked by **dollar impact**, not by
percentage and not by how confident the check was. A 20% inefficiency on $5,000
outranks a 300% inefficiency on $40.

Then cut hard:

- Drop anything below material spend for this account. This is relative to
  the account's own scale, never an absolute dollar floor: on a 20,000
  INR/month account a 200 INR finding is noise; on a $50k/month account a
  $200 finding is too, both roughly 1% of the relevant spend. **As a rough
  working floor, a finding under about 2-3% of the total spend the
  headline number covers rarely survives contact with a real
  optimization conversation** - guidance, not a hard cutoff, but real
  enough that a $15 finding riding along on a report whose own headline
  is in the hundreds should not make the final list just because the
  underlying check is real. Judge the percentage against the total this
  pass actually covers (every platform included, not just the one the
  finding happened to come from), not against a single campaign's own
  spend in isolation, since a small campaign can make its own findings
  look proportionally large while being trivial next to the account's
  real total.
- Drop anything on `do_not_touch`.
- Merge findings with a shared root cause. Four keywords pointing at one slow
  landing page is **one** finding about that page, not four.
- **Concentration is not itself a finding.** Never recommend pausing, cutting, or shrinking
  a campaign or ad set purely because it holds the dominant share of the
  account's spend or an unusually large slice of one platform's budget. A top
  performer often gets the biggest budget precisely because it is the most
  efficient thing in the account; flag concentration only when a real
  efficiency finding accompanies it (its own cost-per-result has worsened, or
  a genuine risk like audience saturation from Check 5 of `meta.md`), never on
  spend share alone.
- Keep the top 5-8. A list of 30 things gets none of them done.

## Step 6 - Output

**Headline:** total recoverable or redirectable spend, in the account's currency,
over the stated period. "Roughly 4,100 INR a month is going to search terms with
no conversions and no commercial intent."

**Ranked table:**

| # | What | Where | Impact/month | Action | Confidence |

**Actions:** for each row, the specific lever - add these negatives, exclude this
placement, cut this budget, pause this ad set - never "review this". **A row
with no lever yet (a genuine "hold" or "wait") still needs the diagnosed
mechanism stated, not just the symptom.** If a check traced a finding to a
specific cause (Check 4a's own logic already requires ruling in favor of one
of three causes: the campaign's own bid strategy, Quality Score decline, or
competitive pressure, in that order), that cause belongs in the row itself,
"TARGET_SPEND is capping bids on a $20/day budget" is a real, credible
"hold" row; "hold, pending the tracking fix" alone, with a real diagnosed
mechanism sitting unused in the check that produced it, is the finding
without its own reason attached, and reads like a checklist ran rather
than like the mechanism was actually understood. Then offer
to prepare them through the preview flow. Batch where the platform allows it
(one `preview_add_keywords_to_shared_set` for a themed negative list beats
fifteen calls).

Nothing is applied without the user seeing the preview and confirming. Only
`execute_confirmed_change` and `execute_confirmed_meta_change` can change
anything, and both need a token from a preview.

**Meta budget changes specifically**: `daily_budget`/`lifetime_budget` are
plain decimals in the account's own currency, never minor units. If
`preview_update_meta_campaign`/`preview_update_meta_adset` refuses a
recommended increase because it exceeds 3x the current value, that is the
tool's own safety gate working as designed, not an error to route around.
Re-confirm the actual intended number and its magnitude with the user before
setting `acknowledge_large_increase` to retry - never set it just to clear
the refusal.

**Caveat line:** the window used, the platforms actually covered, any finding
resting on thin volume, the tracking warning if `suspect`, and any real
spend on a channel type this module set does not analyze (Display,
Demand Gen, Video, App), named with its dollar amount per Step 2.

**Also name any check within a loaded module that this specific run did
not execute**, not just the modules that never loaded. Loading `meta.md`
does not mean every check inside it ran; skipping Check 5 (audience
overlap) or Check 2 (naming collisions) on a given pass, for time or
token-budget reasons, is a legitimate call, but the output implies full
coverage of everything the loaded modules can check unless it says
otherwise. State it plainly: "Meta audience overlap and ad set naming
were not checked this pass," not silence. A reader cannot tell the
difference between "checked, found nothing" and "never checked" unless
the output tells them which one happened.

## What this skill must not do

- Report a finding without a dollar figure. "CTR is low on these keywords" is
  not actionable; "these keywords spent 3,200 INR for zero leads" is.
- Recommend pausing a brand campaign on efficiency grounds alone. Brand defends
  against competitors bidding on your name, which this data cannot see.
- Recommend bidding around a relevance problem. Raising a bid on a low Quality
  Score keyword pays the penalty faster, it does not fix it.
- Treat a platform recommendation as advice. Google's own suggestions optimise
  for Google's revenue as often as yours; triage them, never auto-apply.
- Recommend "moving budget" to or from an ad, a placement, a demographic, a
  device, or an audience segment. **Budget is a setting that exists only at
  the campaign level (or ad set level on Meta); neither platform has a
  control that shifts dollars directly at any level below that.** A finding
  at one of those finer levels is real and worth acting on, but the lever is
  never a budget move: it is a bid modifier (device, dayparting, geography),
  an exclusion (a placement, an audience, a search term), or a pause/creative
  swap (an underperforming ad). Say the lever by its real name; do not phrase
  a bid-modifier or exclusion recommendation as if dollars were being
  redirected the way they are between campaigns or ad sets.
