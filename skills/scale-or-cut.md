---
name: scale-or-cut
description: A specific, high-stakes decision on one campaign, channel, or client - scale it up, hold, or cut it - with the guardrails a decision like this needs. Use when the user asks "should I kill this campaign", "is this channel worth keeping", "should we scale this up", or is deciding whether to keep spending on something specific.
---

**Requires the Metrifact MCP.** This is a decision-support skill, not a new
analysis method: it reuses `growth-plan`'s marginal-curve logic and
`measure-truth`'s tracking-integrity check rather than re-deriving either,
and adds the guardrails a real money decision needs on top.

**This skill must never recommend cutting something on data it cannot
trust.** That is the single most important rule here, more important than
being fast or decisive, because a wrong cut destroys a real, working
relationship or campaign, and is far more expensive to reverse than a
wrong "keep going."

## Step 1 - Resolve, infer before asking

Same discipline as every other door. Identify precisely what is being
decided about (one campaign, one channel, or one client relationship), not
the whole account, this skill's answer is about one specific thing.

## Step 2 - Check the guardrails BEFORE looking at performance at all

Every one of these can invalidate a naive read of the numbers, so check
them first, not after forming an opinion:

- **Tracking integrity** (reuse `measure-truth`'s Check 1 logic). If the
  conversion signal for this specific campaign cannot be trusted, that is
  the finding, not "cut it." A campaign with zero recorded conversions on
  broken tracking has not been proven to fail; it has been proven
  unmeasurable, and those require completely different next steps.
- **Statistical mode.** On a `directional-only` account, a run of zero
  conversions over a short window is much weaker evidence than the same
  pattern on a mature account. State explicitly how much evidence exists
  before concluding anything. Run `SHARED-CHECKS.md` Check C before
  trusting whichever pull determined this campaign's statistical mode or
  its marginal-efficiency number - a modeled conversion type (a PMax
  store visit, a call-duration estimate) blended into the total could
  make a genuinely thin or failing campaign look mature or efficient on
  a number that was never real, exactly the kind of error a cut/scale
  decision cannot afford.
- **Active days.** A campaign that looks dead because it was paused, not
  because it failed, is not a cut decision, it is already off.
- **Recency of launch.** A campaign still in a platform's learning phase
  (typically its first 1-2 weeks, or its first several conversions) has
  not had a fair chance yet. Recommending a cut here kills things before
  they were ever tested properly.
- **Seasonality.** If `optimize`/`account-audit` history shows a
  recurring pattern and the current window sits in a known trough, the
  low performance may be temporary, not a verdict on the campaign itself.
- **Saturation leading-indicators, added 2026-09-13: check these before
  the marginal-efficiency call in Step 3, not after.** The marginal curve
  is backward-looking; these catch saturation starting before it shows up
  there. Rising Meta frequency (`get_meta_adset_performance`) on an
  unchanged audience, or rising CPC/CPM (`get_keyword_performance`/
  `compare_google_ads_periods`) at unchanged targeting with no matching
  improvement in response, are real, live-pullable early-warning signals,
  not a fixed threshold to flag on their own - treat them as corroborating
  evidence for a scale/hold call the marginal number in Step 3 still has
  to confirm, never as a standalone reason to cut or hold by themselves.
- **Concentration is not itself a finding.** If what is being considered for a cut is
  also the account's largest single source of results, or carries the
  dominant share of spend precisely because it is the strongest performer,
  a "concentration looks risky" instinct is not itself evidence of a
  problem. Check the marginal number in Step 3 before concluding
  concentration alone is a reason to cut or shrink it; a campaign correctly
  earning the biggest budget because it is genuinely the most efficient one
  is the system working, not a red flag.

**If any guardrail is tripped, the recommendation is to fix the guardrail
issue first, not to scale or cut.** This is a valid, complete answer, not a
deferral.

## Step 3 - If the guardrails are clear, make the actual call

Reuse `growth-plan` Path C's marginal-efficiency method: the account's own
recent marginal result-per-dollar, not its lifetime average, compared
against whatever target actually matches this account's goal (from Step
1's resolution: a CPA/CPL ceiling, a ROAS floor, or, for a client
relationship, whatever profitability threshold was actually stated).

- **Scale**: marginal efficiency at or better than target, with room to grow
  before hitting the limits of the current audience/keyword set. State a
  specific number, not just "increase budget."
- **Hold**: performing at or near target, but with no clear efficient
  runway to add more, changing nothing is itself a decision, not a
  non-answer.
- **Cut**: marginal efficiency materially worse than target, sustained over
  enough time and volume for the guardrails in Step 2 to be satisfied that
  this is real, not noise, tracking failure, or a learning-phase artifact.

## Step 4 - Output

This is a decision memo, not a ranked list:

1. **The guardrail check**, first, even if nothing was tripped, say so.
2. **The call**: scale, hold, or cut, stated plainly, with the number
   behind it.
3. **The confidence**: how much evidence supports this, tied to the
   statistical mode and how long the pattern has held.
4. **If cut**: what happens to the budget (reallocated where, per
   `growth-plan`'s cross-platform marginal comparison, or held), never just
   "stop spending" with no next step for the money. Reallocation is always
   between campaigns, or between ad sets on Meta, since that is the only
   level either platform actually lets budget move at; "cut" itself, at a
   finer level than that (one ad, one placement), is a pause or exclusion,
   not a budget move, and has no dollars to redirect on its own.

Apply the house writing style; a decision memo about someone's ad spend or
their client relationship is read carefully.

---

## Illustrative example: the guardrail correctly overriding an obvious-looking cut

An e-commerce account's one remaining active Google Ads campaign has spent
steadily for four consecutive months with zero recorded conversions,
following a large, one-off spend spike several months earlier. Read as a
performance question alone, this is about as clear a cut candidate as
exists: real, sustained spend, zero measured results, well past any
learning-phase window.

Step 2's guardrail check changes the answer. This same account's
conversion-action inventory carries 47 total actions, most `REMOVED` or
`HIDDEN` from an old analytics migration, and nine still `ENABLED` and
marked primary at once, spanning both purchase and lead categories. Per
`measure-truth`'s tracking-integrity check, this account's conversion
signal is not trustworthy. The zero-conversion figure driving the
apparent cut case is not confirmed evidence the campaign stopped working;
it is a number produced by a measurement system already known to be
broken.

**The correct call is not "cut," and it is not "scale" either. It is: fix
the conversion tracking first, then re-run this decision on trustworthy
data**, because right now there is no reliable number to scale, hold, or
cut against. Cutting the account's one remaining live campaign based on a
metric already known to be unreliable would be exactly the kind of
expensive, hard-to-reverse mistake this skill's guardrail step exists to
prevent.

**What this would get wrong handled carelessly**: treating four months of
zero conversions as sufficient evidence on its own, without checking
whether the number itself can be trusted first. The pattern looked
identical to a real, decisive cut case; only the guardrail check revealed
it was not one yet.
