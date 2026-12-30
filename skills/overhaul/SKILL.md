---
name: overhaul
description: "Review a whole project across six axes and apply a plan after approval. Start only on an explicit overhaul request."
disable-model-invocation: true
argument-hint: "[module or package]"
---

# Overhaul

Start only on an explicit request for this workflow. A review or recommendation alone ends with findings.

Divide the review by area and axis. Keep findings with evidence and an affected consumer,
maintainer or hot path. State scope gaps instead of forcing a finding on every axis.

| Axis | Required evidence |
|---|---|
| Architecture | Module/package and broken boundary, cycle, ownership rule or coupling |
| Code | `file:line`: dead code (no repo/consumer callers), duplication, outdated idiom/dependency, workaround or swallowed error |
| Naming | Two meanings admitted by a catch-all/ambiguous name and a replacement admitting one |
| Performance | Measurement or complexity on a per-tick/request/player/event hot path |
| Completeness | Real consumers rebuilding/working around a missing capability/primitive; otherwise `speculative` |
| Agent-readiness | Fresh agent's observed failure on a real task involving docs/API/config |

## Steps

1. **Baseline.** Read project rules and decisions, map affected consumers, and inspect current
   checks and measurements. Follow the repository's gate and benchmark policy. Record missing
   evidence explicitly.
2. **Map by script.** module/package sizes, largest files, dependency cycles, public symbols without callers.
   Finish with areas each reviewer can read whole.
3. **Fan out.** Include rules, area and axes in each brief. Collect the axis, `file:line`, evidence, consequence,
   fix, S/M/L cost, affected consumers, breaking or not. For agent-readiness, give fresh agents only the entry
   doc and real consumer tasks; record stalls, invented APIs and workarounds. Finish with reports for every
   area/axis, including empty ones.
4. **Refute.** Have a reviewer try to disprove each finding in code. Use another model family when
   available, through the project's delegation procedure. Retain only surviving evidence.
5. **Plan.** Deduplicate and rank by impact × consumers / cost. Each one-PR lot names goal, findings closed
   and test/benchmark/gate proof. Group breaking changes into one major with migration notes. For recurring
   classes add prevention (type/lint/architecture/CI). Present the plan and wait for owner approval.
6. **Apply the approved lots.** Use one PR per lot with the checks and review its risk requires.
   Compare performance on matching inputs. Report the verified outcome and work still open.
