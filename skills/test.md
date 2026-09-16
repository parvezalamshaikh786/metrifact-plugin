---
name: test
description: Design a new A/B test sized to what the account can actually support, or read an existing one and give a plain verdict on whether it has reached a real conclusion yet. Use when the user wants to test a hypothesis, set up an experiment, or asks "is my test done", "what does my A/B test say", or "should I promote this experiment".
---

**Requires the Metrifact MCP.** Both the design and the read side work from
live account data, never a pasted spreadsheet of results.

## Two separate jobs, do not conflate them

**Designing** a test that has not started, and **reading** one that has,
need different information and produce different output. Determine which
the user wants before doing either.

## Designing a new test

1. **Resolve, infer before asking**, per the usual discipline, plus the
   specific hypothesis being tested (which two things are being compared,
   and on what metric).
2. **Size it to what the account can actually support.** Pull the
   account's own recent conversion volume. A test needs enough conversions
   per arm to detect a real difference, not a specific number this skill
   invents, but a check against what this account has historically
   produced. If the account is `directional-only` (thin history), say so
   explicitly before designing anything: a test on an account with 5
   conversions a month may take months to reach any real conclusion, and
   the user should decide knowingly whether that timeline is acceptable
   rather than discover it partway through.
3. **Recommend a split and a minimum runtime**, not just a split. At least
   one to two full weeks regardless of volume, to cover normal weekly
   cycles, longer if the volume estimate from Step 2 says so.
4. Prepare the experiment via `preview_create_experiment` (Google) or
   `preview_create_meta_split_test` (Meta) through the existing
   preview/confirm flow, never created directly.

## Reading an existing test

1. Resolve the specific experiment (`get_experiment_status`, Google; Meta
   split test arm performance via ad/campaign performance tools).
   `get_experiment_status` returns each arm's status and traffic split,
   confirmed live, real structural data, but not performance numbers by
   itself; pull each arm's actual campaign performance separately to get
   those.
2. **Give a plain verdict first, then the real statistic alongside it, not
   instead of it - added 2026-09-13, this used to defer the actual
   calculation to an external tool the skill had no need to defer to.**
   The plain verdict remains primary: conclusive requires all three -
   enough conversions per arm that the observed difference is unlikely to
   be noise (judged against this account's own typical volume, not a
   fixed number), at least one to two weeks elapsed, and the leading arm
   has stayed ahead consistently rather than flipping during the run.
   Alongside it, since each arm's real conversions and clicks/sessions are
   already pulled for the verdict above, compute the actual two-proportion
   z-test from those same numbers rather than sending the account owner
   elsewhere for it: pooled proportion p = (conversions_A + conversions_B)
   / (n_A + n_B), standard error SE = sqrt(p(1-p)(1/n_A + 1/n_B)),
   Z = (p_B - p_A) / SE, compared against 1.96 (95%) / 2.58 (99%). Report
   both readings side by side ("practically conclusive at typical volume
   for this account, and statistically significant at 95%" or "not yet
   significant at 95% despite the practical read looking decisive - n is
   still thin"), since they can disagree, and a disagreement itself is
   worth surfacing rather than picking whichever one looks better.
3. If not yet conclusive, say specifically what is missing, more days, or
   more volume, rather than a vague "keep waiting."
4. If conclusive, recommend promoting the winner
   (`preview_update_experiment_lifecycle` for Google; pausing the losing
   arm and shifting budget for Meta) through the existing preview/confirm
   flow.

## Output

A plain verdict paragraph, not the standard ranked-findings table: what was
compared, what the data shows, whether that is enough to act on yet, and
the specific next step either way.

**Caveat, always include:** the practical verdict (volume, elapsed time,
consistency) is the primary read; the z-test alongside it is a real
calculation from this account's own live numbers, not an approximation,
but it is still one test on one metric - it does not account for multiple
comparisons if several metrics or segments were checked, and the verdict
thresholds themselves (how much volume/time counts as enough) remain
unverified against a real conclusive experiment, as noted below. For a
genuinely high-stakes decision with several metrics or segments in play,
still recommend a dedicated statistical review rather than this single
z-test alone.

---

**On live testing**: `get_experiment_status` was confirmed live and returns
real structural data, statuses, 50/50 traffic splits, and the underlying
campaign IDs for each arm, correctly. No real client experiment with real
performance data was available in this session to test the read-verdict
logic (sample size, duration, consistency) end to end; what was available
was internal test scaffolding from earlier development work, single-day
date ranges with no real traffic behind them, not a real advertiser's
test. The design-side logic and the read-side mechanics are grounded in
what the tool actually returns; the specific verdict thresholds should be
checked against the first real experiment run through this skill rather
than assumed correct on faith.
