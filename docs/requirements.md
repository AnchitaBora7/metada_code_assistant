# Requirements

Planning baseline: 26 December 2026. Requirements below describe intended behavior, not completed features. All functional requirements are planned. Repository inspection, research and these documents are complete; integration operation is unverified.

## Problem, users and goals

An analyst can ask for monthly revenue, but table names alone do not explain whether revenue includes cancelled orders, taxes or refunds. A model can write valid SQL while answering the wrong business question. Engineers also need to know where a generated rule came from before adding it to a data project.

The intended users are analysts who can review a query, analytics engineers who maintain dbt models and learners working with fictional data. The goal is to help them produce a draft they can inspect, clarify, validate and export. The app cannot certify financial correctness or replace the owner of a business definition.

The first release is a local, single-user application. Shared hosting, authentication, team approvals, automatic deployment and production query execution are outside that release. They require separate design work before the server is exposed to a network.

## One complete example

1. A user selects the local retail dataset and asks, “Create a model showing monthly revenue by customer.” They choose DuckDB SQL or a dbt model for the selected target.
2. The app reads table and column metadata, relevant model SQL and a demo glossary. The context preview shows the exact selected excerpts, their locations and retrieval times.
3. One document defines revenue after refunds; an old SQL example uses order totals without refunds. The app shows both definitions and asks which one applies. It also asks about the month, currency and cancelled orders where those rules are missing. Generation waits until material questions are answered.
4. The user confirms the fictional demo rule: completed orders only, USD, order month in UTC, subtract refunds from the original order month, and omit customers without qualifying orders. This is a decision for this run, not a newly approved company policy.
5. The model returns draft SQL, citations and assumptions. The UI shows the files alongside the evidence. A source list alone is insufficient: a rule must point to a source excerpt or an explicit user decision.
6. Parsing and reference checks can pass. A business fixture can fail if a join doubles revenue. A PostgreSQL check is “not run” when no PostgreSQL connection is configured. Each check keeps its own result.
7. The user reviews or edits the files and downloads an archive containing code, evidence and validation results. Edits invalidate prior checks and require revalidation. History preserves the original request and each revision.

The [demo specification](demo.md) defines small hand-calculated expected results. Those rules and records are original fictional examples, not claims about DataHub's dataset.

## Components in plain language

| Component | Purpose | Required or optional in the local MVP? |
| --- | --- | --- |
| React with Vite | Browser screens for requests, clarification, code review, evidence and history. | Required application UI. |
| FastAPI with Pydantic | Python API and typed checks on requests, generated responses and saved results. | Required backend. |
| DuckDB | A local analytical database; no separate database server is needed for the small demo. | Required default data source and controlled fixture validator. |
| SQLite | Stores app history in a local file. Separately, Fiction Retail happens to be supplied as SQLite data. These must be distinct databases. | Required for app history; optional as an imported data source. |
| PostgreSQL | A server database commonly used by data teams. Supplies schemas and comments through a restricted connection; later supports isolated target checks. | Optional connector, retained in the delivery plan. |
| dbt | Organizes SQL transformations as model files, with documentation, dependencies and tests. Its JSON artifacts supply context; exports include SQL and model YAML. | dbt file export is required; live artifact ingestion and command execution are phased optional integrations. |
| DataHub Core | A self-hosted metadata catalog holding schemas, descriptions, glossary terms, owners and lineage. It describes databases; it does not provide a running retail warehouse. | Optional catalog connector. An offline fixture supports tests without running the service. |
| Datus | A separate data engineering agent with context and semantic capabilities. It may supply additional definitions and context through a versioned boundary. | Optional research-gated adapter; not required to resolve local demo rules. |
| Ollama | Runs a chosen language model locally. Model memory, license and hardware requirements vary. | Preferred first live provider if a suitable local model is available. |
| Groq | Hosted model inference accessed using a backend API key. Metadata leaves the machine. | Optional live provider. |
| OpenRouter | Routes requests to hosted models/providers through a common API. Downstream routing affects privacy and cost. | Optional live provider. |

At least one working live provider is required to call the product AI-assisted. A deterministic fixture provider is required for repeatable tests and an offline walkthrough, but must be visibly labelled as fixture mode. Users do not need all three live providers, PostgreSQL, Docker or DataHub to run the eventual basic demo. Official API references and compatibility findings are in [research](research.md).

## Functional requirements and acceptance tests

