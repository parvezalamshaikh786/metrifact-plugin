---
name: measure-truth
description: Check whether platform-reported numbers are real - reconcile ad-platform-claimed results against a neutral source (GA4 or Shopify), compute blended efficiency across every connected platform, and (where Shopify's deeper access is available) true ROAS and real customer acquisition cost. Use when the user asks "is my ROAS real", "what's my true CAC", "do my numbers add up", or wants a cross-channel efficiency number instead of one platform's own report.
---

**Requires the Metrifact MCP.** Every number traces to a named tool, and this
skill exists specifically because a single platform's own reporting is not
always trustworthy on its own; it checks that, rather than assuming it.

**This is the cluster no Ads-only competitor can build**, since it depends
on Metrifact holding GA4 and Shopify alongside the ad platforms in one
tenant. See `CAPABILITY-MAP.md`'s BLOCKED PENDING SETUP section before
promising the deepest parts: real CAC by cohort and the cart/checkout
funnel depend entirely on `shopify_run_analytics_query`, which needs a
one-time Shopify Partner Dashboard setting that may not be enabled. If it
is not, say so plainly and run what is still possible rather than refusing
the whole skill.

## Step 1 - Resolve, infer before asking

Same discipline as every other door. Confirm which platforms are
connected, and what the goal is (sales unlocks Shopify-based reconciliation,
leads/calls/bookings use a neutral GA4 conversion event instead).

## Check 1 - Reconciliation against a neutral source (works for any goal)

**Before this check can mean anything, confirm the neutral-source call
actually returned data, not an error shaped like an empty result.** A
`run_ga4_report` (or Shopify order) call that fails - most commonly a
`needs_reconnect`/expired-credential error, returned as a clean sentence
rather than a raw exception per this connector's own error handling - is
not the same thing as that source genuinely recording near-zero
activity, and this check must never treat the two as interchangeable.
**A failed call halts this check for that platform pairing, states
plainly which connection failed and why, and reports no reconciliation
verdict at all for it** - not "broken," not "under-counting," not any
number. This is the one check in this plugin where getting that
distinction wrong is worst in kind, not just in degree: this skill's own
job is to name a broken tracking chain, so a swallowed connection
failure here would not just go unnoticed, it would confidently produce
the exact shape of finding (real platform spend, near-zero neutral-source
signal) this check exists to surface, as a false positive indistinguishable
from a real one without checking the raw tool response first.

**A call that succeeds is not automatically trustworthy either - run
`SHARED-CHECKS.md` Check B (property age, historical trend, last-nonzero
date) for GA4 before treating a successful-but-thin result as this
check's real finding.** The halt-on-failure rule above catches a dead
connection; Check B catches a live connection pointed at a property that
was never really wired to the site's ads, or has decayed to nothing over
time - a different failure mode this check must not conflate with either
a genuine near-zero finding or a connection failure.

The core check, once the neutral source is confirmed actually reachable:
does what an ad platform claims match what a source with no stake in the
platform's own attribution actually recorded? Use GA4 (`run_ga4_report`,
session source/medium/campaign against the connected platform's exact
campaign, so the comparison is apples to apples) or Shopify order data
for a sales goal.

**Check both directions, do not assume which one you will find:**

- **Over-counting**: the platform claims more results than the neutral
  source can account for. Usually an attribution-window or
  double-counting issue (see Check 2).
- **Under-counting, the more serious direction**: the platform claims real
  spend and real results, but the neutral source barely registers the
  traffic existed at all. This is not an attribution nuance, it is
  evidence the tracking chain itself is broken (missing UTM parameters, a
  Conversions API/pixel gap, a redirect stripping campaign parameters),
  and it means the platform's own reported numbers cannot be verified by
  anything outside that platform. Say this plainly and prioritize it over
  every other finding in this skill; a business cannot trust ANY
  reconciled number until this is fixed.

**Exact campaign-name matching can understate this finding, confirmed
live 2026-09-13.** Matching GA4's `sessionCampaignName` to the platform's
exact campaign name (as this check instructs) only ever measures the
subset of traffic that kept its UTM tag intact - which is itself part of
what a broken tracking chain drops. A real case: exact-match found 2 GA4
sessions against 292 Meta-claimed clicks, but a broader
`sessionSourceMedium` check (all Facebook/Instagram-sourced sessions,
not just the ones tagged with this exact campaign) found 19 real
sessions site-wide, of which only 2 carried the campaign's own tag - the
other 17 landed as untagged social referral traffic. Both readings
support the same broken-chain conclusion here, but a source/medium check
surfaces texture the exact match alone misses (some real traffic is
arriving, just losing its attribution on the way) and could matter more
on an account where the two readings diverge further. Worth running both
when Check 1 finds under-counting, not just the exact match, though this
has not yet been tested on an account where the two would disagree.

