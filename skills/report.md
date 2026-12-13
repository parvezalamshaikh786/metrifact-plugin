---
name: report
description: Turn account performance into something a client or stakeholder can read - a quick weekly check-in, a full monthly narrative, or a one-page exec summary, as a written reply or filled into a Google Sheet. Use when the user asks for a client report, weekly update, monthly report, exec summary, or to update or schedule a report spreadsheet. One skill, three lengths, picked by what was asked for.
---

**Requires the Metrifact MCP.** Every number in a report traces to a named
Metrifact tool. Nothing here is written from memory or general knowledge of
what "usually" happens.

**Token budget: ~15k for the full narrative, ~5k for a check-in, ~3k for an
exec summary.** Reuse `daily-check`'s anomaly pass and `investigate`'s
causal-diagnosis discipline internally rather than re-deriving either; this
skill is a synthesis layer on top of them, not a fourth way of reading the
same data.

## Works with any platform combination, not just the full stack

A client may have Google Ads alone, Meta alone, either paired with GA4
and Search Console, or all four. This skill
never assumes a particular combination. Only pull what the profile says is
connected, and never treat a missing platform as an error, only as a scope
boundary to state in the caveat.

**Google Ads or Meta Ads alone** is a complete, valid report on its own. All
of `daily-check`, `investigate`, and `optimize`'s per-platform modules were
built and live-tested single-platform first; nothing in this skill requires
a second platform to produce a real report.

**Two ad platforms together** report each with its own numbers. Never
compute one blended cost-per-result across Google and Meta unless
`blended-mer-report`/`blended-cost-per-lead`-style reconciliation is what
was actually asked for; a report that quietly averages two platforms
together hides which one is doing the work.

**GA4 alongside an ad platform** enriches with site-side behavior: engaged
sessions for traffic goals, channel-split sessions for context. It can also
surface a real gap the ad-platform connection alone would miss: live-tested
against a real lead-gen business, GA4 showed 190 sessions and 13 conversions
from the `Paid Search` channel over 30 days despite **no Google Ads account
being connected for that business in Metrifact at all**. The honest report
line is not silence, it is: "Google Analytics shows real paid search traffic
this business is not tracking through Metrifact; connecting that Google Ads
account would let this report show its actual cost and efficiency, not just
that it exists."

**GA4 alongside an ad platform** unlocks the sales-goal framing (ROAS,
revenue, per the Step 0 table) with a neutral source next to the
platform-reported figures. If GA4 e-commerce tracking is missing or the call
fails, say so plainly and report platform-reported figures labeled as such,
never silently substitute one for the other.

**All five** simply means every one of the above applies at once. There is
no different code path for "the full stack," only more sections in the same
report, each following its own rule above.

## The three lengths, same underlying data

Pick based on what was actually asked for, not a default:

- **Check-in** (weekly, recurring): a few lines per platform, one flagged
  issue if real, one win if real. Should be readable in under a minute.
- **Narrative** (monthly, or whenever the full story is wanted): the format
  below in full, written prose with a numbers table underneath.
- **Exec summary** (one page, for someone who will not read a second
  paragraph): bottom line, three numbers, top three actions. No methodology,
  no appendix.

The data-gathering steps are the same for all three; only the output shape
changes. Never let the exec summary sneak in a fourth number "for context,"
and never let the check-in balloon into the narrative's length because
something interesting was found. Cut, do not add.

