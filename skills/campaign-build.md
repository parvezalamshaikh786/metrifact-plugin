---
name: campaign-build
description: Build a new campaign end to end - structure, keywords or audiences, tracking check, UTMs, pre-launch QA, and creation - always left paused for a human to enable. Use when the user wants to launch a new campaign, build out a Google or Meta account, or turn a growth-plan recommendation into a real campaign.
---

**Requires the Metrifact MCP.** Every step reads or writes through named
Metrifact tools. Writes only ever happen through the preview-then-confirm
path; nothing in this skill can make a live change without the user seeing
the exact change first and explicitly confirming it.

**Confirmed directly from the tool's own contract**: `preview_create_campaign`
always creates the campaign `PAUSED`, regardless of any other setting,
specifically so that creating and launching a spending campaign can never
happen in one step. This skill relies on that guarantee rather than adding
its own separate safety check for it.

## Step 1 - Resolve, and use growth-plan's output if it exists

Same discipline as every other door for account/platform/goal. If a
`growth-plan` recommendation for this business already exists in this
conversation, build from it rather than re-deriving a structure from
scratch. If not, gather the same evidence `growth-plan` would (organic
demand from GSC/GA4, or the account's own history if it has one).

## Step 2 - Tracking check, before building anything

Reuse `measure-truth`/`daily-check`'s tracking-integrity check. **Building
a new campaign on top of tracking that is already known to be broken means
the new campaign inherits an unreliable result number from day one.** If
tracking is `broken`, say so and recommend fixing it first; if `suspect`,
continue but flag it in the output so nobody mistakes the new campaign's
early numbers for solid ground.

## Step 3 - Research

Keywords and audiences, not guessed: `generate_keyword_ideas`,
`google_ads_keyword_metrics`, `suggest_geo_target_constants`,
`find_language_constant` (Google); `search_meta_targeting_options`
(Meta). For a Google Search build, `google_ads_keyword_forecast` turns the
chosen keywords, location and proposed daily budget into Google's own
expected clicks, cost and CPC (or conversions, on Maximize Conversions)
before anything is created, so the starting budget rests on a forecast, not
a guess. Label it a forecast, not a promise. Match the structure to the business/goal type per README Rule 5,
an e-commerce catalog needs category-based grouping, a lead-gen business
needs service/geo-based grouping, never the same template for both.

## Step 4 - UTM and naming

Check for an existing convention first (existing campaign names, and
actual recorded `utm_source`/`medium`/`campaign` values in GA4 if
connected, since that shows what is really landing in reporting, not just
what campaign names imply). Match it if one exists; propose a sensible new
one, stated explicitly, if this is a genuinely fresh build.

## Step 5 - Draft, then a real pre-launch QA pass

Draft the full structure (campaign, ad groups/ad sets, keywords/audiences,
ad copy per the house writing style) and show it before creating anything.
Then check, specifically:

- **Message match**: does the drafted ad copy match the landing page it
  will point to (headline, offer, CTA)? A broken or mismatched landing page
  is a worse problem than anything about the campaign structure itself.
- **Budget sanity**: does the starting budget match what was actually
  agreed (from `growth-plan` or the user), not a default pulled from
  nowhere.
- **Currency-unit sanity, Meta specifically.** `preview_create_meta_campaign`,
  `preview_create_meta_adset`, and `preview_create_meta_launch` all take
  `daily_budget`/`lifetime_budget` as a plain decimal in the account's own
  currency, never minor units (25.00 for a 25 AUD/day budget, not 2500).
  **Unlike an edit to an existing campaign or ad set, where the tool itself
  refuses a jump past 3x the current value without an explicit
  `acknowledge_large_increase`, a brand-new campaign has no prior budget to
  compare against, so nothing in the tool catches a magnitude slip on a
  create.** State the number back in the draft as a plain currency amount
  ("25.00 AUD/day," never bare "25") so the human reviewing the preview is
  the actual backstop here, since the tool cannot be.
- **Geo/targeting sanity**: does the targeting match the business's real
  service area or market, not a platform default radius left unedited.
- **Conversion tracking readiness**: is there a conversion action this
  campaign will actually optimize toward, correctly configured, before
  launch, not discovered missing after the fact.
- **Bid readiness (Google, `MANUAL_CPC`)**: `MANUAL_CPC` is the platform's
  own default bidding strategy, and if the draft uses it, a real bid must
  exist somewhere, either `cpc_bid` on the ad group or `max_cpc` on every
  keyword. Google does not reject a missing bid, it silently applies its
  own bid floor instead (confirmed live: 10,000 micros, the smallest unit
  the account's currency allows), which will not win real auctions while
  the campaign looks fully configured and enabled. Automated bidding
  strategies (Maximize Conversions, Target CPA, Target ROAS) do not need
  this.
- **Network settings, an explicit decision, never a default (Google
  Search only)**: Search Partners and Display Expansion both default OFF
  and must never be left unexamined either way. State the decision
  plainly in the draft, on (name the real traffic-quality tradeoff) or
  off, rather than assuming the platform default is fine. A real update
  path exists (`preview_update_campaign`) if this needs revisiting after
  launch, but the draft should still make a deliberate call up front.
- **Optimization goal, an explicit choice for two Meta objectives**: every
  Meta objective except `OUTCOME_ENGAGEMENT` and `OUTCOME_APP_PROMOTION`
  derives a sane default `optimization_goal` from the campaign's own
  objective when omitted. Those two do not, since they need goals (an
  app-install event, for instance) this tool cannot build the required
  object for yet. If the draft is one of these two objectives,
  `optimization_goal` must be set explicitly on the ad set, not left to
  infer.

**Shopping and Performance Max with a product feed.** Call
`get_listing_groups` to see the real category, brand and custom label values
before proposing a split, never invent them. A new Shopping campaign comes
with its ad group, product ad and All products group; to split it, use
`preview_set_shopping_listing_groups` (PMax:
`preview_set_pmax_listing_groups`), which replaces the whole tree. These have
passed Google's dry run but have not been executed by us, so read the tree
back with `get_listing_groups` after confirming.

A feed-only Performance Max campaign is possible: pass `merchant_id` to
`preview_create_campaign`, then call `preview_create_asset_group` without
headlines, descriptions or images. Do not ask the user for creative assets
when they asked for feed-only. Ask whether it should advertise all products
or only some, and pass `listing_groups` for the second. Feed-only has passed
Google's dry run but has not been executed by us, so say so before the user
confirms. PMax gives no per-product performance (see the e-commerce module);
if that matters to them, offer Standard Shopping instead.

**Meta creatives from the user's own files.** A file attached in chat cannot
be sent to Meta. Offer: a file already in Ads Manager's media library (find it
with `list_meta_ad_media`), or a Google Drive / Dropbox link shared as
"Anyone with the link". Video ads and carousels can go straight into
`preview_create_meta_launch`. Video carousel cards and launch-built video ads
have only been previewed, so say so before the user confirms one.

## Step 6 - Create, always paused, then confirm before enabling

**Google Search campaigns: use `preview_create_google_search_launch`, not
the older multi-tool chain, for a genuinely new build.** It sends budget +
campaign + ad group + keywords + every ad as ONE atomic mutate request
behind a SINGLE confirmation token: if anything in the draft is invalid,
nothing is created at all, so there is never a half-built campaign to find
and clean up after a failed launch, the exact risk the old four-call chain
carried. The older tools (`preview_create_campaign_budget` →
`preview_create_campaign` → `preview_create_ad_group` →
`preview_create_responsive_search_ad`) still exist and are still the right
choice for editing one piece of an already-built structure, or for a
non-Search channel type (PMax, Display, Shopping, Demand Gen), which the
atomic launch tool does not cover, use `preview_create_campaign` directly
for those instead.

1. Assemble the atomic call from Step 5's approved draft: `budget` (or
   `budget_resource_name` to reuse an existing one), `campaign` (or
   `campaign_id` to attach to an existing campaign), `ad_group` (or
   `ad_group_id`), `keywords`, `ads`.
