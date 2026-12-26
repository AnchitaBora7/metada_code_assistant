# Planned demo

This is an acceptance scenario for future implementation, not a demo that can be run today. No fixture data, dbt project, generated files or application screens have been implemented yet.

## Original fictional fixture

Create `customers`, `orders`, `order_items` and `refunds` as versioned CSVs, then load them into a disposable DuckDB database. Use money in integer cents and timestamps in UTC. Customer `C001` has the orders below; customer `C002` has none.

| Order | Customer | Order timestamp (UTC) | Status | Currency | Total cents |
| --- | --- | --- | --- | --- | --- |
| O100 | C001 | 2026-01-10T10:00:00Z | completed | USD | 10000 |
| O101 | C001 | 2026-01-15T11:00:00Z | cancelled | USD | 5000 |
| O102 | C001 | 2026-02-05T09:00:00Z | completed | USD | 6000 |

Give O100 two line items, 7000 and 3000 cents, to expose accidental order-total duplication after an item join. Give O101 and O102 one item each matching their order totals. Add one refund for O100: 2000 cents, issued 2026-02-02T10:00:00Z. All totals in this fixture exclude tax and shipping, and include any discounts. No foreign exchange conversion is implied.

Add an app-authored finance document defining revenue after refunds and a deliberately incompatible legacy SQL example that includes all orders without subtracting refunds. Mark both as demo evidence with version and line locations. Neither source is inferred to be authoritative. Remove the currency/time/refund-allocation fields in a second variant to test missing definitions.

## Walkthrough

1. Start in fixture mode with a clear “deterministic demo” label. Select the original retail data and documents. Submit: “Create a model showing monthly revenue by customer.”
2. Open the context preview. Show schema metadata, source locations and the competing revenue excerpts. Exclude an unrelated document and verify that it is absent from the generation context.
3. Show the conflict and clarification screen before code generation. Choose the finance definition and explicitly confirm: completed orders only; order month in UTC; USD only; subtract refunds in the original order month; no rows for customers without qualifying orders. Record the answer as a run-scoped user decision.
4. Generate a DuckDB SQL draft. Show which rule uses which source/answer, and show assumptions separately. Convert cents to decimal currency only after aggregation. Avoid adding customer email or other unused columns to the context/output.
5. Inspect validation results: response schema, citations, SQL policy, syntax, reference resolution and controlled fixture result checks. PostgreSQL planning is not run because no PostgreSQL sandbox is configured.
6. Switch output to dbt in a separate revision/run. Export `models/monthly_revenue_by_customer.sql` using trusted source definitions and accompanying `models/schema.yml`. dbt compile/build/tests are not run until the trusted example project, dependencies and sandbox exist. Do not show them as passed merely because YAML is valid.
7. Edit SQL to introduce a bad join. The UI marks earlier results stale; revalidation fails on the expected totals. Correct it, revalidate and export the reviewed revision with evidence and checks. Reopen the run after restarting the app.

The intended expected results under the confirmed fictional rule are:

| Month | Customer | Currency | Revenue |
| --- | --- | --- | --- |
| 2026-01-01 | C001 | USD | 80.00 |
| 2026-02-01 | C001 | USD | 60.00 |

January is 100.00 minus the 20.00 refund; the 50.00 cancelled order is excluded. The refund is assigned to January by the explicit demo decision despite occurring in February. Customer C002 has no output rows. Write the expected result independently of the generator so the test can catch a wrong formula.

## Failure demonstrations

| Scenario | Expected behavior |
| --- | --- |
| No definition of revenue | Ask for the required business definition; do not guess a confirmed rule. |
| Finance and legacy definitions disagree | Show both with citations; require a decision. |
| Non-USD order with no conversion policy | Ask whether to split/filter currency or supply an approved conversion rule. |
| Unavailable DataHub | Show connector failure and incomplete context. Continue only after the user explicitly excludes it or restores it; never pretend it returned no relevant terms. |
| Provider malformed JSON or timeout | Save an error with sanitized details and a bounded retry option. Never switch providers silently. |
| Hallucinated column/citation | Fail the relevant check and keep the file a draft. |
| No dbt executable or unsupported artifact version | Record related checks as not run with the reason. |
| Unsafe SQL or external file read | Fail policy validation; downstream execution is not run. |
| Edited file after passing checks | New revision, prior checks stale; export discloses current validation state. |

The future export packet should contain generated files plus `evidence.json`, `validation.json` and a short README stating provider mode, decisions, assumptions and missing checks. Include no secrets or source table rows by default. A reviewer must be able to understand the packet without access to the running app.

For the optional Fiction Retail/DataHub profile, use its actual discovered metadata and new user-confirmed definitions. Do not reuse these expected results or claim that our original fixture's rules are supplied by the external dataset.
