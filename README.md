# Checkline: a refund copilot that shows its sources

AntBox Product Intern assignment (scenario, not real AntBox data).
Persona: **Customer Support Team Lead** handling refunds and escalations.

**Live prototype:** => https://checkline-antbox.vercel.app/

## Files
- [01 User research](01_user_research.md)
- [02 Competitive teardown](02_competitive_teardown.md)
- [03 PRD and strategy](03_prd_and_strategy.md)
- [05 Metrics and experiment](05_metrics_and_experiment.md)

## Try it (2 minutes)
1. Click **Draft my first reply**.
2. #4821: click a sentence to see its source, then approve.
3. #4822: pick a source and say why. With the 30-day rule, type the amount to confirm.
4. #4823: unclear message, so it asks instead of refunding.
5. Edit a reply, give a reason, and check the audit log.

## Limits
The AI is mocked and all tickets are invented demo data. Nothing is saved after a refresh. The amount check is basic: it misses small amounts without a currency sign (such as "refund 50") and amounts written in words, and it can wrongly block other numbers, such as ticket IDs. Real payments would need stronger validation. Review counts show unchanged, corrected and escalated tickets; they do not measure accuracy.