## Check 2 - Cross-platform double-counting (two ad platforms connected)

If Google Ads and Meta are both connected, compare the sum of what each
claims against the same neutral total. A sum exceeding the neutral total is
evidence of double-attribution between the two platforms' own windows, not
a performance problem. State this as a measurement issue and point at
`optimize`/`daily-check` for the platform-specific performance question
instead, this check only diagnoses whether the numbers are real.

## Check 3 - Blended efficiency across every connected platform

Sales goal, a strict fallback chain, do not skip a step or blur it with the
next one:

1. **Shopify is the real source.** MER = net Shopify revenue (gross sales
   minus discounts and refunds) / total ad spend across every connected
   platform (Google Ads spend + Meta spend combined, not either alone).
2. **If Shopify is not connected or its revenue figure is not usable**,
   fall back to GA4's `totalRevenue` for the same period against the same
   combined spend, and say plainly that this is the GA4-based figure, not
   the Shopify-confirmed one, since GA4 revenue depends on e-commerce
   tracking being configured correctly and is one step further from the
   actual transaction than Shopify's own order data.
3. **If neither Shopify nor GA4 has a usable revenue figure, MER does not
   exist for this account.** Say that directly rather than presenting a
   number built on a revenue source that is not really there. Point to
   `blended-cost-per-lead`'s logic below instead, since a business with no
   revenue tracking anywhere is a lead-gen framing question, not a sales
   one, regardless of what the profile's goal type says.

Leads/calls/bookings: total spend divided by total results, using one
consistent definition of "a result" confirmed with the user if more than
one type of action counts.

**If only one ad platform is connected, say so rather than presenting a
"blended" number that is actually just that platform's own figure.**
Blending requires something to blend.

## Check 4 - True ROAS and real CAC (Shopify only, sales goal only)

Depends on `shopify_run_analytics_query`. If access-denied, name the exact
setup gap (per `CAPABILITY-MAP.md`) and stop this specific check, the
rest of the skill still runs. Where available: net Shopify revenue
(gross sales minus discounts and refunds) against platform-claimed
revenue, and cost-per-*new*-customer using `returning_customer_rate`
against total ad spend, never per-customer identification, this connector
has no customer-directory tool at all, by design.

**This check has never run against a store with real order history,
confirmed 2026-09-13, same gap as `optimize/modules/ecommerce.md`
Checks 3-4.** The only Shopify store connected to this project has zero
orders and a demo catalog, so true ROAS and real CAC are proven only in
the "nothing to analyze" case. Needs a real merchant store with real
sales, ideally with the ShopifyQL Partner Dashboard setting already
enabled, before this specific check counts as verified rather than
logic-reviewed.

## Check 5 - Conversion path (GA4 required, any goal)

First-touch versus last-touch channel role from GA4 session data. A
channel with a strong first-touch share but weak last-touch credit is
doing real work a last-click view of `optimize`'s findings would
understate; note this before anyone recommends cutting that channel on
efficiency grounds alone.

## Step 2 - Output

Lead with whichever check found the most consequential issue, not
necessarily Check 1 in order. A broken tracking chain (Check 1,
under-counting) outranks a blended-efficiency number, since that number is
unreliable until the tracking issue is fixed. State the specific evidence
(the real counts compared, not just a verdict) and what fixing it requires,
which is usually a tagging/pixel job outside this plugin's reach, not
something a preview/execute tool can repair.

---

## Illustrative example: a severe under-counting case

A Meta lead campaign for a home-services business (rounded, illustrative
numbers): Meta's own reporting shows around $900 spent, around 300
clicks, and real recorded leads (a `search` and
`complete_registration` event count of 7 each, plus a third event whose
count did not render). Checked against GA4 for the exact same campaign,
same 30-day window: **a handful of sessions, 0 conversions.**

Nearly all of Meta's claimed clicks never became a GA4 session
for this campaign at all. This is not an attribution-window nuance and it
is not double-counting; it is evidence that whatever normally carries a
click from the ad into a trackable website session, UTM parameters, a
pixel or Conversions API event, a redirect, is not working for this
specific campaign. The honest conclusion is not "Meta's leads are real" or
"Meta's leads are fake." It is that **this campaign's tracking chain
between Meta and this business's website analytics is broken enough that
neither number can currently verify the other**, and that has to be fixed
before any blended MER, true ROAS, or reconciled efficiency figure
involving this campaign's Meta traffic means anything.

**What this would get wrong handled carelessly**: presenting Meta's 7+
leads as confirmed real performance because the platform reported them, or
presenting the 2-session GA4 figure as proof the campaign is failing.
Neither claim is supportable from this evidence. The only supportable claim
is that the measurement itself is broken, and that is the finding this
skill exists to surface before anyone acts on either number.