2. Preview once → confirm once. Created PAUSED throughout, guaranteed by
   the tool itself, regardless of anything else.

Meta's equivalent chain: `preview_create_meta_campaign` →
`preview_create_meta_adset` → `preview_create_meta_ad_creative` →
`preview_create_meta_ad`, same preview-then-confirm discipline throughout.
(A single-call Meta convenience tool, `preview_create_meta_launch`, also
exists and consolidates this into one call and one token, but it is **not**
atomic, Meta's API has no multi-object transaction, so a failure partway
still leaves whatever was already created in place; it reduces round-trips,
it does not provide the no-half-built-campaign guarantee the Google launch
tool does.)

**Never call `execute_confirmed_change`/`execute_confirmed_meta_change`
without the user having seen that specific step's preview and said yes to
it.** A drafted plan approved in Step 5 is not the same as confirmation for
each individual creation step.

## Step 7 - Final check before the user enables it

Once built (still paused), re-run the QA checks from Step 5 against what
was actually created, not just what was drafted, since a value can differ
between draft and creation if a tool rejected or altered something along
the way. Tell the user plainly it is ready to enable, and let them do that
deliberately rather than enabling it as part of the build.

## Output

Not the standard ranked-findings table: the drafted structure, the QA
findings, and, once approved, a plain confirmation of what was actually
created and that it is paused and ready for review.

---

**On live testing**: `preview_create_campaign_budget` was called live
against the designated write-test account
and returned a real preview, no change made, an accurate account name, and
a genuine 10-minute confirmation token, confirming the preview mechanics
this skill depends on work exactly as documented. The token was
deliberately left to expire unused rather than confirmed, since validating
the preview step did not require completing the chain through to a real
mutation, and creating a persistent test object would have needed cleanup
for no added evidence. `preview_create_campaign`'s "always PAUSED"
guarantee is taken directly from the tool's own written contract, not
inferred.
