# Architecture

Target design:

Browser (XHTML + JavaScript) → O4W forms/reports/dashboards and AJAX → OECGI / OEngineServer → OpenInsight application → BASIC+ services → native OpenInsight tables and audit records.

Modules: Member Operations, Plans & Billing, Claims Intake & Adjudication, Reimbursements, Loyalty Pricing, Provider Network, Analytics, Administration & Audit.

Roles: Member (own account), Claims Specialist (review), Claims Supervisor (approve/reject), Finance Operator (payment outcomes), Administrator (configuration/users), Audit Reviewer (read-only). Enforce permissions on the server; hiding controls in browser is not authorization.

The included browser prototype uses localStorage and synthetic records. Replace these operations with O4W endpoints and server-side BASIC+ routines in the actual OpenInsight environment. Never trust client-supplied benefit amounts or eligibility decisions.
