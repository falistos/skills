---
name: optimize
description: "Reduce latency, cost or resource use in a working system. Use for optimise, make this faster or cut spend while preserving useful results."
---

# Optimize a working system

Define success in the user's terms. Pick the measure to improve and the behavior that must
survive. For voice, time a complete reply to a hesitant speaker. For an export, count files
the recipient can open and use. A shorter wait for an incomplete result fails both tests.

For a new slowdown, reproduce the regression first. When available, use `diagnosing-bugs`
for regressions, `ci-audit` for CI history and `correct` for past agent sessions.

## Find the limit

Use a representative workload and follow one request to completion. Reuse existing evidence
if it covers the right version, inputs and conditions. Separate waiting from work. Check how
much of the total the suspected bottleneck could explain before spending time on it.

For advice only, rank the credible changes by likely impact, confidence and downside. Label
estimates and give the cheapest check that could disprove the leading idea. Stop there.

## Test a change

Test the smallest authorized, reversible change. Prefer an isolated environment and stay
within approved spend. Keep inputs, load, cache state and quality criteria comparable.
Count failures, retries and partial results on both sides. Compare latency over the same
population and disclose exclusions.

For a controlled runtime benchmark, use the `diagnosing-bugs` skill's
`references/performance.md` when installed. If working standalone, profile separately, check
that the timed work finishes, alternate at least five runs per version and report the median
and range. If variation could explain the difference, call the result inconclusive.

For cost, divide all spend including retries by usable outcomes. If none succeed, report the
failure. A lower total bill can hide a higher cost per successful request.

Recommend keeping, reverting or investigating. Give the before and after, quality impact
and the main uncertainty. Distinguish a local speedup from the measured end-to-end change.