Each test describes a release criterion to implement later. No test in this table has been run against an application yet.

| ID | Required behavior | How it will be tested |
| --- | --- | --- |
| FR-01 | Accept a plain-English request, source selection, dialect and SQL/dbt output choice. Reject empty or oversized input clearly. | API boundary tests and browser submission test; selections survive page reload through the saved run. |
| FR-02 | Discover tables, columns, types and available descriptions from configured sources. Report connector errors and partial results. | Known DuckDB fixture schema matches discovered metadata; unavailable sources show errors rather than an empty-success state. Optional adapters get contract tests and separately labelled live checks. |
| FR-03 | Retrieve relevant existing SQL, documentation and terms with stable citations. Let users preview and exclude evidence. | Golden request retrieves expected revenue and customer excerpts within a context budget; excluded excerpts never reach the provider. |
| FR-04 | Identify missing definitions and incompatible definitions, and obtain clarification before generation. | Fixtures for missing revenue, gross/net conflict, different currencies and date grain enter `needs_clarification`; no model generation occurs until required answers are recorded. |
| FR-05 | Generate structured SQL or dbt files through the selected model adapter. Show real provider/model identity and fixture mode. | Shared provider contract tests reject invalid JSON, unsupported schema, unknown citation IDs, unsafe filenames, timeouts and truncated output. One opt-in live smoke test per claimed live provider. |
| FR-06 | Show rule-level sources, user decisions, assumptions and remaining limitations. | Every material rule references an included excerpt or decision; an unsupported model claim remains unverified and blocks a ready result. UI shows retrieval separately from actual rule support. |
| FR-07 | Record each validation as passed, failed or not run, with reason and evidence. | Tests cover valid SQL, unknown column, unsupported dialect, missing validator, timeout and no database connection; none of the latter silently becomes passed. |
| FR-08 | Validate safety, syntax and available references without running arbitrary SQL. Offer controlled fixture execution separately. | Reject multiple statements, writes, data-changing CTEs, external reads and unsafe functions. A known fixture catches join fan-out and refund errors. Permission tests verify denied side effects even when parser checks are bypassed. |
| FR-09 | Preview/edit files and export SQL, or dbt SQL plus YAML, with evidence and validation. | Inspect ZIP entries and contents; reject absolute paths, traversal and duplicate filenames. Edits produce a new revision and stale all previous checks. Failed checks are disclosed and require explicit draft export. |
| FR-10 | Store and reopen request, sources, clarifications, files and checks across restarts. | Persistence test saves and reopens a clarified run, compares source versions and results, then deletes it without exposing another run. Secrets are absent from stored records. |
| FR-11 | Make external metadata sharing explicit and keep API keys on the server. | Mock network transport proves no external call before opt-in and no call to a different provider after failure. Inspect payloads, logs and frontend build for seeded test secrets. |
| FR-12 | Provide understandable progress, errors and accessible review screens. | Browser flow covers generate, clarify, retry, edit, export and history; keyboard navigation and labelled status text work without relying on color. |

## Finding and resolving business context

Start with an allowlisted set of local documents, SQL and database metadata. DataHub adds glossary and ownership evidence; dbt artifacts add model descriptions and dependencies. Datus can add context only after its output is mapped to the same provenance format. Do not scan a user's whole disk or unrelated schemas.

Each excerpt needs a source ID, location (file lines or catalog entity/field), content snapshot, content hash, retrieval time and available owner, version and approval state. Keep credentials out of locations. A citation says where evidence came from; it does not prove that evidence is correct or current.

The initial resolver handles structured fields: metric expression, filters, grain, event date, timezone, currency, refunds and join cardinality. It flags absent required fields and competing values for the same scope. Existing SQL is evidence of prior practice, not automatically the authority. An explicitly approved rule can take precedence only under a configured policy whose choice remains visible. Conflicting approved rules still require clarification.

Free text may contain conflicts that neither keyword retrieval nor model assistance detects. Show this limitation and allow users to raise a question themselves. Do not advertise complete semantic conflict detection. User answers attach to the current request and source snapshot; editing a material answer creates a new revision. Approval of a shared definition is a separate future workflow.

## Validation and safe handling

Checks include response schema, citation integrity, SQL policy, dialect parsing, table/column resolution, dbt file structure, optional sandbox planning and controlled business examples. Scope each check to a file revision and target. A green parser check does not establish business correctness or production readiness.

