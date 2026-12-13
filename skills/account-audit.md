---
name: account-audit
description: A full one-time (or occasional) deep audit of an account - structure, tracking, historical trajectory across all available history, current waste and efficiency, governance risk, and SEO health (indexing, sitemaps, organic trend) when Search Console is connected. Use for a prospect pitch, taking over an unfamiliar account, an SEO/technical health check, or a periodic deep health check. Distinct from optimize (a weekly ranked action list on the current state) and report (a periodic narrative on an ongoing relationship) - this looks back across the account's whole life, not a recent window.
---

**Requires the Metrifact MCP.** Every finding traces to a named tool. For a
true no-access prospect (nothing connected yet beyond what the prospect has
shared), see Step 2, this audit's ad-platform sections do not apply and it
says so rather than inventing a structure it cannot see.

**Token budget: ~35k.** Larger than `optimize`'s because this deliberately
looks across the account's whole history, not a recent window, but still
row-capped per Rule 6: full campaign inventory (all statuses, not just
active) is typically a few dozen to a few hundred rows even in an old
account, and historical trend is pulled at monthly grain, not daily.

## The job

Answer: **what is this account, how did it get here, and what's the real
state of it**, not just what to fix this week. The output is a document
someone can read to understand an account they have never seen, whether
that is a prospect deciding to sign, a new team member taking it over, or
an owner who has not looked closely in a year.

## Step 1 - Resolve, infer before asking

Same discipline as every other door: if the business is not named and only
one is connected, use it; ask only when genuinely ambiguous. Never ask
which platform, use whatever is connected. For the goal, check the
platform's own stated objective (Meta's `objective` field, Google's
`advertising_channel_type`/`bidding_strategy_type`) before falling back to
`get_conversion_actions`/pixel categories, and only ask if they conflict or
neither exists.

**Date range for this skill defaults to all available history**, not a
recent window, because the whole point is the trajectory. If the user names
a specific range, use that instead and say so; otherwise pull as far back as
the data goes; up to 24 months at a monthly grain is normally enough to see
the real shape without pulling unbounded daily rows.

## Step 2 - Determine what kind of audit this actually is

Infer from what Step 1 found, do not ask which mode to run:

- **No ad account connected at all, but GSC/GA4 are** - this is a
  true prospect audit with no ad-platform access. Skip straight to
  describing organic demand and site behavior from what is connected (real
  search queries and positions from GSC, Step 6a's SEO health checks if
  GSC specifically is connected, and traffic, engagement and
  conversions from GA4) and say plainly that a structure,
  tracking, or waste audit needs the ad account itself, which is not yet
  shared.
- **Ad account connected but unfamiliar** (a takeover, or a first audit of
  a new client) - the full audit below applies in full.
- **Ad account connected and already known** (a periodic re-audit of an
  existing client) - the full audit still applies, but the historical
  trajectory in Step 4 is the section most worth leading with, since that
  is what a one-off review adds over the recurring `report`.

## Step 3 - Structure: the whole account, not just what is active

**Meta: start with `list_meta_campaigns`.** It gives every campaign by status
with counts, including ones with no spend, which the performance tools leave
out. Performance tools now read the whole account and print the total count
and spend; quote those totals, and do not treat the top rows as the account.

**Cap this pull, confirmed 2026-09-13 as a real gap: unlike every other
row-level pull in this plugin, this query previously had no `LIMIT` at
all.** An old agency account can carry hundreds of campaigns across years
of churn; this skill is specifically sold for "taking over an unfamiliar
account," which is exactly the account shape most likely to have exactly
that history. Get the true count first, cheaply, then pull details
ordered to surface what actually matters within a bounded row count:

```
SELECT COUNT(campaign.id) FROM campaign
```

then, capped and budget-sorted (budget outliers are exactly what Step 3
asks this pull to catch, and a wildly oversized paused campaign is worth
finding even at zero current spend):

```
SELECT campaign.name, campaign.status, campaign.advertising_channel_type,
       campaign.bidding_strategy_type, campaign_budget.amount_micros
FROM campaign
ORDER BY campaign_budget.amount_micros DESC
LIMIT 300
```

