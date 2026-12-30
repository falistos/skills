# Audit sessions and handoffs

Start with the decision this audit should inform. State the time window, population, access
limits and unit of work. Use only evidence the audience may see.

## Reconstruct the outcome

Count each original request once. Attach retries, child tasks and moved copies to their parent.
Keep failed starts and incomplete work visible. Distinguish an unknown outcome from a confirmed
failure. Separate a new request from a correction of the previous result.

For a handoff, trace the instruction from submission to queue, first visibility to the worker,
then the version actually delivered. Leave missing timestamps unknown. A queued correction
does not establish that the worker saw it.

## Compare like with like

- Split by task type and version actually serving the request. A larger share of difficult work
  can lower the aggregate success rate even when every group improves.
- Measure elapsed time at the request boundary. Separate queue, execution, human wait and rework.
  Parallel children overlap. Add incremental costs only when the parent excludes them.
- Report confirmed results over eligible requests and total cost per confirmed result, including
  failed attempts. With no confirmations that unit cost is undefined.
- Inspect the first differing event in a failure and a nearby success. A skill opening, a positive
  judgment and a verified delivery answer different questions.

## Recommend the next change

Check whether the current implementation already fixed the problem. Rank surviving findings
by observed impact and confidence. Give the affected fraction, a sanitized example, a counterexample,
the smallest responsible component and a replay that could disprove the improvement.
Label estimates and avoid causal claims without a comparable control.

Compare past fixes against their original failure and an adjacent success. Flag stale facts,
contradictions and duplicate procedures. Rare recovery instructions may still be essential.
Keep only the evidence needed for the decision. For an authorized fix, return to
[the owning mechanism](../SKILL.md#put-the-fix-where-it-works).
