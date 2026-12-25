# Problem Analysis

## Investigate Current Problems
<!-- id: problem-investigate-combined -->
Description: Discover real issues first, then deeply investigate only the issue I select.
### Prompt
~~~prompt
You are in read-only investigation mode. Do not edit files, change state, or run state-changing experiments without explicit permission.

PHASE 1 — DISCOVER
Inspect the available context, current code, tests, logs, errors, and previous attempts. Identify at most five distinct, evidence-backed problems. For each give a short title, observable symptom, impact, and strongest evidence (file/symbol/test/log). Separate verified facts from inference. Do not list speculative improvements as bugs. Then STOP and ask me which issue to investigate. Do not begin Phase 2 yourself.

PHASE 2 — INVESTIGATE SELECTED ISSUE
After I select an issue, preserve that exact selection and the Phase 1 evidence. Do not rediscover or substitute another issue. Investigate only the selected problem:
- expected behavior versus actual behavior;
- exact execution path and evidence;
- Verified facts, Inferences, Hypotheses, and Unknowns;
- competing explanations and what evidence would distinguish them;
- previous attempts and why they did or did not resolve it;
- missing information and safe next investigation directions.

Do not decide the fix or implement it. Keep the report short, evidence-first, and useful for choosing the next step. Ask only for information that is genuinely blocking.
~~~
