---
name: measure-truth
description: Check whether platform-reported numbers are real - reconcile what Google Ads and Meta claim against the store's actual Shopify or WooCommerce orders (or GA4 when no store is connected), and compute true ROAS and blended efficiency. Use when the user asks "is my ROAS real", "how many orders did the ads actually bring", "what's my true CAC", "do my numbers add up", or wants a cross-channel efficiency number instead of one platform's own report.
---

**Requires the Metrifact MCP.** Every number traces to a named tool, and this
skill exists specifically because a single platform's own reporting is not
always trustworthy on its own; it checks that, rather than assuming it.

**This is the cluster no Ads-only competitor can build**, since it depends
on Metrifact holding the ad platforms, GA4 and the store's own orders
(Shopify or WooCommerce) in one tenant.

## Step 1 - Resolve, infer before asking

Same discipline as every other door. Confirm which platforms are
connected, and what the goal is (sales reconciles against store orders,
leads/calls/bookings use a neutral GA4 conversion event instead).

**For a sales goal, find the store before pulling anything else.** Call
`list_shopify_stores` and `list_wordpress_sites` (a WordPress site has
orders only if it says WooCommerce). Match the store to the ad accounts by
domain or business name. An agency tenant holds many clients, and one
client's orders against another client's spend produces a clean-looking,
completely false ROAS; if the match is not obvious, ask.

Then pick the reference for sales, in this order, and name it in the output:

1. **The store's own orders**, when this business's store is connected.
2. **GA4 revenue**, when it is not. Label it GA4-based.
3. **A figure the user supplies.** Label it user-supplied.

GA4 is still needed with a store connected (sessions, tracking health,
Check 5). It is just no longer the source for how much was sold.

If the Shopify or WooCommerce tools are not in the tool list at all, say the
connector may need refreshing or the store connecting under Data Sources,
and run on GA4 meanwhile.

## Check 1 - Reconciliation against a neutral source (works for any goal)

**Before this check can mean anything, confirm the neutral-source call
actually returned data, not an error shaped like an empty result.** A
`run_ga4_report` call that fails - most commonly a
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

**Also read the notes under every GA4 table** (added 2026-12-11,
confirmed live). GA4 now says when it sampled the data, hid small rows behind
privacy thresholds, grouped rows into "(other)", or truncated recent dates.
Any of these makes GA4 a weaker neutral source for that number: say which
one applied, and shorten the date range or drop the demographic dimension
before reconciling. And run `get_ga4_tracking_setup` once: it lists GA4's
key events (and whether each counts once per session or every time) and
whether GA4 is linked to the Google Ads account at all. A GA4 key event
counted once per session against a Google Ads action counting every
conversion is a mismatch by definition, not under-reporting.

The core check, once the neutral source is confirmed actually reachable:
does what an ad platform claims match what a source with no stake in the
platform's own attribution actually recorded? Use GA4 (`run_ga4_report`,
session source/medium/campaign against the connected platform's exact
campaign, so the comparison is apples to apples).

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

**With a store connected, read GA4 against the orders before blaming the
ads.** Confirmed live: a WooCommerce store was taking orders every day while
GA4 recorded `totalRevenue` of 0 and almost no `ecommercePurchases`, with a
`purchase` key event configured. Orders in the store and no purchases in GA4
is a broken GA4 purchase event. Report it as that. It says nothing about
whether the campaigns sell, and every GA4-based revenue or ROAS figure for
the period is unusable.

## Check 2 - Cross-platform double-counting

If Google Ads and Meta are both connected, compare the sum of what each
claims against the same neutral total: with a store connected, the number
of purchases each claims against the number of orders the store took. A sum
exceeding the neutral total is evidence of double-attribution between the
two platforms' own windows, not a performance problem. Only purchase
conversions belong in this sum (see Check 4, step 2). State this as a measurement issue and point at
`optimize`/`daily-check` for the platform-specific performance question
instead, this check only diagnoses whether the numbers are real.

## Check 3 - Blended efficiency across every connected platform

Sales goal, a strict fallback chain, do not skip a step or blur it with the
next one:

1. **Store connected:** MER = the store's net revenue after refunds
   (`get_shopify_sales` or `get_woocommerce_sales`) / total ad spend across
   every connected platform (Google Ads spend + Meta spend combined, not
   either alone). Run the large-order check in Check 4, step 4, first.
2. **No store, GA4 has real revenue:** MER = GA4 `totalRevenue` / the same
   total spend, labelled GA4-based. If the user can supply their store's net
   revenue, use that instead and label it user-supplied.
3. **Neither, and the user supplies none: MER does not exist for this
   account.** Say that directly rather than presenting a number built on a
   revenue source that is not really there. Report blended cost per result
   instead (the leads/calls/bookings calculation below).

Leads/calls/bookings: total spend divided by total results, using one
consistent definition of "a result" confirmed with the user if more than
one type of action counts.

**If only one ad platform is connected, say so rather than presenting a
"blended" number that is actually just that platform's own figure.**
Blending requires something to blend.

**Meta's own incremental estimate.** `get_meta_incremental_conversions`
shows, per campaign, Meta's standard conversion count next to its estimate
of conversions the ads actually caused, with cost per incremental
conversion. A big gap (retargeting and brand-heavy campaigns usually show
the largest) means part of the reported result would likely have happened
anyway, which is exactly what this skill exists to surface. Label it as
Meta's model, not a lift test, and not live-tested yet. Note: the 7-day and
28-day view windows stopped returning data on 2026-01-12, so any report or
comparison built on them now shows nothing rather than an error.

## Check 4 - True ROAS and cost per order, from the store's own orders

