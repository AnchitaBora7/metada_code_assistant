# Implementation plan

The brief's first requested step is the planning baseline. That step is complete. All implementation milestones below are pending; check boxes are delivery gates, not claims of working code. Preserve the proposed integrations and record any future scope change in the architecture decision table.

## Milestone 0 — Repository and requirements

- [x] Inspect the workspace and Git configuration before changes.
- [x] Clone the requested repository into the empty workspace, preserving its existing file and remote.
- [x] Research Fiction Retail, Datus and provider compatibility with traceable sources.
- [x] Write requirements, architecture, setup findings, demo and this implementation plan.
- [x] Add ignore rules and a credential-free proposed environment template.

Verification for this milestone: inspect changed files, validate Markdown links and whitespace, check ignore behavior with representative secret/runtime paths, and confirm there are no commits or pushes. No application tests apply to a documentation-only baseline.

## Milestone 1 — Typed backend and original fixtures

- [ ] Add `backend/pyproject.toml`, resolve/lock Python 3.12 dependencies, and create the FastAPI/Pydantic configuration and API skeleton.
- [ ] Build original CSV fixtures and explicit definition records matching [demo.md](demo.md), with provenance and a chosen distribution license.
- [ ] Implement DuckDB metadata discovery and allowlisted document/SQL retrieval. Add source preview/exclusion and partial-failure records.
- [ ] Add SQLite migrations and immutable run/revision/source/check storage, including deletion and restart handling.
- [ ] Define API schemas and consistent validation, timeout and missing-resource errors.

Exit gate: FR-01/02/03/10 API and persistence tests pass. Metadata matches the known schema; source exclusions are honored. No live AI or production SQL is needed. Update setup with commands that were actually exercised.

## Milestone 2 — Context decisions and structured generation

- [ ] Implement typed missing/conflicting definition checks and the clarification lifecycle.
- [ ] Implement fixture model adapter and versioned generation schema, with citation and filename integrity checks.
- [ ] Add Ollama as the first live adapter, using a model selected after checking hardware, license and schema-response behavior.
- [ ] Add Groq and OpenRouter adapters with explicit opt-in, context preview, provider-specific capability checks, bounded retries and no silent provider fallback.
- [ ] Save source snapshots, decisions, provider/model IDs, prompt version and available usage; sanitize errors and logs.

Exit gate: FR-04/05/06/11 pass in deterministic tests. Clarification blocks generation. Invalid output, unknown citations, provider failure and malicious source text are covered. Claim a provider as live only after its opt-in smoke test; missing credentials leave it unverified and do not block offline development.

## Milestone 3 — Validation and artifact export

- [ ] Add dialect parsing, reference resolution and AST safety policy with independent sandbox permission controls.
- [ ] Record passed/failed/not-run checks with exact revision, target and reason.
- [ ] Run controlled business fixtures in an isolated DuckDB worker. Catch refund allocation, duplicate joins, unsupported currencies and wrong grain.
- [ ] Generate SQL and dbt SQL/YAML files; validate YAML and approved template structure. Never execute uploaded dbt projects during ingestion.
- [ ] Build archives containing files, provenance, decisions and check results with safe paths and secret exclusion.

Exit gate: FR-07/08/09 pass. Malicious statements, data-changing CTEs, external reads, path traversal, timeout and stale validation tests pass. The demo's USD 80/60 results match independently written expectations. Missing validators are visibly not run. A draft export cannot imply complete validation.

## Milestone 4 — Review UI and complete local demo

- [ ] Add React/Vite frontend with request/source setup, clarification, code/evidence/check review and persistent history screens.
- [ ] Support revision editing, revalidation, draft acknowledgement, archive download and run deletion.
- [ ] Add keyboard-accessible controls, textual statuses, recoverable errors and a prominent fixture/live mode label.
- [ ] Exercise the complete demo from a clean checkout and record working startup, build and test commands.

Exit gate: FR-12 and end-to-end tests cover submit, clarify, generate, inspect checks, edit, export and reopen after restart. Backend tests and frontend build pass. At least one real provider must be verified before describing the release as AI-assisted; an offline-only build is labelled accordingly.

## Milestone 5 — PostgreSQL, dbt and DataHub integrations

- [ ] Implement PostgreSQL schema/comment discovery with a restricted role and an explicit schema allowlist. Test permissions and connection failures.
- [ ] Import approved dbt artifacts and SQL with supported schema versions. Pin dbt Core plus adapters; create a trusted sample dbt project and run its compile/build/tests only in the fictional sandbox.
- [ ] Add DataHub read connector for schemas, glossary, ownership and available lineage, with URN citations and partial-result behavior.
- [ ] Verify Fiction Retail's upstream license and binary contents, pin a download revision, and prepare an optional DataHub recipe. Do not bundle unverified assets or assume PostgreSQL/dbt files exist upstream.
- [ ] If needed, add a separate explicit SQLite-to-DuckDB or PostgreSQL import process and test type/date/money conversions.

Exit gate: shared adapter contract tests plus opt-in live smoke tests against disposable environments. Fixture-backed tests do not count as live verification. Optional PostgreSQL planning/execution checks remain not run until the separate sandbox and permissions are tested.

## Milestone 6 — Datus spike and release readiness

- [ ] Select a released Datus version and supported deployment; inspect its actual dependency licenses, especially Dosi.
- [ ] Demonstrate read/context retrieval without granting SQL execution, shell or write tools; prove source-level provenance can be preserved.
- [ ] Implement the adapter behind a feature flag and shared contract tests if the spike succeeds. Otherwise document the exact unsupported interface or compatibility problem and retain the planned adapter boundary.
- [ ] Revisit overlap with Datus and DataHub Analytics Agent using hands-on comparison; evaluate the proposed review packet using the same fixture tasks.
- [ ] Finish dependency/version, license, privacy and resource documentation before distribution. Add authentication and stronger isolation before considering shared hosting.

Exit gate: record implemented, planned and unverified features separately; never silently replace an integration or count a mocked result as a live service test.

## Test strategy

Use `pytest` for conflict resolution, generation schema, metadata contracts, persistence, validation and export. Exercise genuine boundaries and expected business results rather than duplicating implementation logic. Use a frontend test runner for interactive review state and a browser tool for the full flow. Separate deterministic fixtures from live integration tests, which should be opt-in and report missing prerequisites explicitly. Use temporary/disposable databases, never personal or production data.

After every milestone, update this checklist and the other documents with commands run, outcomes and known limits. Do not commit secrets or push unless the user explicitly asks.