(Meta equivalent: campaigns across all `effective_status` values via the
account's campaign list, not filtered to active, same cap applied if the
account's campaign count is large.)

**If the true count from the first query exceeds the 300-row cap, that
gap is itself a finding, not a silent truncation.** State the real total
plainly ("this account has 640 campaigns across its history, of which
the 300 highest-budget are analyzed below") - a campaign count that large
is itself part of the account's story (a sign of significant churn, or
years of campaign-per-location/per-product structure), worth naming even
before looking at what any individual campaign contains.

Look for, and report as findings, not just background:

- **How much of the account's history is actually live.** An account with
  1 enabled campaign out of 20+ ever created is not unusual for an older
  account, but it is a fact worth stating plainly, since it reframes
  everything else: most of what exists here is not being judged by current
  performance at all.
- **Budget outliers.** A campaign, especially a paused or removed one, with
  a budget wildly disproportionate to everything else in the account (10x,
  50x, 100x) is worth flagging even if it is not currently spending,
  because it is either a real historical event worth understanding or a
  misconfiguration nobody caught.
- **Naming-convention archaeology.** A prefix or pattern appearing on a
  cluster of older campaigns but not newer ones (e.g. a shared symbol or
  abbreviation) usually marks a structural approach that was later
  abandoned, worth asking about rather than assuming.
- **Bid-strategy spread.** Manual CPC, Maximize Conversions, Target Spend
  and Target Impression Share all present across different campaigns in
  one account is not automatically wrong, but the currently-active
  campaign's strategy deserves scrutiny on its own: a lone surviving
  campaign running Target Spend (effectively maximize clicks) on an
  account whose goal is conversions is a mismatch worth naming directly.
- **Channel-type mix**: Search, Display, Video, Performance Max, Shopping
  all present is a sign of an account that has tried many approaches over
  time; note which ones are still live versus abandoned.
- **Network settings across the whole history, not just active
  campaigns.** `campaign.network_settings.target_search_network` (Search
  Partners) and `.target_content_network` (Display Expansion) via
  `run_gaql`, pulled for every Search campaign regardless of status, the
  same whole-account discipline as every other check in this step.
  **Confirmed live**: a real account's currently active Search campaigns
  both run with both settings off, while an older, now-paused campaign in
  the same account still carries both on, a real, dated artifact of an
  earlier create-time default this account was never revisited to
  correct. This is specifically a Step 3 concern, not `optimize`'s job:
  `optimize` only examines currently-active campaigns, so a paused
  campaign's stale setting would never surface there, but a re-enabled
  campaign or a client-run change to activate it later would carry that
  stale setting forward unnoticed unless this whole-history check named
  it first. Report which specific campaigns carry which setting and
  since when, if the change log shows a change date, rather than a
  single account-wide verdict.

## Step 4 - Historical trajectory, the full available window

**Run `SHARED-CHECKS.md` Check C before trusting an account-level monthly
pull as the trajectory.** The same account-wide aggregate this step
pulls can blend a modeled conversion type (a Performance Max "store
visit," a call-duration estimate) into the same number as a real tracked
result - confirmed live on a real account, producing an implausible
efficiency month with no real basis. Segment to campaign level and check
each campaign's conversion category before reading a spike or dip in the
account-level trajectory as real.

Monthly grain, not daily: GAQL `segments.month` grouped over an explicit
date range (**note**: GAQL's `DURING` operator does not accept a literal
like `LAST_12_MONTHS`, confirmed live, only specific keywords or an
explicit `BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'` range work beyond 30
days). Meta: `compare_meta_campaign_periods` repeated across wider windows,
or `run_meta_insights_query` with a monthly breakdown.

Read the shape, not just the latest number:

- **A sustained recent stretch of zero (or near-zero) conversions is a
  different, more urgent finding than one bad month**, and a 30-day
  default window used by other skills can miss it entirely if the zero
  stretch is longer than 30 days. State explicitly how many consecutive
  periods the pattern has held.
- **A spend spike that does not repeat** is worth explaining if possible
  (cross-reference against the structure findings in Step 3, a
  now-removed high-budget campaign active during that window is a
  plausible link) rather than left as an unexplained anomaly.
- **Whether a performance collapse coincides with, or follows, a spend
  spike** changes the story: a campaign that spent heavily and then was
  removed, after which conversions never recovered, suggests something
  broke around that event, not that demand simply dried up.

**Cross-referencing an anomaly against a change event only works within
the last ~29 days, confirmed live 2026-09-13.** Google Ads' change-history
API hard-caps at roughly 29 days of retrievable history regardless of the
window requested (`google_ads_get_change_logs`) - an anomaly further back
than that cannot be explained by a change event through this connector,
no matter how load-bearing Step 4's "cross-reference against structure"
instruction sounds. When the anomaly under investigation falls outside
that window, say so plainly ("no change event is retrievable this far
back, the connector's history only reaches to <date>") rather than
reporting "no cause found" as if the check ran cleanly and came back
empty - those are different findings, and only one of them means the
account is actually unexplained.

## Step 5 - Current state: reuse optimize's modules

For whatever is currently active, run the same checks `optimize` runs
(`google-search.md`, `meta.md`, `ecommerce.md` as applicable) to get the
deep-dive waste, quality, and efficiency findings. Do not re-derive this
logic, reuse it, and fold its output into this audit's current-state
section rather than presenting it as a second, separate report.

**Connect findings into a named consolidation candidate when they land
on the same campaigns, added 2026-09-13.** When `google-search.md`
Check 4's thin-conversion-history flag and Check 2's targeting/geo-overlap
finding land on the same two campaigns, this audit's whole-history view
is the right place to name the actual synthesis - "these two campaigns
target the same geography and neither has enough volume on its own to
judge; merging them would give one campaign enough signal to actually
learn from" - rather than leaving them as two separate line items the
reader has to connect themselves. This is a reading of checks already
run, not a new pull.

## Step 6 - Tracking, same check as every other door, reported in full here

Same logic as `daily-check`/`optimize`/`investigate`'s resolution step
(primary-action inventory, stale/conflicting/missing-value checks), but
here the full historical count of conversion actions (including `REMOVED`/
`HIDDEN`) is itself a governance finding worth stating, not just background
context: a large number of dead actions is a sign of at least one prior
analytics migration or platform change, useful context for whoever is about
to inherit this account.

## Step 6a - SEO health (whenever Search Console is connected)

Runs regardless of which mode Step 2 selected, including the no-ad-account
prospect case, since none of this depends on an ad platform at all. Three
real, previously-unused capabilities, each answering a question the
Performance report (`run_search_console_query`, used elsewhere in this
plugin) cannot:

**Sitemap health.** `list_search_console_sitemaps`. Flag any sitemap with
real errors or warnings, and separately flag one that has not been
re-read in a long time (months, not days) while the site is presumably
still being updated, since a stale "last downloaded" date usually means
Google stopped bothering to re-check it, often because an earlier fetch
failed. **Confirmed live**: a real connected domain's primary sitemap was
clean (0 errors, processed the previous day), while a second sitemap
(`/blog/sitemap.xml`) carried 1 error and 6 warnings and had not been
re-read in roughly two years, a real, concrete, actionable finding a
Performance-report-only view would never surface.

**Indexing status for the business's own real pages.** Pull the top pages
by impressions from `run_search_console_query` (capped at a reasonable
row count, the same cost-sorted discipline as every other check in this
plugin, ranked by impressions here since clicks can be zero on a page
still worth checking), then `batch_inspect_search_console_urls` on that
list (up to 100 at once). Flag any page carrying real impressions that
comes back **not indexed**, since that page's organic performance is
being measured by a report that still counts it, right up until Google
drops it entirely.

**A real discrepancy to know about, not over-interpret**: confirmed live,
a page with genuine impressions and clicks in the Performance report came
back `NEUTRAL - URL is unknown to Google, last crawl: never` from URL
Inspection, on the exact URL and a trailing-slash variant both. This
plugin does not have a confirmed explanation for that specific gap (a
delayed inspection cache and a URL-matching quirk between Google's
Performance and Inspection systems are both plausible). **Report the
discrepancy itself as the finding** ("this page shows real impressions
but Inspection cannot confirm it is indexed, worth checking directly in
Search Console"), rather than confidently asserting either system is
wrong.

**Referring URLs, a spam sanity check.** `inspect_url`/`gsc_inspect_url`
on a business's key pages returns a short list of referring URLs Google
has on record. **Confirmed live**: two of three referring URLs for a
real homepage were on domains with no plausible legitimate connection to
the business (a generic-looking news-aggregator path, an unrelated
short-domain redirect service). This is a directional signal, not a
confirmed negative-SEO diagnosis; name the specific referring domains
found and suggest a look, never assert an attack from this alone.

**Organic trend.** `compare_search_console_periods`, dimensions
`['page']` or `['query']`, over the same window Step 4 uses for the ad
side, so the two trends can be read side by side. End both periods at
least 3 days ago: Search Console's last 2-3 days are incomplete and read
as a false drop (the tool warns when a period ends inside that lag). Same materiality
discipline as everywhere else in this plugin: a domain with real organic
volume gets a real percentage-change finding; a domain as new or thin as
the one this was tested against (two pages have ever received any
impressions at all) gets an honest "too little organic history yet to
call a trend" instead of a manufactured one.

## Step 7 - Output

This is a document, not the standard ranked-findings table used by
`optimize`. Structure:

1. **One-paragraph summary**: what this account is, its current state, and
   the single most important thing to know before anything else (usually
   the tracking verdict if it is not `trusted`, since it undermines
   everything else in the audit).
2. **Structure**: what Step 3 found, framed as history and current reality,
   not a list of complaints.
3. **Historical trajectory**: the shape from Step 4, in plain language with
   the numbers behind it.
4. **Current state**: the findings from Step 5, same rigor as `optimize`
   but presented as this audit's own section.
5. **Tracking and governance**: Step 6, plus any structural risk from
   Step 3 worth carrying forward.
6. **SEO health**: Step 6a's findings, whenever Search Console is
   connected; omit the section entirely rather than saying "not
   applicable" when it is not.
7. **Recommendations, split into two lists**: quick wins (a week or less,
   low risk) and strategic fixes (need real time or a decision from the
   client). Never blend the two into one undifferentiated list.

Apply the house writing style throughout; this is often the single most
client-facing document this plugin produces.

---

## Illustrative example: a takeover audit

A Google Ads account for an e-commerce brand. Numbers below are rounded
and illustrative. 23 campaigns exist across the account's history; 1 is
currently enabled, 18 paused, 4 removed. The single active campaign runs
Target Spend bidding (effectively maximize clicks) at a modest daily
budget, on an account whose real goal, once the conversion action mess is
untangled, is purchases. Several paused campaigns carry a shared "**LP"
naming prefix not used on newer ones, marking an abandoned
landing-page-testing structure from earlier in the account's life. One
removed campaign carried a budget over 100 times larger than any other
campaign in the account.

The 12-month trajectory explains why that budget outlier matters. Spend
ran at a low, steady level with light but real conversions through
February. In March, spend jumped to roughly 10x baseline and conversions
rose with it, plausibly the outlier campaign's active window. From April,
spend stayed elevated for several more months while conversions
collapsed to **zero for four consecutive months running through the
audit date**, even as spend continued at an elevated level and clicks
kept arriving at a normal rate.

Combined with the tracking audit (Step 6: 47 conversion actions, most
`REMOVED`/`HIDDEN` from an old analytics migration, nine still `ENABLED`
and marked primary at once across both purchase and lead categories), the
honest one-paragraph summary is not "this campaign stopped converting in
March." It is: **something changed around the March spend spike, and
whether the resulting four-month zero-conversion stretch is a genuine
performance collapse or a continuation of tracking that was already
unreliable cannot be determined from Ads reporting alone, and untangling
that is the first job for whoever takes this account over, before any
optimization work has a trustworthy number to aim at.**

**What this would get wrong handled carelessly**: treating "0 conversions
this month" (what a 30-day default window shows) as the whole story, when
the real finding is a four-month pattern connected to a specific,
identifiable historical event. Or treating the tracking mess and the
performance collapse as two unrelated findings, when the honest audit
states plainly that one may well be causing the appearance of the other.

## Illustrative example: Step 6a, SEO health on a very new domain

A newly launched product's own marketing site, Search Console connected,
no meaningful organic history yet. Numbers below are rounded and
illustrative. This is itself a useful shape to show, since most new
clients start closer to this than to a mature site.

**Sitemaps**: two submitted. The primary sitemap-index was clean (0
errors, 0 warnings, re-read the previous day). A second sitemap
(`/blog/sitemap.xml`) carried a handful of errors and warnings, and
Google had not re-read it in roughly two years. Reported plainly as a
real, stale, broken sitemap still on file, worth a look regardless of
how little organic traffic the domain has today, since it will matter
more as the blog grows.

**Indexing**: the Performance report showed only a couple of pages had
ever received an impression: the homepage (a handful of clicks, a modest
number of impressions, a strong average position) and a landing page (no
clicks yet, a smaller number of impressions, an even stronger average
position). The homepage inspected clean: indexed, crawled as mobile,
canonical matches. The landing page returned the discrepancy this module
warns about directly: real impressions in the Performance report, but
URL Inspection returned "unknown to Google, never crawled" on both the
exact URL and its trailing-slash variant. Reported as exactly that, an
unresolved discrepancy worth checking directly in Search Console's own
UI, not asserted as a confirmed indexing failure.

**Referring URLs**: the homepage's own inspection listed a few referring
URLs; some were on domains with no plausible connection to the business
(a generic aggregator-style path, an unrelated redirect-style domain).
Named specifically and flagged as worth a look, not treated as a
confirmed attack.

**Organic trend**: comparing two consecutive 30-day windows, the domain
went from essentially no clicks or impressions to a small but real
number of both, growth in relative terms but far too little absolute
volume to call a trend. Reported at that strength, not inflated into a
headline.

**What this would get wrong handled carelessly**: presenting "0 to 1
click, +infinite% growth" as a meaningful organic-trend finding on a
domain this new, or treating the landing page's Performance-vs-Inspection
mismatch as confirmed proof the page is deindexed, when the honest
answer is that the two systems disagree and a direct check is warranted
before concluding either way.