Runs when Step 1 found this business's Shopify or WooCommerce store. Work
through the steps in order; each one exists because skipping it produces a
confident wrong number.

**1. Pull the same dates from both sides.** Ad spend and clicks for explicit
start and end dates (`run_gaql` with `segments.date BETWEEN`, and the Meta
equivalent), and `get_shopify_sales` or `get_woocommerce_sales` with
`breakdown: "source"` for those dates. End on the last complete day. Use at
least 28 days where volume is low.

- **Currency**: the store's and each ad account's must match. If they do
  not, say so and do not divide one by the other.
- **Time zone**: store days follow the store's setting, ad days follow the
  ad account's. The WooCommerce result prints its zone, and a site left on
  UTC is common (confirmed live: a store on UTC against an ad account on local time).
  Over a month this moves a few edge orders; say so. Over a day or two it
  makes the comparison meaningless.
- **History**: Shopify returns the last 60 days of orders by default. Do not
  read an empty older period as no sales.

**2. Find out what the platform is counting as a conversion.** Before
quoting any platform ROAS or comparing any conversion count to orders, split
the platform's conversions by action and category (Google Ads:
`segments.conversion_action_category`; Meta: the purchase action type).
Confirmed live: a store's Google Ads account showed dozens of conversions
with a conversion value, and not one was a purchase. All were click-to-call
and form fills, most valued at 1 as a placeholder. Its "conversion value /
cost" was close to zero and meant nothing.

- Only `PURCHASE` conversions are compared to store orders.
- If there are none, that is a headline finding: the platform is not being
  told about sales, so it cannot report ROAS and is bidding toward
  something else. Do not print a platform ROAS.
- Calls and form leads are still real results. Report them beside the
  orders, separately.

**3. Read the source rows and assign them by hand.** Paid Google is a
Google source with a paid medium (`google / cpc`). Paid Meta is a Facebook,
Instagram, fb, ig or Meta source with a paid medium; `facebook.com /
referral` is not paid. Keep `direct`, organic, referral and unknown rows in
their own lines and never share them out to the ad platforms. On Shopify,
`(no visit data: shopify_draft_order)` rows are orders the merchant typed in
themselves (phone, wholesale); report them but keep them out of any
web-attribution percentage.

**4. Look at the largest orders before dividing anything.** Call
`list_shopify_orders` or `list_woocommerce_orders` for the same dates. If one
order, or two or three together, is a large share of revenue, show revenue
and ROAS both with and without them, name the order numbers, and ask whether
they are real. Confirmed live: a single order was most of a month's
WooCommerce revenue, and MER was more than ten times higher with it than
without it. Shopify test orders are excluded by default; leave them excluded
on a real store.

**5. Calculate, and label each number for what it is.**

- **Tracked ROAS, per platform** = net revenue of orders the store assigned
  to that platform's paid source / that platform's spend. This is a floor:
  the store records the last visit it could see, so a customer who clicked
  an ad and came back direct, or ordered on another device, is not in it.
- **Cost per tracked order** = that platform's spend / those orders.
- **MER** = from Check 3. This is the ceiling on what advertising as a whole
  could be credited with, since it counts every sale including the ones ads
  had no part in.
- Present tracked ROAS and MER together. The honest answer is usually a
  range between them, and either one alone misleads.
- Store revenue includes tax and shipping. Say so, and if the user gives a
  margin, compare against break-even ROAS (1 / margin) rather than against 1.

**6. Go to campaign level only if the data is there.** Compare
`breakdown: "campaign"` values to the real campaign names first. Auto-tagged
Google traffic often reaches the store as one value for every campaign
(confirmed live: every paid Google order carried the same generic value,
across several campaigns). If the values do not identify campaigns, stop at channel level,
say why, and give the fix: a `utm_campaign` in the tracking template.
Never split a channel's orders between campaigns by click or spend share.

**7. Real CAC (cost per new customer)** needs new-versus-returning.
`get_shopify_sales` reports it; use it only when the unknown count is small
and say how many were unknown. WooCommerce does not report it at all. In
both cases never treat cost per order as CAC.

**Without a connected store**, true ROAS against confirmed orders cannot be
computed. Say so, offer GA4-based ROAS labelled as GA4-based (only if GA4
has real purchase data), and mention that connecting Shopify or WooCommerce
under Data Sources makes this check available.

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

## Illustrative example: true ROAS on a store whose tracking disagrees with itself

A bike shop on WooCommerce (made-up business and figures), 30 days. What each
source says on its own:

- Google Ads: $3,100 spent, 72 conversions, conversion value 72.
- GA4: 4,100 paid sessions, $0 revenue.
- WooCommerce: 140 orders, $61,000, of which one order is $38,000. Nineteen
  orders, $4,030, came from `google / cpc`.

What the skill reports:

> Google Ads brought at least 19 orders worth $4,030 on $3,100 of spend: a
> tracked ROAS of 1.3, or about $163 per order. Across the whole store,
> revenue was 7.4x ad spend once one $38,000 order is set aside (20x with it;
> please confirm that order is real). The truth for the ads is between the
> tracked figure and the whole-store one.
>
> It also brought calls and form enquiries, which are not in either figure.
>
> Two things to fix before optimising on this. Google Ads has no purchase
> conversion firing, only calls and forms valued at $1, so it is bidding for
> calls and cannot see a sale. And GA4's purchase event is not recording, so
> GA4 shows no revenue at all. I can't split the 19 orders by campaign, because
> every paid order reaches the store with the same campaign tag.

**What this would get wrong handled carelessly**: quoting Google's own
conversion value as a 0.02 ROAS, reading GA4 as "the ads made nothing", or
quoting 20x because it is store data and therefore must be right.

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
