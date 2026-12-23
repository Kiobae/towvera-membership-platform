# Business Rules v1.0

## Plans
| Plan | Base monthly price | Annual reimbursement package | Maximum approved claims/year |
|---|---:|---:|---:|
| Basic | $19.99 | $200 | 1 |
| Standard | $34.99 | $400 | 2 |
| Premium | $49.99 | $600 | 3 |

## Six-month benefit unlock
All plans use the same cumulative pace: month 1 = 1/6, month 2 = 2/6, month 3 = 3/6, month 4 = 4/6, month 5 = 5/6, month 6 onward = 100%. Dollar amount is based on plan annual package. The amount is cumulative, not a new monthly grant.

`unlocked_cap = annual_package * min(completed_membership_months / 6, 1)`

`remaining_cap = max(0, unlocked_cap - approved_annual_usage)`

Approved amount is the lesser of requested amount and remaining cap. Claim count is a separate hard limit. Approval is blocked if membership inactive, required documents incomplete, duplicate receipt suspected, no unlocked allowance remains, or annual claim count reached.

## Reimbursement target
48 business hours after approval and receipt of complete documentation; weekends excluded. Production calendar must define holidays, timezone, cutoff times, failed payments, and pauses.

## Loyalty
At each completed membership-year review: under 50% dollar allowance used => +10 percentage points; 50% through 75% inclusive => unchanged; above 75% => −10 percentage points. Clamp discount to 0–50%. Premium at 50% discount is approximately $25/month. Store immutable annual review history.

Prototype interpretation: the 50% test is dollar allowance usage. Whether unused claim-count capacity must also be required is still a policy decision.

## Early cancellation
Estimate = 50% of scheduled contract payments remaining in annual term. No automatic fee collection. Contract wording, applicable laws, grace periods, refunds, and enforceability require qualified legal review before real-world use.

## Remaining policy questions
- Does loyalty qualification also require unused claim-count capacity?
- Do benefit unlocks restart after renewal or plan changes?
- Do unused annual benefits carry over?
- Define complete business calendar for 48-hour SLA.
- Define annual reset and claims incurred near term boundaries.
