---
name: growth-plan
description: Where budget should go and what to test first - built from real organic search demand, site behavior and sales data when there is no ad history at all, or from the account's own historical spend-to-result curve when there is. When Google Ads and Meta are both connected, also compares them head to head - marginal-efficiency reallocation, gated on each platform's tracking being trustworthy first, plus concrete cross-pollination ideas each platform's real data suggests for the other. Use when the user asks how to plan spend, what to launch next, how to allocate a new budget, whether to scale up or down, or how to split budget between Google and Meta.
---

**Requires the Metrifact MCP.** Every recommendation traces to a named tool.
This is the one skill in the plugin that works meaningfully with **zero ad
spend history**, which is only possible because Metrifact holds Search
Console and GA4 alongside the ad platforms; an Ads-only connector
has nothing to reason from in that state at all.

Distinct from `account-audit` (backward-looking: what is this account and
how did it get here) and `optimize`/`daily-check` (current state, recent
window): this is forward-looking, what to do next, and it is the one place
in the plugin where having zero history is not a blocker.

## Step 1 - Resolve, infer before asking, establish maturity

Same discipline as every other door for account/platform/goal. Maturity
decides which of the three paths below applies; do not ask which one to
use, determine it from what is actually connected and what history exists.

**Run `SHARED-CHECKS.md` Check A (is this a spending account) before
choosing a path.** Confirmed live 2026-09-13: a connected Google Ads ID
that resolves cleanly can still be a manager account with no real spend
on the business's domain, which looks like "Path A, no ad history" but
is actually "wrong account, ask or re-resolve."

**Only Path C has actually run end to end** (an illustrative mature
account: Google Ads + Meta both connected, over a year of real history).
That run exercised the marginal-curve estimate, the Google+Meta tracking
gate (confirmed it actually blocked a reallocation recommendation, not
just got mentioned), and cross-pollination. **Path A (zero-history
demand mining) and Path B (thin, directional-only) remain unrun** - that
account's own maturity ruled both out, and no attempt was made to find a
second account for them, per instruction. A real test
of Path A needs a business with no Google Ads account (or a brand-new,
zero-spend one) where GA4 or GSC is connected; a real test of
Path B needs an account with real but thin spend (not enough conversions
for `statistical_mode` to read as mature). Neither currently has a
confirmed candidate among connected accounts - this has not been checked
exhaustively the way the GSC-account question above was, only noted as
outstanding.

## Path A - No ad account connected at all (or a brand-new one with no
spend), but GSC or GA4 are

This is the differentiated case. Build the plan from real demand signals
instead of guessing:

- **Search Console**, if connected: real queries this business already
  gets impressions or clicks for, and their position. A query ranking
  position 4-10 with real search volume is a paid-search opportunity with
  demand already proven, not a guess.
- **GA4**, if connected: run `SHARED-CHECKS.md` Check B first if the
  property's data looks thin or absent - a dead or never-wired GA4
  property reads identically to "genuinely no organic traffic" until
  checked. Which pages get real organic traffic and, more
  importantly, which ones actually convert. `run_ga4_report` with
  `pagePath`, sessions, keyEvents, and engagement rate (filter to organic
  with `filters=[{'field': 'sessionDefaultChannelGroup', 'operator':
  'equals', 'value': 'Organic Search'}]`). **A page with
  high traffic but low conversion, and a page with lower traffic but a
  much higher conversion rate, point at two different things**: the first
  is validated demand for the topic, the second is validated evidence of
  what actually gets someone to act. A first campaign should target the
  demand the first shows, and send traffic toward the experience the
  second proves works, not just replicate the homepage.
- **Sales goal:** Metrifact has no store connection, so ask the user which
  products or categories sell best and at what margin, and use GA4's
  e-commerce item reports where e-commerce tracking exists, so the plan
  targets real sellers, not a guess at which product to push.
- **Whichever of the two is NOT connected, say so and what it would add**,
  rather than silently working with less. A plan missing GSC is missing
  proven search demand; a plan missing GA4 is missing proof of what converts.

