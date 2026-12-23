# Scenario Lab model validation example

This worked example is a deterministic arithmetic check, not a forecast or actuarial estimate.

## Inputs

- 5,000 active members; 100% Basic mix.
- Basic price: $19.99/month.
- Submitted claim frequency: 0.035 per member per month.
- Approval rate: 65%.
- Average approved reimbursement: $300.
- 100% of approved events assumed to use the TowVera network.
- Dispatch/network benchmark: $54.33 per dispatched event.
- Card processing: 2.9% of subscription revenue + $0.30 per member payment.
- Support staffing assumption: one FTE per 1,000 members; $5,325 loaded monthly cost per FTE.
- Cloud allowance: $250/month (estimate).
- Other fixed overhead: $0 placeholder pending quotes.

## Reconciliation

| Calculation | Formula | Result |
|---|---|---:|
| Subscription revenue | 5,000 × $19.99 | $99,950.00 |
| Submitted claims | 5,000 × 0.035 | 175.00 |
| Approved claims | 175 × 65% | 113.75 |
| Reimbursements | 113.75 × $300 | $34,125.00 |
| Dispatch/network | 113.75 × 100% × $54.33 | $6,180.04 |
| Card processing | $99,950 × 2.9% + 5,000 × $0.30 | $4,398.55 |
| Support payroll | 5 FTE × $5,325 | $26,625.00 |
| Cloud | Planning estimate | $250.00 |
| Total modeled expenses | Sum of modeled costs | $71,578.59 |
| Modeled contribution | $99,950 − $71,578.59 | $28,371.41 |
| Three-month reserve | 3 × (reimbursements + dispatch) | $120,915.11 |
| Reimbursement/member/month | $34,125 ÷ 5,000 | $6.825 |
| Claims + dispatch/member/month | ($34,125 + $6,180.04) ÷ 5,000 | $8.061 |

Rounding note: calculations retain full precision internally and display currency to two decimal places. The prior $3.19/member figure applied only to the earlier $140 average payout assumption; it is not correct when average payout is $300.

## Interpretation and limitations

The $28,371.41 is **modeled contribution before excluded expenses**, not net operating profit. The current model does not include verified customer acquisition, marketing, insurance, legal/compliance, taxes, chargebacks/refunds, fraud, owner/management compensation, accounting, licensing, provider minimums, or capital costs.

The $54.33 dispatch figure is an unweighted mean of three public fee examples with different service definitions. It is a temporary planning proxy, not a comparable vendor quote or negotiated TowVera rate. The one-FTE-per-1,000-members staffing ratio is an explicit workload assumption and must be validated against real contact volume and service hours. The $250 cloud allowance is an estimate, not a provider quote.
