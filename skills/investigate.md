---
name: investigate
description: Answer "why did this happen" for one specific symptom - a CPA spike, conversions that stopped, a traffic drop, zero conversions despite clicks, a CTR collapse. Use when the user names a specific change they noticed and wants the cause, not a general account review. For a scheduled health pass see daily-check; for a full account audit see account-audit.
---

**Requires the Metrifact MCP.** Every step below reads live data. This is a
diagnosis, so a guessed cause is worse than no answer: state what the data
shows and stop there if it does not fully explain the symptom.

**Token budget: ~10k.** Start at account or campaign level with the
pre-aggregated comparison tools (`compare_google_ads_periods`,
`compare_meta_campaign_periods`), then drill into row-level data only inside
whatever segment the comparison already pointed at.

## The job

The user noticed one thing changed and wants to know why. Not "how is the
account doing" (`daily-check`), not "what should I fix" (`optimize`), one
symptom, traced to a cause, or an honest "cannot be determined from this data."

## Step 0 - Resolve the client, note the goal type

Most users have no way to persist anything between messages, so resolve this
directly rather than expecting a saved profile, and infer before asking.

If the account is not named and only one is connected, use it; ask only if
genuinely more than one business could be meant. Never ask which platform,
use whatever is connected for the resolved business.

For the goal: check the platform's own stated objective first, Meta's
campaign `objective` field (`get_meta_campaign_details`), or Google's
`advertising_channel_type`/`bidding_strategy_type`, cross-checked against
`get_conversion_actions`/connected pixel categories (sales, leads, calls,
bookings, traffic/awareness, subscription, per the categories in Step 2
below). If they agree, proceed. Only ask if they conflict or nothing signals
a goal at all. A 90-day performance pull sets the statistical mode: under
~30 conversions a month, treat this as `directional-only`, see below.
Run `SHARED-CHECKS.md` Check C on this pull first - a modeled conversion
type (a PMax store visit, a call-duration estimate) blended into the
account-level total could push a thin account over the ~30 line on a
number that was never real.
Everything after this branches on the goal, because **the same symptom
means a different thing depending on what the account is trying to do.**

While resolving, check tracking health (`get_conversion_actions` again, for
stale or conflicting primaries): if it looks `broken` or `suspect`, say so
before anything else. Half of what looks like a performance investigation is
actually a tracking investigation, and the two get confused constantly.

If the account is `directional-only`, small-number swings are expected. Say
what threshold of change would even be meaningful at this volume before
declaring anything a real shift.

## Step 1 - Confirm the symptom actually happened, at the right grain