**Length and period are separate choices.** Each length has a sensible
default period (check-in: trailing 7 days, narrative: the last calendar
month, exec summary: whatever the narrative default would be). **If the user
names a specific date range** ("Q3," "1 August to 15 September," "last
year"), use exactly that period regardless of which length was requested,
and state the actual range covered in the output. An exec summary for a
named quarter is still one page; it just covers a quarter instead of a
month.

## When the report goes into Google Sheets

If the user wants the numbers in a spreadsheet ("update the client sheet",
"schedule the daily report", a pivot table or chart), do Steps 1 to 3 as below,
then load `modules/google-sheets.md` for the writing. It replaces Steps 4 and 5
unless a written summary was asked for too. If that file is not available: write
with `sheets_update_rows` and key columns, match the sheet's own headings, send
`null` (never 0) for a figure no tool returned, and remove or overwrite nothing
without the user's yes.

## Step 1 - Resolve the client, work out what this account is actually trying to do

Most users have no way to persist anything between messages, so this never
depends on a saved profile. Resolve directly, and infer before asking.

If the account is not named and only one is connected, use it; ask only if
genuinely more than one business could be meant. Never ask which platform,
report on whatever is connected for the resolved business.

For the goal: check the platform's own stated objective first, Meta's
campaign `objective` field (`get_meta_campaign_details`), or Google's
`advertising_channel_type`/`bidding_strategy_type`, cross-checked against
`get_conversion_actions`/connected pixel categories. If they agree, proceed.
Only ask if they conflict or nothing signals a goal at all. If budget/target
figures matter for this report and the user already stated them earlier in
the conversation, reuse them; otherwise ask once rather than guessing.

The goal classification determines the entire vocabulary of the report:

| `goal_type` | Headline metric | Never say |
|---|---|---|
| Sales | Revenue, ROAS, MER | "leads" |
| Leads / calls / bookings | Cost per result, volume | "ROAS" (no revenue exists) |
| Traffic / awareness | CPM, reach, GA4 engagement | any CPA |
| Subscription | Trial starts, trial-to-paid rate | a single blended "conversions" figure |

A lead-gen client handed a ROAS narrative, or a traffic campaign handed a
CPA figure that does not exist, reads as either confused or dishonest. This
table exists because that mistake is easy to make by defaulting to whatever
metric is most familiar.

If `tracking` is `suspect` or `broken`, the report must say so up front,
plainly, before any number. A report that presents a CPA as fact while the
underlying tracking is known to be broken actively misleads the reader.

## Step 2 - Pull the numbers, once, at the right grain

Per connected platform: spend, the metric that actually matches this
account's goal, and period-over-period change via the comparison tools
(`compare_google_ads_periods`, `compare_meta_campaign_periods`), not two
separate pulls diffed by hand.

**A platform whose pull fails is not the same as a platform that is not
connected.** The Step 5 caveat already requires naming a platform the
client's profile shows as absent; the same discipline applies when a
*connected* platform's pull actually errors (most commonly a
needs_reconnect/expired-credential failure, returned as a clean sentence
by this connector, not a raw exception) - say plainly that this
platform's connection failed and its numbers are missing from this
report for that reason, never silently narrow the report to fewer
platforms than the client believes are connected without saying why.

**Check active days on both sides before reading any delta as real
performance change**, same rule as `daily-check`. A period with fewer active
days than its comparison will show an apparent decline that has nothing to
do with performance.

**`compare_meta_campaign_periods` does not return leads/conversions,
confirmed live 2026-09-13** - only spend, clicks, and impressions. A
report needs a separate `get_meta_campaign_performance` call for the
actual result figures; do not write "what worked" or a bottom-line result
number from the comparison tool's own output alone.

**GA4 numbers used anywhere in this report need `SHARED-CHECKS.md` Check
B first**, not just the halt-on-failure discipline above - a GA4 call can
succeed and still be measuring a property that was never really wired to
the site, or has decayed to nothing over time (confirmed live: a real
client's GA4 property had recorded zero sessions since the start of the
reporting month, root-caused to the property's tracking tag being absent
from the live site entirely, not a connection problem). If Check B finds
this, the tracking verdict at the top of the report (Step 1) must say so
before any number, the same as a `suspect`/`broken` verdict from any
other source.

## Step 3 - Explain every material change, do not just report it

