# Test Plan

| ID | Scenario | Expected |
|---|---|---|
| T01 | Basic, month 1 | 1/6 of $200 unlocked |
| T02 | Standard, month 3 | $200 cumulative unlocked |
| T03 | Premium, month 6 | $600 cumulative unlocked |
| T04 | Request exceeds remaining dollars | Cap at remaining unlocked amount |
| T05 | Claim count limit reached | Block further approval |
| T06 | Inactive member | Block approval |
| T07 | Missing documents | Route to review; no SLA start |
| T08 | Duplicate receipt | Route to manual review |
| T09 | Loyalty usage 49.99% | Discount +10 points |
| T10 | Loyalty usage 50% | No change |
| T11 | Loyalty usage 75% | No change |
| T12 | Loyalty usage 75.01% | Discount −10 points |
| T13/T14 | Discount above 50 / below 0 | Clamp to boundary |
| T15 | Premium at 50% discount | approximately $25/month |
| T16 | $200 remaining contract payments | Cancellation estimate $100 |
| T17 | Friday SLA start | Weekend excluded |
| T18 | Export report | CSV reflects current demo members |

Manual checks: responsive layout, keyboard access, reset behavior, no real data, claim approvals update usage and reimbursement queue, rejected claims do not consume allowance.

## Cross-page consistency regression checks (2026-12-23)

| ID | Scenario | Expected |
|---|---|---|
| T19 | Member list price vs. billed price | List price equals Configuration plan price; billed price equals list price after member discount |
| T20 | Active vs. inactive account | Overview mix and Analytics MRR/utilization exclude inactive accounts; directory shows all accounts and active count |
| T21 | MRR reconciliation | Analytics MRR equals sum of actual monthly prices for active members only |
| T22 | Edit plan price in Configuration | Saved price appears in member list-price labels and Scenario Lab default/reset price |
| T23 | Navigation between all pages | Exactly one matching sidebar item is active and has `aria-current="page"` |
| T24 | 48-hour SLA starts Monday 9:00 a.m. | Deadline is the following Monday 5:00 p.m. (six 8-hour business days; absent holidays) |
| T25 | SLA starts Friday 4:30 p.m. | 30 minutes count Friday; remaining 47.5 hours continue from next business day at 9 a.m. |
| T26 | SLA crosses weekend / federal holiday | Weekend and observed federal holiday hours are excluded |
| T27 | Invalid reimbursement timestamp | Deadline displays an em dash rather than an invalid date |

QA note: JavaScript syntax and targeted calculation checks are run before packaging. The browser runtime should also be opened locally and checked in the user's browser because browser-based automation is blocked in this execution environment.

## Scenario Lab financial-model regression checks (2026-12-23)

| ID | Scenario | Expected |
|---|---|---|
| T28 | 5,000 members, 100% Basic at $19.99 | Monthly subscription revenue = $99,950 |
| T29 | 5,000 members × 0.035 submitted claims/member/month | 175 submitted claims/month |
| T30 | 175 submitted claims × 65% approval | 113.75 expected approved claims/month |
| T31 | 113.75 approvals × $300 average payout | $34,125 reimbursement cost; $6.825/member/month |
| T32 | 100% network use × $54.33 per dispatch | $6,180.04 dispatch cost; combined claim + dispatch = $8.061/member/month |
| T33 | 2.9% + $0.30 × 5,000 card payments | $4,398.55 processing cost |
| T34 | 5,000 members at 1,000 members/FTE and $5,325/FTE | 5 FTEs; $26,625 monthly support payroll |
| T35 | Three-month reserve | 3 × ($34,125 + $6,180.04) = $120,915.11 |
| T36 | 5,000-member example | Modeled contribution ≈ $28,371.41/month before excluded expenses; not net profit |
| T37 | Change average payout from $140 to $300 | Reimbursement/member/month updates from $3.185 to $6.825 |
| T38 | Change network utilization from 100% to 50% | Dispatch expense halves; reimbursement expense remains unchanged |
| T39 | Change member count from 1,000 to 5,000 | Support staffing steps from 1 to 5 FTEs at default capacity |
| T40 | Change plan benefit allowance | Member directory, rules, unlock schedule and claims eligibility use the same plan allowance |
| T41 | Reload browser after saving a custom plan price | Custom non-legacy price remains saved; known legacy defaults migrate to the current plan price |

Validation note: `node --check app.js` is run before packaging. Browser automation is blocked by the current execution environment; open the package locally in a browser and manually test each Scenario Lab input before treating this as production-ready.
