---
name: daily-check
description: The morning check. Finds anything that actually needs a human today across one client or every client - broken tracking, disapproved ads, delivery that stopped, spend anomalies, pacing drift, out-of-stock products still being advertised. Use when the user asks "anything on fire", "morning check", "how are my accounts", "did anything break", or wants a fast health pass before the day starts.
---

**Requires the Metrifact MCP.** Every check below reads live account data. There
is no version of this that works from a pasted report.

**Token budget: ~8k per client.** Use the pre-aggregated comparison tools rather
than pulling two periods and diffing them yourself. `compare_google_ads_periods`
and `compare_meta_campaign_periods` return the delta already computed, which is
both cheaper and more accurate than the model doing arithmetic on raw rows.

## The job

Answer one question: **is there anything I need to deal with today?**

A quiet day gets a quiet answer. This skill must not manufacture a finding to
look useful. "Nothing needs you today" is a valid and valuable output, and an
agency that gets a fake alert every morning stops reading the alerts.

## Step 1 - Resolve the client, every run

Most users are on claude.ai, ChatGPT or a mobile client with no way to save a
file or a note between messages, so this never assumes a saved profile
exists anywhere. Resolve what is needed directly, each time - **except**
that if this environment happens to have a persistent filesystem (Rule 3's
optional cache), check `clients/<slug>.md` first and use its platform map
directly, re-verifying anything past its own staleness window rather than
trusting it blindly, before falling back to the full by-name resolution
below. Write or refresh the file afterward when a filesystem is available,
regardless of whether the cache was used this run.

1. **Accounts.** `list_accounts` / `list_meta_ad_accounts` (and GA4/GSC
   if relevant) - find what is connected. If not named and only one
   business is connected, use it, no need to ask. Ask only when genuinely
   more than one could be meant and nothing in the conversation already
   settled it; never guess a cross-business join. Confirm currency with
   `get_account_currency`. Never ask which platform, use whichever are
   connected for the resolved business.
2. **The real conversion goal, checked before asked.** Check the platform's
   own stated objective first: Meta's campaign `objective` field
   (`get_meta_campaign_details`, e.g. `OUTCOME_LEADS`/`OUTCOME_SALES`), or
   for Google, `advertising_channel_type` (Shopping/PMax with a merchant
   feed signals sales) and `bidding_strategy_type` (`TARGET_ROAS`/
   `MAXIMIZE_CONVERSION_VALUE` signals sales). Cross-check against
   `get_conversion_actions`/connected pixel categories. If they agree,
   proceed. **Several actions all marked primary is not automatically an
   ask-trigger on its own, confirmed live 2026-09-13**: if every primary
   action shares the same category (e.g. all `PHONE_CALL_LEAD`/
   `SUBMIT_LEAD_FORM`, all pointing at the same real goal through
   different tracking mechanisms), proceed on that goal rather than
   asking, since there is no real ambiguity to resolve. Ask when several
   primary actions span genuinely **different** categories (e.g. a mix of
   `PURCHASE` and `SUBMIT_LEAD_FORM` both marked primary at once), they
   conflict outright, or nothing signals a goal at all, since every CPA
   below depends on the answer.
3. **Statistical mode.** ~30 conversions/month from a 90-day
   `get_account_performance` pull is the line: below it, use
   `directional-only` logic per Step 2, never standard deviations. Run
   `SHARED-CHECKS.md` Check C on this pull first - a modeled conversion
   type (a PMax store visit, a call-duration estimate) blended into the
   account-level total could push a genuinely thin account over the
   ~30 line on a number that was never real, misclassifying it as
   `mature` when it isn't.
4. **do-not-touch and known targets**, if the user has already stated them
   earlier in this conversation, reuse them. If not and one is needed for a
   specific finding, ask then, don't front-load a questionnaire before
   doing any real work.

If the user asked about all clients, repeat this per client, staying inside
the budget above by using account-level calls only, and drill into one client
only when something is actually flagged.

## Step 2 - Establish what "normal" is for THIS account

Use the `statistical_mode` determined in Step 1, because it decides which
method is valid.

