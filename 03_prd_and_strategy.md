# PRD and strategy

Status: early. 3 interviews (see 01); no support team lead interviewed yet.

Evidence: P1 had a warranty promise go wrong and wants a person to approve refunds and commitments. P3 saw an old schedule shared. Both support showing the source and requiring approval.

## Segment
Team leads of 5 to 15 support agents at B2B companies who approve refunds and are blamed when one is wrong.

## Job to be done
When a refund ticket arrives, help me see whether the drafted answer is backed by our current rules, so I can approve it quickly without risking a wrong payout.

## 3 features for 4 weeks
| Feature | AI Engineer | Full-Stack Engineer |
|---|---|---|
| Policy verification | Find the matching rule, detect conflicts and missing details | Show a source for each sentence |
| Response drafting | Draft only from the matched sources | Editable draft |
| Human approval | Use edit reasons to check quality | Approve, override, confirm high amounts, audit log |

Plan: week 1 policy upload and drafting; week 2 policy verification; week 3 approval; week 4 testing in Shadow Mode with 2 teams. Policy and limit are entered once.

Time to first result: a new lead sees a first sourced draft within 2 minutes. Week 1 delivers this with one policy upload, one limit and no integrations.

## Cut
| Feature | Why | Type |
|---|---|---|
| Voice assistance | No one interviewed asked for it, and it adds speech errors | Evidence and risk |
| Automatic refund processing | A wrong payout can cost money and trust | Risk |
| Multilingual support | Each language needs its own accuracy testing, too much for 4 weeks | Effort |
| Advanced analytics | Not needed to check or approve a ticket | Effort and evidence |

## AI failure matrix
| Case | UX pattern | Microcopy | Fallback | Feedback signal |
|---|---|---|---|---|
| Low confidence or unclear input | No refund action; draft a question | "I can't tell what was charged. I have drafted a question, not a refund." | Ask customer or escalate | Edit reason, escalation |
| Conflicting sources | Show both; approval blocked until one is chosen | "Two sources give different refund windows." | Lead picks and says why; stale article flag (planned) | Source chosen and reason |
| User override | Editable draft; suggested escalation can be rejected; reason required | "Choose a reason for rejecting." | Lead keeps the ticket and their own text is sent | Reason and text difference |
| High stakes, irreversible | Type the amount | "This refund cannot be reversed once sent." | Escalate | Mismatches, abandoned confirmations |
| Slower than 8 s (not in prototype) | Show sources first | "Still drafting. You can write the reply now." | Manual reply | Latency, manual takeover |
| Missing data (not in prototype) | Name the missing field | "No payment record found for this order." | Ask or check billing | Missing field type |

The prototype records edit reasons, AI draft and final reply, chosen source with its reason, and escalations. It blocks mismatched amounts but does not log them. Logging mismatches, abandoned confirmations, stale articles and latency is **planned** for the sprint.
