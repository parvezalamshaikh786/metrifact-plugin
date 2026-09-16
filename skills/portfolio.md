---
name: portfolio
description: Across every connected client, which ones need attention today and in what order, not a report on any single one. Use when the user asks "how are all my clients doing", "what should I look at first today", or manages more than one account and wants to know where to spend their limited time.
---

**Requires the Metrifact MCP.** This is a synthesis layer over
`daily-check`'s per-client logic, not a fourth way of reading account data.
It reuses that skill's checks and adds the one thing a single-client skill
cannot: cross-client prioritization.

**This is what an agency owner buys software for.** One person credibly
running many accounts depends on knowing where to look first, not on
reading twelve full reports every morning.

## Step 1 - Enumerate every distinct business, not every account

The registry tools return connections, not businesses; several connections
can belong to one client and one connection can cover several. Group
correctly before doing anything else, same discipline as every other
door's account resolution, just applied across everything connected
instead of one resolved match.

**This is the step where the optional file cache (Rule 3, `daily-check`
Step 1) earns its cost the most.** Resolving several illustrative
businesses across platforms whose names do not match each other exactly
(a slightly different account label on Meta than on Google, or a
regional suffix on one platform but not the other) takes real, dedicated
search calls per business that cannot be skipped by inference - a
portfolio at 12 real clients pays this cost 12 times before checking a
single signal. Where
`clients/<slug>.md` files exist and are current, read the whole set at
the start of this step instead of searching by name one business at a
time; only fall back to search for a business with no cache file, or
whose cache is past its staleness window. Write or refresh every
business's file after this step resolves it, so the next portfolio run
in the same environment starts from the cache for all of them, not just
the ones already known before this run.

## Step 2 - Run daily-check's logic per client, capped

**Corrected 2026-09-13: the claim that this scales to 50 clients "without
the token cost exploding" did not hold up to its own arithmetic and is
replaced with real numbers below, not softer wording.** An earlier real
12-client run measured 50-70 tool calls total, consistent with
`daily-check`'s own ~8k-token-per-client estimate (roughly 96k tokens for
12 clients). Extrapolated linearly, not assumed: 50 clients at the same
rate is roughly 250-300 calls and **~400k tokens in one pass** - a real
ceiling, not a worry stated for effect.

**This scales cleanly, full per-client depth, up to roughly 15-20 clients
(~120-160k tokens) in one pass.** Beyond that, run a two-tier sweep
instead of the full check on everyone:

1. **Triage, every client, cheap.** One lightweight call per client (the
   day's account-level spend and status only, not the full `daily-check`
   logic) - roughly 1-1.5k tokens per client, ~50-75k tokens total even
   at 50 clients. This catches anything obviously worth a closer look
   (spend stopped, an obvious anomaly) at a fraction of the full cost.
2. **Full `daily-check` depth (~8k/client), only for**: any client the
   triage pass flagged, plus a rotating subset of clients not run at
   full depth in the last several days, so no client silently goes
   unchecked at full depth indefinitely past the threshold. State in the
   output which clients got full-depth checks this pass and which got
   triage-only, per the same "not checked this pass" discipline Step 3
   already requires for other kinds of gaps - triage-only is a real,
   distinct coverage state, not equivalent to a full check that found
   nothing.

Do not run `optimize`'s deeper modules here; that is a deliberate follow-up
action for one flagged client, not part of this sweep.

## Step 3 - Rank, do not just list

Order by what costs the most to ignore, not alphabetically and not by
which client happens to be largest:

1. **Broken measurement** outranks everything, a client whose numbers
   cannot be trusted needs attention before a client whose numbers are
   merely bad, since "bad" cannot even be confirmed yet on the first one.
