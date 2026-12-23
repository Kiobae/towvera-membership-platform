# Final QA checklist

- JavaScript syntax validated with `node --check app.js`.
- Plan baseline reconciled: Basic $19.99 / $200 / 1 event; Standard $34.99 / $400 / 2 events; Premium $49.99 / $600 / 3 events.
- Member billed price rounds to cents before aggregation; MRR sums member-level cent amounts.
- Scenario Lab base case uses the same saved plan prices as Configuration.
- Support staffing model supports a zero-payroll owner-operated pilot using the payroll input/preset; staffing FTE count is zero when payroll is zero.
- Customer preview is a separate, labeled member-facing view and can switch among active synthetic accounts.
- Customer request creates a pending synthetic claim in browser-local data only.
- Existing sample data, BASIC+ starter files, and scenario documentation are retained.

Not validated: production security/authentication, real file upload, payment processing, dispatch integrations, legal coverage terms, database concurrency, and OpenInsight compilation/deployment. Browser end-to-end automation was not available in this QA run; use the included manual test plan before presenting as a live product.
