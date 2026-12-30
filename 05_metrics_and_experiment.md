# Metrics and experiment

Scenario baseline: 68% of beta customers stop by Week 3, so Week-3 retention is 32%. Other baselines are unknown; measure them in week 1. Targets are proposals.

| Type | Metric | Target and window |
|---|---|---|
| North Star | Weekly tickets resolved with a reviewed draft, not reopened or reversed within 7 days, per team | 20% above the week 1 baseline by week 4 of the pilot |
| Activation | Teams whose lead reviews a first sourced draft within 2 minutes of starting setup | 70% of teams onboarded during the 4-week pilot |
| Retention | Teams still reviewing 20+ tickets in Week 3 | 32% to 50% in Week 3 |
| Guardrail 1 | Drafts with a wrong amount or policy, from a weekly 50-ticket audit | Below 2% |
| Guardrail 2 | Cited sentences the source does not support, same audit | Below 3% |

20 tickets is about 4 per working day, a proposed bar for regular use. The 32% baseline must be rechecked with the same definition. In a 50-ticket audit one error is 2%, so guardrail 1 passes only with zero errors.

## Ship or kill: Shadow Mode to Assisted Review
In Shadow Mode the AI drafts but nothing is sent; agents work as usual and compare.

- Metric: share of drafts needing no fact, amount or policy correction.
- Ship: at least 95% over 2 weeks and 200 or more reviewed tickets, with zero wrong-amount drafts on refunds above the limit.
- Both guardrails must also pass.
- Kill or rework: below 95%, or any such wrong-amount draft. Fix, then run a new 2-week window.

Why 95%: a wrong refund loses money and customer trust. Uncertain cases still need a person after shipping.

Why 200: at 95%, the 95% margin of error is about 3 points. Zero errors in 200 still only suggests the true rate is under about 1.5%, so the typed confirmation stays.

This assumes the reviewed tickets are independent and typical of real traffic.
