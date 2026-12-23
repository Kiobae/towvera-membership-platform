# TowVera release notes — Interactive visual edition

## Included
- Premium navy / violet visual identity and TowVera emblem.
- Shawn shown as operations administrator.
- Melissa Figueroa-salas included as a Premium demo member.
- Clickable member rows with profile, benefit, claim and reimbursement summaries.
- Member search and plan filtering.
- Claim creation, approval and rejection with membership, benefit and claim-count checks.
- Review-state documentation completion action.
- Reimbursement ledger with demo mark-paid action.
- Analytics for membership mix, claim disposition, estimated MRR and member utilization.
- Editable Basic, Standard and Premium plan price, annual allowance and claim-count settings.
- Editable loyalty thresholds, adjustment and maximum discount settings.
- Provider directory with add, edit, activate and pause actions.
- Browser-local persistence and reset controls.

## Validation performed
- JavaScript syntax check passed with Node.js `--check`.
- ZIP archive integrity check passed.
- Full end-to-end browser interaction testing and OpenInsight compilation have not been performed.

## Important boundaries
This is a portfolio demonstration with synthetic data. It is not a live roadside assistance or reimbursement product. It has no payment processor, identity provider, provider dispatch integration, production database, or legally reviewed member contract. BASIC+ files are illustrative starter references, not a compiled or verified OpenInsight deployment.

## Scenario Lab financial model refinement
- Replaced the high-claim-frequency default with a clearly labelled illustrative planning baseline: 1,000 members, 50/35/15 plan mix, $19.99/$34.99/$54.99 monthly prices, 0.035 submitted claims per member per month, 65% approval assumption, $140 average approved payout, $4.50 other variable cost per member, 3% payment processing and $15,000 monthly fixed costs.
- Corrected membership mix display so normalized percentages always total 100%.
- Corrected scenario pricing so the entered plan prices drive revenue calculations.
- Added payment processing costs, contribution-based break-even estimate and a 3-month claims reserve default.
- Added an illustrative 5,000-outcome Monte Carlo sensitivity view with explicit uncertainty ranges. It is not calibrated to TowVera historical claims and must not be presented as a forecast or probability of real-world profitability.
- Added explanatory notes that claim frequency, payout severity, operating expenses and legal/compliance costs require validation before commercial use.


## Scenario Lab repair edition
- Added the missing Rhode Island grid coordinate; previously this caused the state-map render to throw before the map HTML was committed.
- Protected map tile rendering against missing coordinates so a single state cannot blank the entire map.
- Ensured sidebar active state and aria-current are updated before scenario initialization.
- Made the 5,000-outcome sensitivity simulation deterministic for identical assumptions.
- Scenario stress-test, percentile, and break-even outputs now initialize after map rendering succeeds.

## Geographic map update
- Replaced the hexagonal state cartogram with a true geographic U.S. map using state boundary polygons.
- Added Alaska and Hawaii in geographic inset positions, state labels, hover details, keyboard selection, and selected-state highlighting.
- Map boundary geometry loads from the US Atlas public dataset via jsDelivr; an internet connection is required.

## Geographic map label and data-vintage update
- Removed the map-label area cutoff so all 50 state abbreviations render.
- Added compact label sizing and leader-line offsets for small Northeast/Mid-Atlantic states.
- Clarified that the consumer towing-spend layer is based on 2017 estimates, the latest comparable 50-state consumer-spend series located.
- Added a separate reference to 2023 U.S. Census County Business Patterns (NAICS 488410), which provides newer towing-industry establishment, employment and payroll measures by state. These are provider-supply indicators and must not be represented as actual tow counts or consumer towing spend.

- Returned the state consumer-spending map to the 2017 baseline and added a clearly labeled educational 2026-dollar illustration using an assumed 2.5% annual compound uplift for nine years (+24.9% total). This is not observed state-specific growth; all states receive the same uplift and rankings are unchanged.

## Scenario Lab cost-model and map-label refinement
- Restored all 50 state abbreviations; tiny Northeast states use offset callouts and leader lines.
- Set unquoted per-member vendor costs to $0 by default rather than presenting an unsupported $4.50 as factual. The input remains editable.
- Modeled Stripe's published U.S. online-card fee as 2.9% of subscription revenue plus $0.30 per member payment.
- Replaced the unsupported $15,000 fixed-cost default with a lean ~$5,350/month pilot baseline: one fully loaded customer-support FTE benchmarked to BLS wage/compensation data plus a rounded ~$25 cloud reference.
- Added source notes and an explicit list of excluded costs; model contribution is not net profit.
- Added suggested capped member-benefit tiers to balance customer value with predictable claim exposure; requires legal review and provider validation.


## Scenario Lab transparency update
- Split monthly fixed operating costs into editable support payroll, cloud infrastructure, and other fixed overhead.
- Exposed both the percentage and fixed per-transaction payment-processing assumptions.
- Displayed each cost component in the monthly operating picture and a live fixed-cost total.
- Added source/estimate/placeholder/excluded classifications and a formula for the loaded support-payroll benchmark.
- Increased geographic state-label contrast and size; all 50 state abbreviations are driven from the complete 50-state FIPS mapping.
- Corrected contribution-per-member break-even math to use the editable fixed transaction fee.