**`mature`**: pull daily performance for the trailing 14-30 days by default
(`get_account_performance`, `get_meta_campaign_performance` with a date
dimension). **If the user named a specific period or date range** ("check
last week," "how was September"), use exactly that instead of the default,
and say which window the check actually covers in the output. Compute the
account's own day-to-day standard deviation for spend, cost-per-result, CTR
and conversion rate.

**`directional-only`** (thin history, under ~30 conversions a month): **do not
use standard deviations.** At five conversions a month a CPA that swings from
158 to 1,994 is normal noise, and flagging it trains the user to ignore you.
Instead use absolute materiality:

- spend stopped entirely when the profile says it should be running
- a primary conversion action with zero fires over a window where the account
  spent a meaningful amount
- an ad disapproved or policy-limited
- a budget or status change in the change log nobody explained
- month-to-date spend tracking far from the monthly budget

All of those are real events, not statistical inferences, so they hold at any
volume.

## Step 3 - Account for intermittent delivery before calling anything a drop

Check whether the account actually ran. Many accounts spend on a minority of
days: paused over weekends, between campaigns, or when a client pauses for
cashflow. One illustrative client, for example, spent on 17 of the last 90 days.

A naive week-over-week comparison against a dark week reports a catastrophic
collapse that never happened. **Before reporting any decline, confirm both
periods had comparable active days.** If they did not, say that instead: the
account was dark for N days, which explains the difference.

### Illustrative example

A lead-gen account, week over week (rounded, illustrative numbers):

| | Prior week | Last week |
|---|---|---|
| Spend | $1,400 | $5,600 (+300%) |
| Clicks | 20 | 80 |
| Conversions | 3 | 3 |
| Apparent cost per lead | $467 | $1,867 |

The change log also showed a bid ceiling change two days into the second
period. Every signal points at "the bid change caused a CPA blowout", and a
tool that stopped here would raise an urgent alert and recommend reverting.

It would be wrong. The prior week had **one** active day; the second week had
**four**. Per active day, spend was about $1,400 either way. Effectively identical. Nothing about daily spend changed at all.

What IS true, stated at the right strength: four times the spend produced the
same two conversions, so conversions per active day fell. With two conversions
per period and the account in `directional-only` mode, that is worth watching
and not worth a causal claim. The honest output names the bid ceiling change as
a thing that happened, flags the conversion-per-day pattern as something to
check in `optimize`, and explicitly says the headline spend increase is active
days rather than a problem.

The lesson generalises: **check active days before interpreting any delta, and
check the change log before assigning a cause.** The comparison tools hand you
a number; they do not hand you the reason, and the first plausible reason is
often not the real one.

## Step 4 - Run the checks

In order of how often they matter:

**Tracking stopped.** Via `get_conversion_actions`, any primary action with no
fires in the recent window while spend continued. This outranks everything else
because it silently invalidates every other number, including the ones in this
report.

**This check is Google-Ads-native and has no reach beyond it.**
`get_conversion_actions` reads Google's own primary-conversion-action
inventory; a Meta-only client has no equivalent mechanism for this
check to run against at all, not a version of it that returns clean.
**State this plainly rather than letting the client fall through to
"nothing flagged."** A GA4-connected client whose token has expired
(confirmed live, real and not rare: an account can show `connected` in
a stored profile while its actual OAuth grant is dead) is the same
class of gap, just on the GA4 side rather than the tracking-action
side - if a check this skill would normally run cannot run for a
structural or connection reason, name exactly which one and why, never
silence. A client this happened to is not "fine," it is "not checked,"
and the two must never look the same in the output.

**A different failure mode, same output risk: a GA4 call can succeed and
still be measuring nothing real.** Run `SHARED-CHECKS.md` Check B before
reading a near-zero or empty GA4 result as a genuine finding - property
age, historical trend, and last-nonzero date tell a dead or never-wired
property apart from one that is simply quiet, which a single clean
`run_ga4_report` response cannot.

**Delivery stopped.** A campaign that spent yesterday and nothing today, or an
account at zero spend with enabled campaigns. Usually a budget exhausted, a
billing failure, or a disapproval.

**Delivery that never started is a different finding, not this one.** A
connected platform showing zero activity in the default window is not
automatically "stopped" - it may never have really run. Extend the
window to 90 days before concluding anything (confirmed live: a
connected Meta account with zero campaign data at 30 days was still
zero at 90). If it is still zero at 90 days, this is not a delivery
alert, nothing stopped that was ever going - it is a dormant, connected,
unused channel, a coverage-gap note (per `portfolio`'s Step 3 tier 3)
worth surfacing once, not an urgent finding and not silence either.

**Disapprovals and policy limits.** GAQL on `ad_group_ad.policy_summary`
(`approval_status`, `policy_topic_entries`); Meta ad `effective_status`. Exclude
anything deliberately paused by cross-checking `google_ads_get_change_logs` /
`get_meta_activities`. Reporting a campaign someone paused on purpose as a
problem is how a tool loses credibility.

**Spend or efficiency anomaly.** Method per Step 2. Always paired with a cause
check: does a budget change, status change or conversion-action change in the
change log line up in time? A flagged number with a named cause is useful; a
flagged number alone is homework.

**Attach a real dollar figure to the anomaly itself, added 2026-09-13:
this output has always claimed to rank "by what costs the most to
ignore," but the actual mechanism was a fixed category-priority list,
not a computed number - this closes that gap using data already
pulled above, no new tool needed.** Excess spend = actual spend minus
what the account's own recent baseline would predict for this many
active days; lost-result value = (baseline conversion rate x actual
clicks/impressions) minus actual conversions, times the account's own
average value per result where one exists. Use this number as the
tie-breaker within and across Step 5's priority tiers below, not to
override tracking-integrity always ranking first - a real dollar figure
on a "worth knowing" item can be large enough that it belongs in
"needs you today" instead, which the fixed category order alone would
never surface.

**Pacing drift.** Month-to-date spend against the profile's `monthly_budget`,
projected to month-end at the current active-day rate. Flag only material drift,
and if there is no budget in the profile, say it is missing rather than inventing
a target.

**Out-of-stock products still spending.** E-commerce only. Metrifact has no
store or inventory connection, so ask the user for any products they know are
out of stock and cross-check them against currently-advertised products
(`shopping_performance_view` or catalog ads). An out-of-stock product genuinely
cannot convert, so spend on it is a hard stop. Never claim an inventory check
ran when it did not.

## Step 5 - Output

Short, scannable, ordered by what costs the most to ignore: tracking
integrity always first regardless of dollar figure, since it invalidates
every other number; below that, the dollar figure computed in Step 4's
spend/efficiency check breaks ties within and across tiers, not just
category order alone.

```
[Client] - [date]

Needs you today:
⚠ [Finding, with the number and the likely cause if one was found]
⚠ [Second, if real]

Worth knowing:
· [Lower-priority observation, only if genuine]

Nothing else flagged. [Accounts checked, period covered.]
```

For multiple clients, lead with the count: "3 of 12 clients need you this
morning", then only those three, then a single line naming the nine that are fine.

**Rules for the output:**

- Every finding names the specific campaign, ad or product, never "some
  campaigns".
- Every finding carries a number, in the account's own currency. Confirm it
  with `get_account_currency` and never assume USD.
- Where the cause is identifiable, state it with the timestamp from the change
  log rather than making the user go hunting.
- Offer the fix through the preview flow where one is clear (a budget revert, a
  pause), never applied directly, and never touching anything on the profile's
  `do_not_touch` list.
- If nothing is wrong, say exactly that in one line. Do not pad.
- **"Nothing wrong" and "could not check" are never the same sentence.**
  If the tracking-stopped check had no Google Ads account to run
  against, or a GA4 property needed for a check turned out to need
  reconnecting, say that specifically instead of folding the client
  into a clean verdict. This applies even when everything that *could*
  run came back clean - a partially-checked account is not a fully
  fine one.

**Caveat line:** name the window checked, and flag any account where the baseline
was too thin or delivery too intermittent for the anomaly check to mean much.
Better to say "this account runs 5 leads a month so I am only reporting hard
events, not trends" than to imply statistical confidence that does not exist.
