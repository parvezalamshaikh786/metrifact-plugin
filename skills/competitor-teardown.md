---
name: competitor-teardown
description: Compare a named competitor's landing page against the client's own ad copy and landing page - positioning, messaging hierarchy, trust signals, and message-match gaps in both directions. Use when the user names a specific competitor and wants to know how their page stacks up, or wants competitive positioning input before writing new ad copy or building a campaign.
---

**Requires web fetch for the competitor side; the client's own side is real
Metrifact MCP data.** This is the one door in this plugin whose most
distinctive half depends on a capability outside the MCP (Rule 3's web
fetch), since a competitor's page is never something Metrifact's own
connector can reach on its own - Metrifact has no competitor-discovery or
competitor-ad-library capability (`CAPABILITY-MAP.md`'s NOT-SUPPORTED list
names this and why: Meta's Ad Library API needs personal ID verification
not completed here, Google's Transparency Center has no official API), and
this skill does not try to build one. **If web fetch is unavailable in this
environment, say so plainly and skip the competitor side entirely, rather
than asking the user to paste or describe the competitor's page.** That
would be the exact CSV/screenshot substitute Rule 1 exists to prevent, just
for a third party's data instead of the client's own.

## Step 1 - Resolve the client and the competitor

Same discipline as every other door for the client's own account, platform,
and goal. The competitor is never inferred or discovered - the user must
name it (a company name or a URL); this connector has no way to find
competitors on its own, and guessing who counts as "the competitor" is not
a data question this skill can answer.

## Step 2 - Pull the client's own real side first

`get_ad_creatives`/`get_meta_ad_creatives` for the client's live ad copy and
final URLs, the same real data `ad-copy` and `campaign-build` already use -
reuse it, do not re-derive it. If web fetch is available, fetch the
client's own landing page(s) the ads point to as well, for the message-match
check in Step 4.

## Step 3 - Fetch the competitor's page, if web fetch is available

One competitor page: the URL named in Step 1, or the competitor's homepage
/ most relevant page if only a company name was given. **If web fetch is
not available, stop here for the competitor side and say so explicitly -
this is a coverage gap, not a finding, and must never be silently skipped
or backfilled with a paste.**

Read for real content, not a guess: the headline/value proposition,
messaging hierarchy (what claim comes first, second, third), CTA type and
placement, trust signals (reviews, guarantees, certifications, client
logos), and objection handling (pricing transparency, FAQ, comparison
content).

## Step 4 - Compare, do not just describe either page alone

- **Positioning gap.** Does the competitor lead with a claim or angle the
  client's own ad copy/page does not make at all? Name the specific claim,
  never "they seem more premium."
- **Message match, client's own side.** Does the client's own ad copy
  (Step 2) promise something their own landing page does not actually
  deliver on the page - the same check `campaign-build`'s pre-launch QA
  already runs, reused here rather than re-derived, now also informed by
  what a real competitor is doing differently on the same claim.
- **CTA and trust-signal comparison, named specifics only.** "The
  competitor shows three client logos above the fold; the client's page
  shows none" is a fact a reader can go verify. "More trustworthy" is not.
- **A competitor weakness is exactly as useful a finding as a competitor
  strength.** If the competitor's page is worse on a specific dimension,
  say so plainly; this is a comparison, not a pitch for why the competitor
  is winning.

## Step 5 - Output

A comparison document, not the standard ranked-findings table: what the
competitor's page does, what the client's own page/ad copy does, the
specific gaps in both directions, and 2-3 concrete next steps - a specific
new claim to test in ad copy (hand off to `ad-copy`), a landing-page
message-match fix (outside this plugin's write capability; flag for the
client's own dev/design side, this connector cannot edit a website), or a
positioning angle worth testing in a future campaign.

**Caveat, always include:** whether the competitor side ran at all (web
fetch available or not, and say so even when it worked), and that this is
a snapshot of one page at one point in time, not an ongoing
competitive-intelligence feed - Metrifact has no scheduled or repeated
competitor-monitoring capability; this is a one-off comparison each time
it is run, not a tracked baseline.

Apply the house writing style; this is often shared with the client
directly as competitive context.

---

## Illustrative example: a teardown that found a defect on the client's own site

A custom-home construction client against a directly competing home
builder in the same city, found via web search since the user hadn't
named one. Both pages fetched for real, ad copy pulled fresh via
`get_ad_creatives`. Numbers below are rounded and the businesses are not
real - the mechanism is what matters.

**Positioning gaps ran in both directions, as expected.** The competitor
shows several per-sq-ft package prices immediately on page load with no
interaction; the client's own pricing exists but sits behind a
multi-field calculator - a friction difference, not a transparency
difference, and worth naming precisely that way rather than as "the
competitor is more transparent." The client's own advantages were just
as concrete: a real industry certification completely absent from the
competitor's page, and genuine hyperlocal specificity (several named
local neighborhoods, projects tagged by location) against the
competitor's single address and generic city-level framing.

**The message-match check, run against the client's own live page, found
the most consequential result of the whole comparison, and it had
nothing to do with the competitor.** The client's ad copy leads with
"20+ Years, 300+ Projects." Its own homepage's credibility stat counters
rendered as "0+ YEARS OF EXPERIENCE," "0+ PROJECTS COMPLETED," "0+ SQ.
FT. COMPLETED," "0+ CITIES COVERED" on this fetch - a JavaScript
count-up animation that never fired for a fetch-based reader, which is a
reasonable proxy for how any automated reader (including whatever
crawls a page for ad-quality review) would see it too. The ad's own
headline claim can be visibly contradicted on the exact page it sends
traffic to, and this was found only because Step 2 fetches the client's
own page as real evidence rather than trusting the ad copy's claims on
their own - it outranked every competitive finding in the final output.

**Also included, a competitor weakness worth naming per Step 4's own
rule**: the competitor's page title advertises a lower starting price
than its own displayed package list actually shows - an unprompted
inconsistency on their side, reported because a competitor's weakness is
exactly as useful a finding as their strength, not omitted because it
wasn't about the client.

**What this confirms about the door's design, not about any specific
pair of businesses:** the degrade-honestly framing (web fetch available,
used for real) and the reuse-not-re-derive instructions
(`get_ad_creatives`, `campaign-build`'s message-match logic) both hold up
in practice, and the single most valuable finding came from the client's
own side, not the competitor's - worth remembering when scoping future
runs of this door: never skip Step 2's own-page fetch to save a call, it
is not optional color, it is where a run's real finding is most likely
to come from.