## Scenario Lab v3 — vendor benchmark and map hover fix
- Replaced the $0 unquoted vendor placeholder with an editable $54.33 per approved dispatch planning benchmark: simple unweighted mean of publicly posted $25, $39, and $99 dispatch fees from Tow4Tech, RoadsideMASTERS, and Road Rescue Network.
- Clarified that the three commercial programs differ and the mean is a transparent directional proxy, not a negotiated TowVera quote.
- Dispatch/network fees now scale with approved events rather than being charged to every member every month.
- Added the exact expected reimbursement cost calculation: 0.035 submitted claims/member/month × 65% approval × $140 average payout = $3.19/member/month. The separate dispatch fee estimate adds about $1.24/member/month at baseline.
- Updated claim ratios, stress tests, break-even unit economics, and reserve planning to include dispatch fees.
- Fixed U.S. map state labels disappearing after hover: hover no longer raises state paths above the label layer. Increased label legibility.


## Pricing update
- Standardized all customer-facing plan prices, Scenario Lab defaults and reset values to Basic $19.99/month, Standard $34.99/month and Premium $49.99/month.
- Added migration for previously saved demo defaults ($15/$25/$40 and the earlier $19.99/$34.99/$54.99 set) so returning browsers receive the new baseline while retaining custom prices.
- Annual benefit allowances and claim-count limits remain unchanged: $200/1 claim, $400/2 claims and $600/3 claims.
- Updated the 50% Premium loyalty illustration to approximately $25/month.

## 2026-12-23 — Cross-page consistency and operations QA pass

- Member directory and member profile now show the published plan price alongside the actual billed price and loyalty discount.
- Overview membership mix now counts active memberships only; the member directory separately identifies active members and total accounts.
- Analytics MRR and benefit-utilization calculations use active members only, and the MRR definition is displayed in the interface.
- Scenario Lab default and reset prices now inherit the saved plan prices from Configuration, so plan-price edits carry into the model.
- Navigation selection is refreshed on every page render and exposes `aria-current="page"` for the active destination.
- Reimbursement target deadlines now count 48 working hours inside 9 a.m.–5 p.m. local business days, Monday–Friday, excluding observed U.S. federal holidays. Partial final business hours are handled rather than rounded up.
- Policy copy explains the local-time business-hour convention and flags remaining production policy decisions.

## 2026-12-23 — Scenario Lab financial-model correction and plan consistency

- Reconciled all plan displays to one baseline: Basic $19.99 / $200 annual benefit / 1 event; Standard $34.99 / $400 / 2 events; Premium $49.99 / $600 / 3 events. Legacy demo allowances of $250/$500/$750 are migrated to $200/$400/$600, while user-edited non-legacy prices and allowances are preserved.
- Corrected the claim-cost-per-member display: reimbursement cost is submitted frequency × approval rate × average approved payout. With 0.035 claims/member/month, 65% approval and a $300 payout, reimbursement cost is $6.83/member/month—not $3.19. The $3.19 figure only applied to the earlier $140 payout assumption.
- Added a separate editable share of approved events using TowVera's network. Dispatch fees are now applied only to that share, rather than silently assuming every approved claim incurs a network fee.
- Replaced flat one-role payroll with a transparent planning model: one support FTE per 1,000 members at $5,325 loaded monthly cost per FTE. This ratio is explicitly labeled as an illustrative workload assumption, not a BLS standard.
- Increased the cloud allowance from $25 to $250/month and relabeled it as an estimate, not an AWS-derived quote or production hosting budget.
- Renamed the reserve to a three-month claims-plus-dispatch reserve and included both reimbursement and modeled network fees.
- Added separate reimbursement cost/member and combined claims-plus-dispatch cost/member metrics.
- Updated break-even calculations to account for stepwise staffing additions; stress tests and Monte Carlo sensitivity now include dispatch incidence and scaled support staffing.
- Explicitly labeled the result as modeled contribution before excluded expenses. Net profit is not calculated because marketing, insurance, legal/compliance, taxes, chargebacks/refunds, fraud, owner compensation, accounting, licensing and capital costs are not yet validated or included.
- Rewrote methodology notes so claim-cost math is formula-based rather than hard-coded to the previous $140 payout example.


## Customer experience and final QA refinement
- Added a customer-facing portal preview with a sample-member switcher, membership summary, graduated benefit balance, claim-count balance, request submission, and request history. The preview is clearly labeled as synthetic and disconnected from real services or payments.
- Added a one-click return to the operations dashboard; the customer preview hides internal navigation and operations controls.
- Standardized MRR aggregation to round each member's billed monthly subscription to cents before summing, eliminating one-cent cross-page discrepancies.
- Customer claim requests create pending synthetic records visible in the operations claims queue; they do not trigger a real claim, dispatch, or payment.
