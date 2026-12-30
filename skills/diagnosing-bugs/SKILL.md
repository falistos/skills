---
name: diagnosing-bugs
description: "Diagnose a live outage, blocked job, lost access or uncertain retry. Reproduce code defects, crashes, failing tests or performance regressions."
---

# Diagnose a failure

For a live outage, lost access, blocked job or timed-out write, start with
[incident recovery](references/incident.md). Establish the effect of the first attempt before
retrying. Use the code path below when the evidence points to a defect.

For a runtime benchmark or performance regression, read
[performance measurements](references/performance.md) before relying on a number.
For session costs or handoffs, use the workflow audit in `correct` when available.
For an unexpectedly clean report, compare expected inputs, targets and omissions with
actual coverage before blaming the checker.

## Reproduce the symptom

Use the smallest repeatable check that reaches the user's failing operation. Follow repository
guidance and relevant design decisions. Prefer an existing test, a CLI fixture, a safe request
on dev, or a recorded event replayed in isolation. Keep private data out of examples and logs.

Show a command you ran and its redacted failure. For intermittence, record failures over attempts
and the conditions that change the rate. Control time, input, concurrency and external state where
they matter. A passing check that never exercised the operation is inconclusive.

If you cannot reproduce the symptom, say what was tried and which observation is missing.
Collect that evidence within the authorized scope. Leave the cause unconfirmed until a replay
and the code path support it.

## Isolate the cause

Minimize the failing case while keeping the original for the final replay. For each plausible
explanation, identify a result that would refute it. Test the most discriminating one first.
Read the relevant code and inspect the boundary where behavior diverges. Change one variable
at a time. Mark temporary instrumentation so it can be removed.

If two failed fixes share a premise, test that premise directly before trying a third.
For races, verify the completion or ordering event instead of relying on a delay.

## Verify the correction

Fix the cause at its owner. Where a regression test belongs, exercise the actual caller and
observe it fail for the expected reason before applying the fix. For a deliberate mutation,
confirm the intended input changed. A setup error cannot establish the regression.

Replay the reduced case and the original operation, including the affected version or platform.
Report the confirmed cause, evidence before and after, and gaps in coverage. Remove temporary
instrumentation and disposable fixtures.
