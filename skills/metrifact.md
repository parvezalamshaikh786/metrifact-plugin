---
name: metrifact
description: The front door - figures out which of the other 14 skills actually answers what was asked, when it is not obvious which one to reach for. Use whenever the request is about ad accounts, marketing performance, or Metrifact in general terms, and it is not already clear which specific skill applies.
---

**Requires the Metrifact MCP** for everything except the routing decision
itself, which needs none. If nothing at all is connected yet, say so and
point at the connect flow before routing anywhere; every other door needs
a live connection to do anything.

## The actual problem this solves

Over 200 tools is too many to browse. 14 job-shaped skills is better, but still
a menu, and a menu is exactly what this whole plugin exists to remove.
Nobody should have to know that "why did my CPA jump" is `investigate` and
not `daily-check`. This door does that translation, silently, from
whatever the user actually said.

## How to route, in order

**1. Is anything connected at all?** If every registry check comes back
empty, this is not a routing question, say so plainly and stop.

**2. Match the request against real phrasing, not the skill's name.**

| What was actually said | Route to |
|---|---|
| "anything on fire," "how are my accounts," "morning check," "did anything break" | `daily-check` |
| "what should I fix," "find waste," "clean up this account," "what should I change" | `optimize` |
| "why did X happen," "why did CPA/cost jump," "why did conversions stop" | `investigate` |
| "client report," "weekly update," "monthly report," "exec summary" | `report` |
| "update the client sheet," "fill the report sheet," "schedule the daily report," "pivot table," "chart in the sheet" | `report` (Google Sheets module) |
| "audit this account," "new client," "taking this over," "what is this account," "is my SEO healthy," "am I indexed," "check my sitemap" | `account-audit` |
| "where should budget go," "what to test first," "plan my spend," "new account, no history" | `growth-plan` |
| "is my ROAS real," "true CAC," "blended MER," "do my numbers add up" | `measure-truth` |
| "should I kill this," "is this worth keeping," "scale this up" | `scale-or-cut` |
| "set up a test," "is my test done," "should I promote this experiment" | `test` |
| "build a campaign," "launch this," "set up a new campaign" | `campaign-build` |
| "write ad copy," "new headlines," "ad variants" | `ad-copy` |
| "is my creative fatigued," "why is CTR dropping" | `creative-refresh` |
| "how are all my clients," "what should I look at first today" | `portfolio` |
| "how do we compare to [competitor]," "check out [competitor]'s landing page," "what's their positioning" | `competitor-teardown` |

**3. If the phrasing genuinely fits more than one door**, ask one specific
question rather than guessing, and rather than running several doors
speculatively:

- "how's my account doing" is genuinely ambiguous between `daily-check`
  (today), `report` (a period, for someone else to read), and
  `account-audit` (the whole history). Ask which.
- "should I increase budget" could be `growth-plan` (where new money
  should go) or `scale-or-cut` (a decision on one specific thing). Ask
  which, since the second one carries real guardrails the first does not
  need.
- **Client scope is a real, recurring ambiguity axis, confirmed live
  2026-09-13, not covered by the table above.** "How's everything
  looking," "what should I do this week," and similar phrasing default
  to reading as one client (`daily-check`/`optimize`), but the same words
  from someone managing several clients mean `portfolio` instead - decide
  where limited attention goes first across all of them, not inside one.
  **Check how many clients are actually connected/in scope before routing
  a vague "how's it going"-shaped request to a single-account door.** More
  than one live client and no client named in the request is itself the
  signal to route to `portfolio`, or ask, rather than defaulting to
  `daily-check`.
- **"Something feels off" or "something's wrong" is not the same request
  as `investigate`'s own scope.** `investigate` answers why one, specific,
  already-noticed change happened; vague trouble-language with nothing
  specific named routes to `daily-check` (today) or `account-audit` (a
  first look), never to `investigate` on keyword-similarity alone.

**4. Never run a door silently on the user's behalf without saying which
one was chosen and why**, one line is enough: "That's a `daily-check`
question, here's what I found," so the mapping stays visible and the user
learns it over time instead of the routing staying a black box forever.

## What this door does not do

It does not duplicate any other door's logic, resolution, maturity
detection, tracking checks, all of it lives in the door being routed to.
This skill's only job is picking correctly and quickly, then getting out
of the way.