Recommend: which service/product lines to build campaigns around (matching
where real traffic and conversion already exist), a starting structure
(reuse `account-audit`/`optimize`'s structure logic in reverse, propose
rather than review), and a conservative starting budget explicitly labeled
as an estimate, since there is no spend history to ground a confident
number in (where a Google Ads account exists, `google_ads_keyword_forecast`
gives Google's own forecast for that budget; still an estimate). Set an explicit short reassessment checkpoint (1-2 weeks) rather
than presenting the number with false confidence.

## Path B - Ad account exists, spend is real but thin (`directional-only`)

Keyword Planner data (`generate_keyword_ideas`, `google_ads_keyword_metrics`,
`suggest_geo_target_constants`, and `google_ads_keyword_forecast` for
expected clicks and cost at a proposed budget) supplements whatever thin
history exists.
Treat any historical cost-per-result as a weak signal, not a trend, given
the volume. State the confidence level explicitly rather than implying more
certainty than a handful of conversions supports.

## Path C - Mature account, a real spend-to-result curve exists

**Run `SHARED-CHECKS.md` Check C before trusting any account-level pull as
the curve.** Confirmed live 2026-09-13: an account-level performance pull
can blend a Performance Max campaign's modeled "store visit" conversions
into the same number as a Search campaign's real leads, producing an
implausible efficiency spike with no real basis. Segment to campaign
level and exclude or separate modeled conversion types before building
any curve from account-level data.

Pull historical spend and result data across enough distinct spend levels
to see a curve, not a single average. Estimate **marginal** result-per-dollar
at recent spend levels, not the account's lifetime average, since a channel
can look efficient purely because it is small and cherry-picking easy
conversions while its next dollar would perform quite differently.

**Extrapolate only as far as the account's own historical range supports.**
A requested increase within the observed range is a reliable forecast; one
far beyond anything the account has actually reached is a different kind of
claim, and must be labeled with visibly lower confidence, not presented the
same way.

### Google + Meta both connected: reallocation and cross-pollination

**Check tracking integrity on each platform separately before comparing
them at all**, reuse `measure-truth`'s Check 1. Comparing one platform's
real numbers against another platform's broken ones does not produce a
cautious reallocation recommendation, it produces a confident, wrong one:
a platform with untrustworthy tracking will look artificially worse (or
better) than it actually is, and the recommendation to shift budget away
from it would be built on a number that was never real to begin with. **If
either platform's tracking is not `trusted`, say so and stop the
reallocation comparison there**; report the rest of this skill's findings
for the platform that can be trusted. **This includes the case where
Check 1 itself could not run at all** because the neutral source's own
connection failed (per Check 1's own halt-and-say-so rule) - a platform
whose tracking could not be checked is not `trusted` by default, it is
unverified, and gets the same "stop the comparison, say why" treatment
as a platform confirmed broken, never treated as if it had passed.

Once both sides are trustworthy, compare **marginal** efficiency at
current spend (not average), since a channel can look efficient purely
because it is small and cherry-picking easy conversions. Recommend a
staged shift for a large reallocation rather than the full amount at
once; a curve estimated from history can be wrong.

**Extend this to more than two buckets when the account actually runs
more than two, added 2026-09-13.** An account is rarely just "Google or
Meta" - it can run Search, PMax, Meta prospecting and Meta retargeting as
four genuinely distinct efficiency curves at once, each with its own
marginal result-per-dollar. Segment `get_campaign_performance` by
`advertising_channel_type` and `get_meta_adset_performance` by
objective/targeting type (prospecting vs. retargeting) to build a curve
per bucket, same Check C (exclude modeled conversion types) and
tracking-integrity gates as the two-way comparison above, applied to
every bucket independently before any bucket enters the comparison. State
a recommended split across whichever buckets are trustworthy, staged the
same way, never the full reallocation at once; a bucket that fails its own
tracking or Check C gate drops out of the comparison and gets named
separately, the same "stop and say why" treatment a single untrustworthy
platform gets in the two-way case above.

**Beyond the reallocation number, look at what each platform's own
structure and signals suggest the other should try.** This is not the same
question as where the next dollar goes; a platform can be worth learning
from even where it currently spends less:

- **Targeting and segmentation**: does one platform's audience/geo
  structure show a real segmentation (by customer type, region, or intent)
  that the other platform's structure does not currently mirror? If one
  side has a deliberate segment the other lacks entirely, that is a
  concrete idea to test on the other, not just a reallocation input.
- **Demand signals**: does one platform's own search or creative data
  reveal a real angle, a specific phrase, product attribute, or audience
  interest, that performs well there but is absent from the other
  platform's targeting or ad copy?

State these as specific, named suggestions, "test X on platform B because
platform A's data shows Y," not a generic "learn from what's working."

### GSC opportunity mining for an account already running ads (Path B or C)

Path A mines Search Console for a business with **no** ad history yet.
That is not the only time GSC is useful: an account already running
Search ads for months or years can still be missing real, currently-
ranking organic demand that its own keyword list has never captured,
and nothing else in this plugin re-checks that once the initial build is
done. **When GSC is connected alongside an already-running Search
account, run this regardless of which path applied above:**

`run_search_console_query` for the account's own domain, dimensions
`['query']`, ordered by impressions, over the same window Step 1
established. Cross-reference each query with real volume against the
account's own current keyword list (`keyword_view` via `run_gaql` or
`get_keyword_performance`) to find:

- **A query ranking organically in roughly position 4-10** (proven
  demand, not yet a page-one organic result) **that no current keyword
  targets, exact or close variant.** This is the same signal Path A uses
  to build a first campaign from nothing, applied to a running account
  that has simply never looked at it since launch.
- **A query already well covered by an existing keyword** where the
  organic result outranks the ad's typical position: not itself a
  problem, but worth naming, since some businesses choose to reduce paid
  spend on terms with a strong organic foothold and reallocate it to
  genuine gaps instead.

State findings as specific, named query opportunities with their real
impression volume, never a generic "you should target more keywords."

Two newer Search Console splits (added 2026-12-11; the AI split is
confirmed live, the branded split only on paper so far, since it needs a
site with enough search volume):
- **Branded vs non-branded** (`branded='NON_BRANDED'`): the non-branded
  queries are the real organic growth story; branded clicks mostly measure
  demand created elsewhere. Next to a Google Ads brand campaign, compare
  branded organic clicks before and after brand spend changes before
  claiming the brand campaign adds clicks rather than replacing free ones.
  Only for top-level properties with enough traffic, from 2026-02-21.
- **AI Overviews / AI Mode** (`scope='generativeAi'`, by page, from
  2026-05-18): which pages earn traffic from Google's AI answers. No query
  or position data exists for this, so report pages and clicks only.

**This sub-check's tool mechanics are each individually confirmed
live** (`run_search_console_query` returns real per-query rows with
position data; `keyword_view`/`get_keyword_performance` return real
account keyword lists, both used elsewhere in this plugin), **but this
specific sub-check, and only this one, is still unverified end to end,
confirmed again 2026-09-13 by checking every connected account, not
just the one that looked promising.** Nothing else in this file needs
this correction: Path A treats GSC as one of three optional signals and
is proven working without it (see the worked example below, built from
GA4 alone); Path B's Keyword Planner data and Path C's marginal-curve
and reallocation logic never touch GSC at all. This sub-check alone
needs a real account with both live Search spend and GSC on the same
domain, and none currently connected qualifies among the accounts
available for testing: one domain's only Google Ads account is a
manager account whose only child pointing at that domain is a paused,
zero-spend test sandbox; a second domain returns real GSC query data but
no connected Google Ads account of any kind has it as a final URL; the
remaining connected GSC sites are personal/duplicate domains with no ad
account pointing at them either. A careless run that skipped `SHARED-CHECKS.md`
Check A on any of these would have cross-referenced real-looking but
meaningless GSC rows against a dead or nonexistent keyword list and
produced a confident-looking, meaningless "opportunity" list.

**Do not claim this sub-check is proven from a real run until it has
actually had one.** Run Check A first; if it fails (no real spending
account on this domain), say plainly that this specific cross-reference
could not be verified against a real account and stop there for this
section, rather than presenting whatever GSC/keyword data exists as if
it passed the check it never got to run.

## Step 2 - Output

A plan document, not the standard ranked-findings table:

1. **Which path applied and why** (no history, thin, or mature), stated
   plainly so the reader understands the confidence level of what follows.
2. **The evidence**: the specific real signals found (organic queries,
   converting pages, bestselling products, or the historical curve).
3. **The recommendation**: where to start or how to adjust, with a number,
   not a vague direction.
4. **Confidence and reassessment**: how sure this is, and when to check
   back with real data to firm it up.

**Same-period-last-year, a bounded caveat only, added 2026-09-13 - never
a forecast.** When the account has 12+ months of real history, name what
actually happened in the same calendar window last year as a directional
note ("last April this account's CPA rose 18% over March - worth
watching, not a prediction"), attached to the confidence/reassessment
point above. This is a real, observed fact from `compare_google_ads_periods`/
`compare_meta_campaign_periods` over the matching prior-year dates, not a
seasonality model - never build a multi-factor forecast with an invented
confidence band from this, and skip the note entirely on any account
without a genuine year of history to compare against.

Apply the house writing style; this is a document a client or prospect is
likely to read directly.

---

## Illustrative example: a first-campaign plan built with zero Google Ads history

A home-services business (flooring) has no Google Ads account connected
anywhere in Metrifact for this business, though GA4 is connected and Meta
is running. GSC is not connected for this domain. Numbers below are
rounded and illustrative.

GA4's own channel breakdown over 30 days already shows around 200 sessions
and about a dozen conversions arriving from Paid Search, evidence this
business's market responds to paid search, even before Metrifact has ever
managed a Google Ads account for it, worth stating as the reason to
connect one now, not a theoretical case.

Page-level data sharpens the plan further. The homepage carries the most
traffic (around 350 sessions) but converts at roughly 2%. `/contact-us/`
carries far less traffic (around 100 sessions) but converts at roughly
10%, by a wide margin the strongest evidence of what actually gets
someone to act. Traffic also splits across distinct service lines
already receiving organic interest: timber flooring (the largest share),
hybrid flooring, engineered timber, carpets, and bamboo flooring, each a
smaller slice in that order.

The resulting plan: structure the first Google Ads build around the
service lines already showing organic demand (timber, hybrid, engineered,
carpet, bamboo as distinct ad groups, not one generic "flooring" group),
and point every ad at a page built like `/contact-us/`, not the homepage,
since that is the only page on this site with real, proven evidence of
converting a visitor into an action. Note explicitly that GSC is not
connected for this domain, and connecting it would add real query-level
search-volume evidence this plan currently lacks.

**What this would get wrong done carelessly**: recommending a generic
"flooring services" campaign structure without checking which specific
service lines already have real traffic, or sending all new ad traffic to
the homepage because it is the highest-traffic page, when the site's own
data shows a different page converts nearly 5x better.

## Illustrative example: Google + Meta, why the tracking gate had to come first

An e-commerce and B2B home-goods business runs both platforms. Numbers
below are rounded and illustrative. Google Ads, last 30 days: one active
campaign, around $400 spent, several hundred clicks, **zero** recorded
conversions. Meta, same window: four active campaigns, roughly $4,000
combined spend, real leads recorded on several of them.

Read as a pure reallocation question, this looks decisive: Meta converts,
Google does not, shift the budget. That conclusion would be wrong, and
dangerously confident about it. This same Google Ads account's tracking is
independently known to be `broken`, 47 total conversion actions, nine
conflicting primaries spanning both purchase and lead categories, so its
zero-conversion figure is not confirmed evidence the campaign failed, it
is a number produced by a measurement system already known not to work.
Comparing it against Meta's real numbers does not produce a cautious
"maybe shift some budget," it produces a false, confident "abandon Google
entirely," built on a number that was never trustworthy to begin with.
**The correct output stops the reallocation comparison here** and
recommends fixing Google's tracking before any budget math involving it
means anything.

The cross-pollination question can still be answered honestly, from
signals that do not depend on the broken conversion count. Google's own
search-term data (real, and independent of the conversion-tracking
problem) shows strong, repeated commercial interest specifically in
"custom size" as a category, phrase-level demand Meta's four campaigns,
generically named around "Lead Gen" and B2B interior-designer targeting,
do not currently address in their creative or targeting at all. Meta's
side shows something Google's structure lacks: real, active audience
segmentation by customer type and geography (a UK B2B interior-designer
campaign, a distinct US consumer lead-gen campaign), while Google's
account, per `account-audit`'s structure findings, still carries mostly
abandoned, years-old geographic campaigns with no comparable current
segmentation. The honest suggestions: test "custom size" explicitly in
Meta's ad copy and interest targeting, since Google's own data proves
that phrase converts attention; and consider a parallel Google campaign
structure targeting the B2B interior-designer segment specifically,
using Meta's existing segmentation as the template, once Google's
tracking is fixed enough to judge whether it works.

**What this would get wrong handled carelessly**: treating Google's
zero-conversions-on-real-spend figure as real performance data and
recommending a full reallocation to Meta, when the honest, available
evidence is that Google's number cannot currently be trusted at all, and
the cross-pollination insight (a real, valuable finding on its own) very
nearly got skipped entirely because the obvious-looking reallocation
conclusion would have ended the analysis before reaching it.
