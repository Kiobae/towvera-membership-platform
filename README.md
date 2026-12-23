# TowVera — Member Operations Portfolio Demonstration

TowVera is a self-contained, responsive front-end portfolio prototype for a fictional membership and roadside reimbursement operation. It is designed to demonstrate product thinking, operational workflows, data modeling, and front-end implementation.

## Run locally

1. Extract the project folder.
2. Open the `towvera` folder in Visual Studio Code.
3. Open `index.html` and select **Go Live** (VS Code Live Server), or open `index.html` directly in a modern browser.
4. The application stores demo changes in that browser's local storage. Use **Reset demo data** in the sidebar to restore the original sample dataset.

No build step, package installation, API key, or server is required for the browser demo.

## Included workflows

- Operations overview with member, claim, and reimbursement KPIs.
- Member directory with search, plan filtering, and clickable member account profiles.
- Nine synthetic members, including **Shawn** as the operations administrator and **Melissa Figueroa-salas** as a Premium member.
- Member profile summaries with plan, status, benefit availability, claim history, and reimbursement history.
- Claim creation and review, with membership status, documentation, annual claim-count, and unlocked-benefit checks.
- Reimbursement ledger with a demo-only mark-as-paid action.
- Analytics summaries, plan/loyalty configuration, and a sample provider directory.
- CSV export of the member directory.
- Browser-local persistence and reset-to-seed functionality.

## Technology and architecture

The working demonstration is plain HTML, CSS, and JavaScript. It uses `localStorage` as a lightweight browser-only persistence layer. The `openinsight/` directory contains illustrative BASIC+ starter logic and architecture notes to show a possible OpenInsight / BASIC+ / O4W direction. Those files are reference examples, not a compiled or deployed OpenInsight application.

## Demo data and limitations

All names, email addresses, providers, claims, amounts, statuses, and performance indicators are synthetic demonstration data. TowVera is not an active insurer, warranty, roadside assistance provider, or reimbursement program. The prototype does not provide real coverage, accept real claims, collect payments, verify identities, dispatch providers, or transfer money. A browser-local status change is not a payment.

Benefit, loyalty, cancellation, and reimbursement timing rules are illustrative product assumptions only. They are not legal terms or promises. Before any real-world launch, these rules would require legal, regulatory, actuarial, tax, privacy, security, and operational review. A production system would also require authenticated roles, server-side validation, durable database storage, audit logs, document storage, secure payment integrations, monitoring, backups, and a defined business calendar.

## Quality checks

- JavaScript syntax validated with Node.js (`node --check app.js`).
- Application is designed to run as a static site with no third-party JavaScript dependencies.
- Google Fonts are optional; the system font fallback remains usable offline.


## Brand assets
The `assets/` folder contains the TowVera emblem and browser favicon used by the interface. The emblem is an original visual concept created for this portfolio demonstration.

## Enhanced interactive edition

This edition adds editable plan configuration (monthly price, annual benefit and annual claim count), configurable loyalty thresholds, member utilization and claim-disposition analytics, a provider directory with add/edit/activate/pause actions, and a documentation-completion step for claims in review. Changes are saved in the browser's local storage under `tv-demo` and can be cleared with **Reset demo data**.

All records and actions remain synthetic and local to the browser. The demo does not create real memberships, submit real claims, dispatch roadside providers, process payments, or connect to a production database. BASIC+ examples remain starter references and require validation in the target OpenInsight environment.


## Scenario Lab

The Scenario Lab is an interactive, local what-if model for portfolio planning. It lets a reviewer vary active member count, Basic/Standard/Premium mix, monthly subscription prices, claim frequency per member, average approved claim amount, approval rate, per-member variable costs, fixed monthly operating costs, and reserve coverage months. Outputs recalculate in the browser, including monthly and annual subscription revenue, expected claims, approved claim costs, modelled contribution, claims-to-revenue ratio, plan mix, claim-volume stress cases (0.5x through 3x), break-even member estimate, and suggested claim reserve.

All outputs are directional scenario estimates using the entered assumptions. They are not forecasts, actuarial pricing, solvency analysis, legal coverage terms, or financial advice. The model excludes taxes, payment processing, chargebacks, acquisition costs, provider discounts, claim timing variation, fraud, and regulatory capital requirements. Scenario inputs are not written into the member ledger or plan configuration.

### Scenario Lab model notes
The Scenario Lab starts with illustrative assumptions rather than the earlier aggressive claim-volume example. Its default assumptions are intentionally visible and editable. The Monte Carlo panel samples claim frequency, approval rate and payout severity around the selected inputs to show sensitivity; the distributions are demonstration conventions, not estimates from observed TowVera experience. Do not use the displayed positive-scenario percentage as an actuarial forecast, underwriting basis, reserve certification or guarantee. Replace assumptions with credible claims, pricing, provider, acquisition, retention, tax, compliance and operating-cost data before making business decisions.


### Geographic towing-demand map

The Scenario Lab uses an actual geographic U.S. state map (including Alaska and Hawaii in their standard inset positions), rendered with D3 Geo and US Atlas state boundaries. The map boundary file is loaded from jsDelivr at runtime, so an internet connection is required for this visualization. State boundaries are from the public-domain US Atlas / Census-derived cartographic data. The towing-demand shading remains an illustrative 2017 household-spending proxy, not observed tow counts.


### State towing-spend estimate (educational scenario)

The state consumer-spending baseline is Esri's 2017 estimate series published by Stacker in 2018. The Scenario Lab applies a flat assumed 2.5% annual compound increase for nine years (2017 to 2026), or approximately 24.9% total, to illustrate nominal 2026-dollar values. This is not an observed state-by-state growth rate, a measured increase in tow frequency, or a current-year dataset. All states receive the same uplift, so their relative ranks remain unchanged. Statewide charge totals retain 2017 household counts and are therefore rough illustrations.


## Transparent Scenario Lab cost model
The Scenario Lab separates source-based benchmarks, estimates, placeholders and excluded expenses. Support payroll, cloud infrastructure, other fixed overhead, payment percentage, fixed transaction fee and unquoted vendor cost are independently editable. The displayed contribution is not net profit and excludes insurance, marketing, legal/regulatory, taxes, fraud/chargebacks, owner compensation and other costs listed in the in-app methodology notes.


### Current illustrative membership pricing
- Basic: $19.99/month
- Standard: $34.99/month
- Premium: $49.99/month

These are editable portfolio assumptions, not validated market prices or an offer of coverage. Annual benefit limits and eligible event counts are separate plan settings.