“Passed” means a named check actually completed successfully. “Failed” means it ran and found a problem or encountered an error, including a timeout. “Not run” means it was skipped, unavailable, unsupported or blocked by an earlier check, with the reason recorded. No aggregate green status is allowed when required checks are missing. Even a fully checked result remains a reviewable draft.

Generated text is untrusted. Use a dialect-aware SQL AST allowlist; string matching and `SELECT` prefixes are insufficient. Reject multiple statements and all writes, administrative statements, data-changing CTEs, external file/network reads, extension loading and unapproved functions. Enforce permissions and resource limits independently of the parser. No automatic repair-and-execute loop.

The initial app never executes generated SQL against a user's source database. Metadata connections use accounts limited to approved schemas and metadata access. A later execution sandbox uses a separate low-privilege account, restricted functions, no external access, statement timeout and memory/row limits. PostgreSQL `EXPLAIN` is not a universal safety boundary: only consider it after policy checks in that sandbox; never use `EXPLAIN ANALYZE` automatically. DuckDB fixture execution needs an isolated worker with extensions and external access disabled. dbt commands and user-supplied macros/hooks can execute code; do not run arbitrary uploaded projects.

Keys live in backend environment variables or a secret store. Never return them to the browser, put them in `VITE_*` variables, log authorization headers or include them in history/export. Ignore `.env`, database files and generated runtime artifacts. Redact connection strings in errors. Keep the first server bound to loopback.

## Privacy, costs and limitations

Schemas, column names, SQL literals and documentation can reveal confidential information even without table rows. Before an external call, show the chosen provider/model and selected excerpts, strip secrets and avoid row samples by default. A user must opt into external processing. OpenRouter also needs an explicit downstream routing policy. Check the selected provider's current retention, training and regional-processing terms before sensitive use; this planning work does not verify them. No automatic cloud fallback from Ollama.

History stores prompts and evidence locally and can itself be sensitive. Give users delete controls, protect files with OS permissions and exclude them from Git. SQLite is not encrypted by default. Shared accounts, encrypted storage, retention enforcement and access controls need further work before team use.

Local execution still costs disk space, memory and electricity. Hosted providers can charge per token and impose rate limits; retries can increase cost. Configure token/context limits and bounded retries, and check current pricing rather than promising a permanent free tier. DataHub adds Docker/service resource needs; PostgreSQL can add hosting cost. The small demo avoids those requirements. See [setup](setup.md) for the machine findings.

Metadata can be stale; dialects differ; a valid join can multiply rows; dbt compilation does not verify a business rule. Tests cover selected examples, not every future request. Model quality and resource needs must be measured using the selected model and fixture set.

## Status, decisions and comparison

Implemented now: Git clone/inspection, requirements, architecture, research, setup findings, demo specification, implementation plan and safe configuration placeholders. Not implemented: UI, API, adapters, sample fixtures, generation, validation, persistence or export. Unverified: live provider access, model suitability, database connectivity, binary Fiction Retail contents, dbt compatibility, DataHub deployment and Datus integration. Milestones in [implementation-plan.md](implementation-plan.md) control those claims.

Possible distinguishing feature: a review packet that links individual business decisions to source excerpts and to validation results, and keeps missing checks visibly separate from passed checks. This is a product hypothesis, not a novelty claim or a measured advantage.

| Existing approach | Documented overlap | Proposed emphasis and honest limit |
| --- | --- | --- |
| [Datus Agent](https://github.com/Datus-ai/Datus-agent) | SQL/data engineering agent with context, validation and semantic capabilities. | Focus on a small file review/export flow; substantial overlap exists and Datus integration may duplicate work. No comparative benchmark yet. |
| [DataHub Analytics Agent](https://github.com/datahub-project/analytics-agent) | Natural-language analytics grounded in DataHub, with SQL, results and charts. | Emphasize generated SQL/dbt artifacts and recorded clarification/check evidence. Do not infer that the other tool lacks those features without testing. |
| [dbt](https://docs.getdbt.com/reference/artifacts/dbt-artifacts) | Models, documentation, tests and machine-readable artifacts. | Consume that context and propose files before human review. This app is not a replacement for dbt's build/test workflow. |

The comparison is based on documentation reviewed on 26 December 2026, not hands-on evaluation. Remaining design choices are tracked in [architecture](architecture.md), including dependency versions, the Datus boundary and project licensing.