2. **Active, dollar-quantified problems** (a real anomaly, a disapproval,
   a sustained zero-conversion stretch found via `daily-check`'s checks).
3. **Coverage gaps worth surfacing, not urgent, but real**: a client with
   no `account-audit` or `growth-plan` on record in this conversation, a
   thin account that has never had a real growth plan built, an account
   that looks like it could scale but has not been checked. These belong
   at the bottom of the list, not omitted, since a portfolio view exists
   partly to catch what nobody has gotten around to yet.
4. **Healthy clients get one line each**, not silence and not a full
   report, an owner should see the whole book at a glance, including
   confirmation that most of it needs nothing today.
5. **A client `daily-check` could not fully check is never filed as
   healthy.** Its per-client checks are Google-Ads-native in places
   (the tracking-stopped check has no equivalent for a Meta-only
   client) and depend on live connections that can go stale silently
   (a stored "GA4 connected" can outlive the actual OAuth grant,
   confirmed live). When a check that would normally run had nothing to
   run against, or a connection needed for one was actually dead, that
   client gets its own line stating exactly what could not be checked,
   never a spot in "fine today." An unchecked account and a checked,
   clean one must never look identical in this output - the whole point
   of this skill is knowing where attention is actually owed, and a
   silent gap is exactly the kind of thing an owner would otherwise
   never find out about.

## Output

```
[N] of [total] clients need attention today.

1. [Client] - [specific finding, with the number] - [what it needs]
2. [Client] - ...

Worth a look when there's time: [client] - [coverage gap, not urgent].

Not checked this pass: [client] - [exactly which check couldn't run, and why].

Fine today: [client], [client], [client].
```

The "not checked" line is not optional cosmetic detail - omit it entirely
(not "Fine today: 0 clients unaffected") when every client's checks
actually ran to completion, but never drop a client into "Fine today"
to avoid an extra line when something real couldn't be verified for
them. Say the specific reason ("Meta only, no tracking-stopped
equivalent" / "GA4 needs reconnecting") rather than a generic "partial
data."

Never let the healthy-client line balloon into paragraph explanations;
that defeats the purpose of the view. Offer to run the deeper door
(`optimize`, `investigate`, `measure-truth`, `account-audit`) on whichever
client the owner wants to act on first, do not run all of them
automatically.

---

## Illustrative example: a four-client portfolio, ranked

Four illustrative, distinct businesses checked this session, genuinely
different states, ranked as this skill would actually order them:

**1. [E-commerce, custom rugs]**, needs attention first, and for the most
serious reason. Conversion tracking is `broken`: 47 total conversion
actions, most dead from an old analytics migration, nine still enabled and
marked primary at once across both purchase and lead categories. Layered
on top, the account's one remaining live campaign has spent for four
consecutive months with zero recorded conversions following an unexplained
historical spend spike. Ranked first specifically because the tracking
problem means even the "zero conversions" figure driving everything else
cannot be trusted yet, an audit and a tracking fix are both overdue.

**2. [Home services, flooring]**, needs attention for a different, equally
real reason: a genuine attribution gap, not a performance problem.
Meta reports real spend and real leads on its lead campaign; GA4, checked
for the identical campaign and window, shows almost none of that traffic
ever arriving as a trackable session. Neither number can currently verify
the other. Ranked second because, like the first client, this is a
measurement problem that has to be fixed before any efficiency
conversation about this account means anything.

**3. [Construction, lead-gen]**, worth a look but not urgent. Tracking is
`suspect`, not `broken`, five conversion actions all marked primary with
two that look like duplicates of the same event, real leads are still
being recorded and cost-per-lead is calculable, just possibly understated.
Ranked third: a real fix worth scheduling, not a fire.

**4. [Local services, equipment hire]**, fine today. Continuous daily
spend, real conversions arriving every day, no tracking anomaly found.
Not silent, though: flagged once, briefly, as a candidate worth a
`growth-plan` look given it is converting steadily and might have real
room to scale, exactly the coverage-gap case Step 3 exists to surface
even on a healthy account.

**What this would get wrong handled carelessly**: ranking by spend size
(the e-commerce and construction accounts are the smallest of the four by
dollars) or by how bad the raw numbers look (client 4's numbers look
fine and would be invisible in a naive list), instead of by what actually
needs a human's limited time first. The two broken-tracking clients
outrank the merely-quiet one regardless of spend, because an untrustworthy
number is a more urgent problem than a bad one.
