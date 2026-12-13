---
name: creative-refresh
description: Find creative genuinely suffering fatigue - not just old - and generate what to make next if it is. Use when the user asks "is my creative fatigued", "why is my CTR dropping", or wants a proactive creative-rotation check.
---

**Requires the Metrifact MCP.** Fatigue is detected from real frequency, CTR
and CPM trends, never assumed from an ad's age alone.

**This check must be able to find nothing, and say so.** An ad that has run
a long time is not automatically fatigued; the signature that actually
matters is frequency rising **together with** CTR falling, sustained over
time, not either signal alone and not a single snapshot.

## Step 1 - Resolve

Same discipline as every other door. Meta-primarily, since frequency over
time is a directly reported Meta metric; this tool set has no equivalent
per-user frequency figure for Google Search/Display.

## Step 2 - Pull a real trend, not a snapshot

`run_meta_insights_query` does not expose a native weekly time-series
parameter in this tool set, confirmed live: getting a trend means calling
it separately for non-overlapping windows (e.g. the most recent 7 days
against the 7 days before) and comparing, not one call with a breakdown
that returns it automatically.

**Pull this trend at the ad level, not the adset/account rollup, confirmed
live 2026-09-13.** An account or adset aggregate can show frequency
*falling* purely because a high-frequency ad dropped out of the mix
between the two windows (paused, or simply exhausted its budget faster),
while every ad that stayed live the whole time shows frequency rising
individually. A run that stops at the adset/account level here would
produce exactly this skill's own "not fatigue, it's competition" verdict
and be wrong for the one ad actually worth refreshing. Pull and compare
per ad; use the rollup only as a first-pass filter for which ads to
check, never as the basis for the fatigue verdict itself.

## Step 3 - Check the actual fatigue signature, both conditions required

Flag only when **both** hold over a sustained window (at least one to two
weeks of consistent movement, not one week's snapshot): frequency has
risen meaningfully **and** CTR has fallen or CPM has risen, with spend
continuing at a similar or higher level. Judge "meaningfully" against this
account's own historical range, not a fixed number.

**If frequency is flat or falling, this is not fatigue, regardless of what
else moved.** A CPM rise alongside a flat or improving CTR is a different,
real thing, most often increased auction competition, and should be
reported as that, separately, not folded into a fatigue finding it does
not match.

**A qualitative early-warning tier, added 2026-09-13, for the case
between "clearly not fatigued" and the full sustained signature above.**
Pull a third, earlier non-overlapping window alongside the two Step 2
already compares. If frequency has risen and CTR fallen/CPM risen across
both consecutive comparisons (three windows, two consistent moves) but
has not yet held long enough to clear the "sustained, one to two weeks"
bar above, say so as its own distinct state: "frequency and CTR are
moving in the fatigue direction across the last two comparison windows,
not yet a confirmed sustained signature - worth a re-check in a few
days," never a manufactured day-count. A real decline rate exists in the
three windows pulled; naming a specific day this ad will "run out" would
assert precision this data, averaged per window rather than tracked
per-day, cannot support.

## Step 4 - If real fatigue is found, distinguish the cause

Frequency climbing because the audience pool is genuinely small (fix:
expand audience) is a different problem from the same ad simply having run
a long time to a large audience (fix: refresh creative). Check audience
size/targeting breadth before defaulting to "make new creative."

## Step 5 - If refresh is the right fix, generate it

Reuse `ad-copy`'s pattern-identification and generation logic for the
replacement rather than re-deriving it; this skill's job is detecting
whether a refresh is needed, not a second copywriting method.

On Meta, check `list_meta_ad_media` for unused images and videos already in
the account before asking the user for new ones.

## Output

**If nothing is fatigued**, say that plainly, with the actual numbers
behind the "no" so it reads as a real check, not a shrug. **If something
is**, name the specific ad/ad set, the frequency and CTR/CPM numbers, the
likely cause (small audience vs. genuine creative age), and either an
audience-expansion recommendation or new copy from Step 5.

---

## Illustrative example: a check that correctly found nothing

A Meta ad set for a home-services business, week over week (rounded,
illustrative numbers): frequency down from about 2.6 to about 2.1, CTR
up from around 1.3% to around 2.1%, CPM up from around $50 to around
$63.

This is not fatigue. The signature required is frequency rising together
with CTR falling; here frequency fell while CTR improved substantially,
the opposite direction. The honest output says exactly that: no creative
fatigue detected on this ad set this week, frequency is actually
decreasing while CTR is improving. The CPM increase is reported as a
separate, genuine observation, most plausibly increased competition in
the auction rather than anything about this creative, since it moved
alongside an improving CTR, not a declining one, and is not folded into a
fatigue verdict it does not support.

**What this would get wrong handled carelessly**: seeing a rising CPM
alone and reporting "creative fatigue" without checking frequency and CTR
moved in the direction fatigue actually requires. A single moved metric is
not a pattern; this account's real data moved in a way that rules fatigue
out specifically, and the correct output is "nothing needs a refresh here
this week," a real, useful answer, not a manufactured one.