Before explaining anything, verify it. If the user named a period ("last
week," "since the 3rd"), compute the exact two date ranges that means and
pull the comparison for exactly those. If they did not name one at all
("why is my CPA high," no period mentioned), default to trailing 7 days
versus the prior 7, and say that default was used. Either way, pass
explicit computed dates to `compare_google_ads_periods` /
`compare_meta_campaign_periods`, since neither tool infers "last week" on
its own.

**Check active days on both sides first**, always, regardless of goal type. An
account that ran 1 day in period A and 4 days in period B will show a huge
spend delta that has nothing to do with performance. See `daily-check`'s worked
example for a real case where this alone was the entire "cause."

If the symptom does not actually hold once active days are accounted for, say
that plainly and stop. That is a complete, correct answer.

## Step 2 - Branch by goal type

The account's goal decides which conversion signal matters and what "the
funnel broke" looks like. Do not run a generic conversion-rate check; run the
one that matches what this account is actually trying to do.

### Sales (`PURCHASE`/`STORE_SALE` primary)

- Is a purchase action still firing? `get_conversion_actions`. If the primary
  purchase action shows zero fires while clicks continued, that is the
  investigation, not a campaign problem.
- Ask the user whether the store actually took orders in this period (their own
  store admin), and compare against GA4's purchase events (`run_ga4_report`). A
  platform reporting zero purchases while the store took real orders is a
  tracking break, not lost sales.
- Product-level: did a specific product's page break, go out of stock, or
  change price sharply enough to kill conversion rate?
- Check for **duplicate or conflicting purchase actions**, see Step 3. This is
  extremely common on e-commerce accounts that migrated analytics platforms.

### Leads / calls / bookings

- Which specific action(s) count per the profile's `conversion_definition`,
  never assume. The profile recorded this deliberately because these accounts
  often carry several primaries.
- Form-based: did `form_submit` or the equivalent GA4 event stop firing
  (`get_ga4_metadata`, `run_ga4_report`), separate from whether Ads still
  shows a conversion? Run `SHARED-CHECKS.md` Check B before concluding a
  GA4 event "stopped firing" - a property can decay to zero gradually
  over months, a different, more specific finding than one that simply
  never fires.
- Call-based: a call-tracking number change, a business-hours mismatch (calls
  outside hours do not convert to a booking even if the ad served), or a
  duplicate call action inflating or masking the real count.

### Traffic / awareness (no conversion action, or none primary)

There is no CPA to investigate. The symptom must be read on delivery and
engagement instead: CPM, reach, frequency (Meta), and GA4 engaged-session rate
for the traffic this campaign sent. A CPM spike with flat reach usually means
increased competition in the auction, not something broken on the
advertiser's side.

### Subscription / trial

- Trial starts and trial-to-paid are two different funnels. A "conversions
  dropped" complaint about trial starts is a different investigation than one
  about the paid conversion rate later in the funnel, and conflating them
  produces the wrong fix.

## Step 3 - The checks that apply regardless of goal

Run these for every investigation, in this order, because each one can fully
explain the symptom on its own and is cheaper to rule out than a performance
theory:

1. **Change log.** `google_ads_get_change_logs` / `get_meta_activities` for the
   exact window. A budget, bid, status, targeting or asset change that lines up
   in time is very often the entire answer. Name the change, who made it, and
   the timestamp, do not make the user go find it themselves. When GA4 is
   connected, also check `get_ga4_annotations` for the window: notes like
   "site redesign" or "tracking changed" are often the whole answer for a
   traffic or conversion drop (confirmed live 2026-12-11; Google adds its
   own notes there too, e.g. reporting changes).
2. **Tracking integrity.** `get_conversion_actions`. Was a primary action
   added, removed, or did its status change? Are there multiple primaries in
   conflicting categories (a PURCHASE action and a SUBMIT_LEAD_FORM action both
   primary on the same account is a real, common misconfiguration, not a
   performance signal at all).
3. **Delivery constraints.** Disapprovals or policy limits
   (`ad_group_ad.policy_summary`), a budget cap being hit, an audience too
   small to deliver.
4. **Auction pressure.** `search_top_impression_share` / impression share
   trend, if available. A CTR or CPC shift with impression share falling
   often means a competitor entered, which is real but not fixable by editing
   the account.
5. **Creative fatigue (Meta), a named check now, not a fallback phrase,
   confirmed live 2026-09-13.** `get_meta_adset_performance` for two
   non-overlapping windows (this week vs. last, or reuse `creative-refresh`'s
   own method directly rather than re-deriving it): frequency rising together
   with CTR falling or CPM rising, sustained, judged against this account's
   own history, never a fixed number. This used to only be reachable as an
   unstructured mention after the working theory below; it is real, cheap,
   and common enough on Meta symptoms to check explicitly, in order, before
   falling through to a shrug.
6. **Search-term drift (Google Search), when the account runs Search with
   broad or phrase match.** `get_search_term_performance` for the window: did
   a genuinely different, lower-intent query mix start matching an existing
   keyword (a broad-match keyword catching irrelevant traffic it did not
   before)? Compare the term list against the same window last period if the
   symptom is a CTR or conversion-rate drop specifically, not a pure volume
   change. If the campaign is Performance Max or Shopping, use
   `get_campaign_search_terms` instead (the Search-only report has no PMax
   rows), plus `get_search_term_insights` for the themes Google hides at term
   level. If a Search campaign has AI Max on, `get_ai_max_report` with
   `report='match_sources'` shows whether the drift came from AI Max's
   expansion rather than the account's own keywords.

Only after these six are ruled out does "the campaign genuinely got worse at
converting" become the working theory, and even then it needs a specific
mechanism beyond what Steps 5-6 above already check for (audience saturation,
landing page regression), not just a shrug.

## Step 4 - Output

This is a diagnosis, not a ranked list. Write it as a short causal narrative:

**What happened:** the symptom, confirmed, in numbers.

**Why:** the mechanism, backed by the specific evidence found in Steps 1-3. If
more than one contributing factor exists, rank by how much of the change it
explains, not just a list of things that also happened to be true.

**What this is not:** name what was ruled out and why, briefly. This is what
makes the diagnosis trustworthy rather than a guess that happened to fit.

**What to do:** the specific fix for the actual cause. A tracking break gets a
tracking fix, not a bid recommendation.

**Caveat:** if the evidence does not fully explain the symptom, say exactly
that: "spend and clicks are unchanged, conversions still stopped, and nothing
in the tools checked here explains why" is a complete and honest answer, and
better than inventing a plausible-sounding cause.

---

## Illustrative example 1: zero conversions despite real clicks, goal tracking is broken, not the campaign

An e-commerce blinds account (rounded, illustrative numbers): 30 days,
around 4,400 impressions, 460 clicks, roughly $370 spend, CTR 10-100% on
individual terms, **zero conversions across the entire period.**

Read naively, this looks like a targeting or landing page failure. The
`get_conversion_actions` pull tells a different story: the account carries
**several conversion actions**, the large majority `REMOVED` or `HIDDEN` (leftover
from a Universal Analytics to GA4 migration), and among the ones still
`ENABLED` and marked primary simultaneously are:

- `Order placed` (WEBPAGE, PURCHASE)
- `Purchase with Value` (WEBPAGE, PURCHASE)
- `GA4 (web) purchase_Sample` (PURCHASE)
- `GA4 (web) purchase` (PURCHASE)
- `Trade Form Submission` (SUBMIT_LEAD_FORM)
- `Submit lead form - Contact Us` (SUBMIT_LEAD_FORM)
- `Lead form - Submit` (SUBMIT_LEAD_FORM)
- `Phone call` (PHONE_CALL_LEAD)
- `Calls from ads` (PHONE_CALL_LEAD)

Nine actions, primary, spanning both PURCHASE and lead categories on what is a
single-goal e-commerce business. That is not a suspect state, it is `broken`
per Step 0's tracking check: with this many conflicting primaries firing (or
not firing) in an unknown mix, "0 conversions" cannot be trusted as
a statement about the campaign at all. It might mean nobody bought. It might
mean somebody bought and the specific action Ads happens to be summing did not
fire. There is no way to tell from Ads reporting alone.

**What this investigation would NOT do:** recommend pausing the campaign,
rewriting the ads, or negativing the search terms, which, note, are highly
relevant ("custom blinds", "made to measure blinds"), exactly the query a blinds business
wants. The search terms are not the problem. The click-through rates are not
the problem. The honest output is: fix the conversion action set to one clear
primary per real goal before this account's "0 conversions" means anything,
and the campaign itself cannot be judged until that is done.

## Illustrative example 2: apparent CPA spike, actually fewer active days that week

Covered in full in `daily-check`, a lead-gen account showed a large spend
increase with conversions flat and a bid change in the log at the right time, which pointed
at a clean causal story. It was wrong: one active day versus four explained
the entire spend delta, and per-day spend was unchanged. Referenced here
because it is the same Step 1 discipline (confirm the symptom before
explaining it) applied to a different goal type.