**Google Ads' change-history API retains only ~29 days regardless of
window requested, confirmed live 2026-09-13** (same limit `account-audit`
documents for the same reason). A spend or status change from earlier
than that cannot be confirmed against a change event through this
connector - report the shift itself as observed fact and say plainly
that the cause could not be confirmed this far back, rather than writing
a causal sentence the log cannot support. **Meta's activity log has its
own, different gap: it does not reliably capture every real
status-change event even within its own retention window** - confirmed
live, a real campaign-level spend reallocation (one campaign's spend
fell to zero while a near-duplicate took over its budget) left no
corresponding status-change entry in `get_meta_activities` for either
campaign, despite other real human activity showing up correctly in the
same window. When the log is silent on a real, evidenced shift, say that
the log doesn't show a cause, not that the shift was or wasn't
deliberate.

For anything that moved meaningfully, run the same discipline as
`investigate`: check the change log
(`google_ads_get_change_logs` / `get_meta_activities`) for the window before
writing a sentence about why.

**When the log shows a real event, classify it correctly before writing the
narrative:**

- **A deliberate decision** (a named actor paused, budgeted, or retargeted
  something via the platform's own editor) is not a problem to flag, it is
  a strategy note. Say what changed and, if visible, what it seems aimed at.
- **An operational event** (a billing lapse, a policy disapproval, an
  automatic pause) is a risk to flag even if it did not meaningfully affect
  the numbers this time, because it can recur.
- **If both happened in the same window, report both, separately, and do
  not let one explain away the other.** A deliberate reallocation and an
  unrelated billing hiccup landing in the same week is a coincidence worth
  naming as two things, not one story.

## Step 4 - Write it

**Narrative structure:**

1. One-sentence bottom line: spend, the result that matches this account's
   goal, direction versus the prior period, in the account's currency.
2. What worked: the best-performing campaign or channel this period, with
   the number that proves it.
3. What changed and why: every material shift, each classified per Step 3.
   Never present a number without its cause when a cause was found, and
   never invent one when it was not.
4. What is next: concrete, specific actions, not "continue optimizing."
5. Numbers appendix: the table, for anyone checking the prose against the
   source.

Apply the house writing style from the README to every sentence in a
narrative or check-in. This is the most client-facing skill in the plugin;
a report that reads as AI-generated undermines the work behind it.

## Step 5 - Output

Match the shape to the length chosen above, not the standard
ranked-findings-table used by `optimize`. A narrative is prose with a table
underneath, not a table with prose wrapped around it.

**Caveat:** name every connected platform that is NOT included and what
that means for the report's scope. A sales narrative with no GA4
connected is reporting platform-claimed revenue only, not confirmed
revenue, and the reader should know which one they are looking at.

---

## Illustrative example: a deliberate decision and an unrelated risk in the same week

A Meta account, comparing two 30-day periods (rounded, illustrative
numbers). The raw comparison shows three campaigns' spend dropping to
exactly zero (from a few hundred dollars each) while a fourth campaign's
spend roughly tripled.

Read as a single event, this looks alarming: "three campaigns collapsed."
The activity log shows something more specific. On one date, the account
manager, working directly in Meta's Power Editor, paused both Messenger-
engagement campaigns and activated the lead-generation campaign, in three
explicit status-change actions minutes apart. That is a deliberate
consolidation into the better-performing funnel, not a failure, and the
correct report line is close to: "Budget was consolidated from the two
engagement campaigns into the lead campaign this period, which is why
those two show zero spend and the lead campaign's spend roughly tripled."

Separately, in the same several-day window, the account's billing status
moved from Active to "In grace period" to "Payment Needed" and back to
Active, following a failed payment attempt. This did not meaningfully
affect the numbers this time; the account recovered within a few days. But
it is a real, recurring risk, not something to fold into the consolidation
story, and the report should name it on its own: "The account also briefly
entered a payment-needed status this period. It recovered within three
days with no material delivery loss, but a repeat lapse could pause
delivery mid-campaign. Worth confirming the payment method is current."

**What this would get wrong if handled carelessly:** reporting "three
campaigns stopped delivering" as a single alarming finding, missing that
two were a deliberate choice. Or reporting the billing lapse as the cause
of the spend drop, when the change log shows the campaigns were paused by
a person, on purpose, for a different reason, in a separate action. Two
real events, two separate sentences, neither one explaining the other.
