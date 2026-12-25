---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Ask one model from each of three providers the same question, read-only and in parallel. Take the models the
user names, else the council your routing skill lists, else each provider's flagship at high effort.

1. Give every member the same brief: the question, the evidence and where to check it, and what you already
   ruled out. Leave out your own conclusion. Ask for a verdict, findings with file:line, and a score out of 10
   when the user asks for one or the subject is a code review.
2. Wait for all of them, then check each finding against the code or the source before you use it. Agreement
   between members is not evidence.
3. Fix what you confirmed, when the task is to fix. One round: run another only when the user asks, never to
   raise a score.
4. Report each member's verdict and score (`no score` if it gave none), what you kept, what you rejected and
   why, and where they disagree. If a PR is open, put this in its description.
