---
name: correct
description: "Audit sessions, handoffs or recurring mistakes. Preserve a proven method or repeat it safely for comme d’hab or comme la dernière fois."
---

# Learn from work

Choose the outcome the requester wants.

- **Where did the work go wrong?** Use the [workflow audit](references/workflow-audit.md) for a
  series of sessions or handoffs. An audit ends with findings unless changes were requested.
- **How do we prevent a repeat?** Start with the failed decision below.
- **Do it again, comme d’hab.** Start at [resume](#resume-a-procedure). For a status
  question alone, use `catch-up` when available and leave the work untouched.
- **Keep this method.** Start at [reuse](#reuse-a-method). A successful workaround may belong
  only to the project that needed it.

## Find the failed decision

Start from an explicit correction or independent examples of the same error. Group retries of
one attempt together. Use permitted session history, reviews, reverts and the current code.
Identify what the agent knew at the decision point, the expected result and the observed failure.
Check whether the current version still permits it.

## Put the fix where it works

| Cause | First place to check |
|---|---|
| Two ways to change the same state | The owning API or type. Remove the misleading path. |
| A check missed the error | Its inputs, coverage and wiring. Repair the existing check first. |
| A mechanical violation | Build, lint, test or command guard. Point to the supported alternative. |
| An agent missed an existing procedure | Its name, trigger and availability in the actual client. |
| Missing access, delivery or logs | The service boundary. Report the missing signal or permission. |
| A decision that needs judgment | The relevant review criterion or a conditional step in the skill. |

Reproduce the error safely before changing the mechanism. Replay the same failing case after
the change and check an adjacent valid case. Keep unrelated violations outside the change.
Retire instructions made redundant by a verified check.

## Resume a procedure

Find the current project guide or script. If needed, use permitted history to recover the
last verified method and its stopping point. Check the target, period, version and inputs
for this run. Previous approvals and one-off exceptions do not transfer.

Check the destination for completed or pending work before repeating a write. If the outcome
is unclear, resolve it first. Resume at the first missing step within today's scope and verify
the result at the destination. If two plausible targets remain, ask which one.

## Reuse a method

Capture the trigger as it sounded **before** the solution was known, the decision that mattered,
the evidence of success and a case where the method would be wrong. Check existing tools, skills
and references for an equivalent rule, including one with a different name.

Keep local preferences, private examples, permissions and deployment details in their own scope.
For shared use, recreate a sanitized case in a second context. Compare the outcome with and
without the method. If the second context needs private knowledge, or the method adds nothing,
leave it local. Feedback counts can nominate a method. They cannot authorize publication.

Prefer a branch of the existing procedure. Add a separate skill only for an independently
recognizable task. Use `writing-for-agents` when available and follow the target repository's
distribution rules. For a proposal, return the proposed change and its evidence without publishing.

Report what changed, what the replay showed and what remains uncertain. If the same issue
recurs, reopen the failed decision before adding another instruction.
