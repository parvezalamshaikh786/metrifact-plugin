---
name: ad-copy
description: Write new ad copy grounded in what this specific account's own data shows works, not generic best-practice copywriting. Use when the user asks for new ad copy, ad variants, headlines, or wants creative written for a specific campaign or product.
---

**Requires the Metrifact MCP.** Copy is generated from real account data,
either genuine top-performer evidence or, on a thin account, the current
live copy honestly labeled as a starting point rather than a proven winner.
Never from generic copywriting templates with the client's name dropped in.

**The house writing style (README) applies with full force here, more than
anywhere else in this plugin.** This is the most client-visible text
Metrifact produces. No em dashes, no "elevate/unlock/seamless/leverage,"
no rhetorical-question openers, no "it's not just X, it's Y." Every draft
gets a scrub pass against that list before output.

## Step 1 - Resolve, and check whether a real top performer actually exists

Pull the account's live ad copy (`get_ad_creatives` / `get_meta_ad_creatives`)
joined with whatever performance data exists.

**Be honest about what the data actually supports.** A mature account with
multiple real variants and enough volume for asset-level performance
ratings can genuinely identify a top performer, compare the best 20-30%
against the rest, and extract a pattern with real evidence behind it. A
thin or new account often has only one ad per ad group, meaning there is
nothing to compare, only what exists. In that case, say so plainly: the
pattern below is extracted from the account's current live copy as a
reasonable, evidence-grounded starting point, not a proven winner, since
there has not been enough volume to prove anything yet.

## Step 2 - Identify the pattern, state it before generating anything

Look across the real copy for what actually recurs, not what a template
would predict. State the pattern explicitly, as a sentence, before writing
a single new headline: what hook style, what specific claims repeat, what
CTA type, what makes this business's voice distinct from a generic
competitor in the same category.

## Step 3 - Generate new copy that follows the pattern with genuinely
different content

Vary the specific claim, number, or angle while keeping the identified
pattern; a synonym-swap of an existing headline tests nothing new. Respect
the platform's actual character limits (Google RSA headline/description
limits, Meta primary text/headline limits).

Run every draft, including the identified-pattern statement itself if it
will be shown to the user, through the house writing style scrub before
output.

**When enough real per-variant performance data exists to compute it,
added 2026-09-13: rank which pattern element to test next by which one
shows the most performance variance in this account's own data** (hook
phrasing, credibility claim, CTA type), rather than varying an element
arbitrarily - a mature account with multiple real ad variants already has
this signal in `get_ad_performance`/`get_meta_ad_performance`. Skip this
on a thin account; the same honesty gate that governs whether a pattern
counts as "proven" also governs whether a variance ranking means anything
yet, and a ranking computed from 1-2 real ads per element is noise
dressed as a method.

## Step 4 - Output

The pattern identified, in one sentence, then the new variants, each
labeled with what it preserves from the pattern and what it varies. **When
variants target more than one pattern element, group them by which
element each is testing** (a hook-variant group, a CTA-variant group) and
name a specific pairing for the A/B split, rather than a flat list the
reader has to sort out themselves.

**Caveat, always include:** the evidence base size behind the pattern (how
many real ads/how much data it came from), and explicitly whether this
account has enough volume to call the pattern "proven" or only
"reasonable, unproven starting point."

Offer to prepare the new ad via `preview_create_responsive_search_ad` /
`preview_create_meta_ad_creative` through the existing preview/confirm
flow, never created directly.

---

## Illustrative example: a caveated pattern from a thin account

A made-up roofing company's Google Ads copy across three ad
groups (general roofing, cost-focused, full replacement). Numbers and
specifics below are illustrative, not a real account's data - the
mechanism is what matters.

**Checking each dimension individually, not assuming the others
generalize because one does, is the actual discipline this skill's Step
2 asks for** - reciting a pattern from memory instead of re-checking the
live account each time is exactly the failure this example exists to
warn against. In this illustrative pass, three claims hold in all three
ad groups and one does not.

**Present in all three ad groups**: credibility stated in specific
numbers ("15+ Years," "500+ Roofs," a real industry certification);
a pricing-transparency promise repeated verbatim or near-verbatim
("Transparent, No Hidden Costs," "No Hidden Charges, Ever"); a free,
low-commitment call to action ("Free Site Visit," "Free Quote," "Free
Cost Estimate").

**Not universal, present in only 1 of 3 ad groups (general roofing)**:
hyperlocal geographic specificity naming actual local neighborhoods. The
other two ad groups (cost-focused, full replacement) stay at city level
only. Do not state this as an account-wide pattern; name it as specific
to the one ad group where it actually appears.

**The honest caveat matters here regardless**: this account has one ad
per ad group and thin overall volume, so there is no real comparative
evidence any of this copy outperforms an alternative, it is simply the
only copy that has run. The universal dimensions are worth building
from, consistent across every ad group independently rather than
appearing by chance in just one; the geo-specificity finding is scoped
to where it actually holds. The output states plainly that this is a
reasonable starting point grounded in the business's actual positioning,
not a proven winner, and recommends testing a genuinely different angle
alongside it once real variant data can accumulate.

A new headline following the same pattern for the full replacement ad group, built
strictly from facts already established above: "15+ Years of
Roof Replacements" paired with "Free Design Consultation, This Week" as the
CTA, keeping the numbers-led credibility and free-CTA structure while
recombining an already-verified fact into new phrasing, not a reworded
copy of an existing headline and not a new, unverified claim. **This is
the rule, not a suggestion**: every new headline must trace to a fact
already confirmed present in this account's own copy or performance data.
A guarantee, warranty length, satisfaction promise, or any other number
not already established as real must never be invented to fill out a
pattern, even for illustration - a fabricated claim in a worked example
reads exactly like precedent to whoever writes the next real one.

**What this would get wrong handled carelessly**: presenting this
account's existing copy as a "top performer" pattern with the same
confidence a mature, multi-variant account would deserve, when there is
genuinely no comparative data behind it here, only consistency across ad
groups, which is real evidence of a deliberate voice, but not proof of
what converts best.
