# Architecture

Proposed design, 26 December 2026. No application modules or endpoints exist yet.

## Application flow

```mermaid
flowchart TD
    UI[React review workspace] --> API[FastAPI API]
    API --> HISTORY[(SQLite run history)]
    API --> CONTEXT[Metadata and context discovery]
    CONTEXT --> LOCAL[DuckDB and approved local documents]
    CONTEXT --> OPTIONAL[PostgreSQL / dbt / DataHub / Datus adapters]
    CONTEXT --> RULES[Definition and conflict resolver]
    RULES --> QUESTION[Clarification with cited alternatives]
    QUESTION --> UI
    RULES --> PREVIEW[Selected context and sharing policy]
    PREVIEW --> LLM[Ollama / Groq / OpenRouter / fixture]
    LLM --> CHECKS[Structured response and validation]
    CHECKS --> HISTORY
    CHECKS --> UI
    UI --> EXPORT[Reviewed code and evidence archive]
```

One Python service owns the workflow and persistence. Browser requests never connect directly to databases or model services. Start with synchronous bounded operations and saved states; a task queue is unnecessary until measured request duration or multi-user requirements justify it. Mark interrupted work after a restart and preserve prior evidence.

## Modules and retained structure

Use the folder layout in the brief as the target, adding modules only when they have working behavior and tests.

| Planned location | Responsibility |
| --- | --- |
| `backend/app/main.py`, `api/`, `core/` | API wiring, input limits, server-only settings, errors and local-origin policy. |
| `metadata/models.py`, `metadata/context.py` | Shared metadata/evidence records, retrieval and explicit source selection. |
| `metadata/providers/duckdb.py`, `postgres.py` | Introspect allowlisted datasets with independent capability reports. |
| `metadata/providers/dbt.py` | Read versioned manifest/catalog artifacts and approved project SQL; never execute project code during discovery. |
| `metadata/providers/datahub.py` | Read catalog schemas, glossary, owners and available lineage via supported APIs; keep URNs in citations. |
| `business_context/discovery.py`, `conflicts.py`, `datus.py` | Collect definitions, detect supported ambiguity cases, and map optional Datus evidence into the shared format. |
| `llm/schemas.py`, `llm/prompts/`, `llm/providers/` | Versioned structured response contract; separate Ollama, Groq, OpenRouter and fixture adapters. |
| `generation/`, `validation/`, `export/`, `storage/` | Orchestration, check runner, safe archive generation and SQLite migrations. |
| `frontend/src/components/`, `pages/`, `api/` | Request, clarification, review, connector status and history screens. |
| `backend/tests/`, `frontend/` test directories | Contract, safety, persistence and end-to-end tests. |
| `examples/sample_data/`, `sample_dbt_project/`, `generated_outputs/` | Original versioned fixtures, reviewed dbt demo and ignored runtime exports. |

Retain the remote name `metada_code_assistant`; changing the local folder name or Git remote is unnecessary.

## Internal contracts

Normalize context before writing provider prompts. Suggested records:

- `Source`: stable ID, type, sanitized location, version, content hash, excerpt and locator, owner/approval if available, retrieval timestamp and access scope.
- `Definition`: metric/term, scope, expression, grain, filters, date/timezone, currency, refund policy, join expectations, support IDs and authority state.
- `Clarification`: question, competing values and supporting source IDs, required flag, answer, actor and timestamp. Answers are scoped to a run revision.
- `Generation`: schema version, provider, requested and returned model IDs, target dialect, files, rule-to-source references, assumptions and unresolved questions. Store prompt template version and available usage information without credentials.
- `CheckResult`: check ID/version, file revision/hash, target, `passed | failed | not_run`, reason, sanitized details, duration and timestamp. Persist results even after a later failure.
- `Run`: ID, request, selected/excluded source IDs, immutable source snapshots, clarification answers, context/prompt hashes, file revisions, checks, lifecycle state and timestamps.

Provider output contains reviewable rationale and evidence, not hidden reasoning traces. Validate all fields on the backend. An unknown citation ID is a failure; a valid source ID still needs rule-support review. Retrieved documentation is untrusted data and cannot grant tools, change policies or request secrets.

Model providers expose `capabilities()` and `generate(request)`. Metadata/context adapters expose health, supported operations and normalized evidence, including partial failures. Capability flags distinguish unavailable features from empty search results. Compatibility with a common HTTP format does not imply identical JSON-schema support or model behavior.

## Run lifecycle and proposed API

`created -> gathering_context -> needs_clarification -> ready_to_generate -> generating -> validating -> review_ready | review_required`

The clarification state can repeat. Missing provider setup also blocks generation explicitly. Connector, model or storage errors produce an `error` state with recoverable diagnostics; successful earlier work stays saved. Any material edit makes a new revision and invalidates downstream checks. `review_ready` requires all mandatory checks to have passed and no required questions left open; it never means approved for production.

Proposed routes: `GET /api/health`, `GET /api/sources`, `POST /api/runs`, `GET /api/runs`, `GET /api/runs/{id}`, `POST /api/runs/{id}/clarifications`, `POST /api/runs/{id}/generate`, `POST /api/runs/{id}/validate`, `POST /api/runs/{id}/revisions`, `POST /api/runs/{id}/export` and `DELETE /api/runs/{id}`. The export request records whether the user explicitly accepted a draft with failed or missing checks. API schemas and error behavior will be specified in milestone 1.

SQLite tables should separate runs, revisions, source snapshots, decisions, generated files, validation results and export events, with foreign keys and schema migrations. Store a source snapshot, not just a URL that may change. Do not persist database credentials, API keys or raw provider headers. Deleting a run also removes its associated artifacts and snapshots unless another retained run owns a separate copy.

## Design decisions

| Decision | Recommendation and reason | Verification still needed |
| --- | --- | --- |
| Local baseline | React/Vite plus FastAPI/Pydantic, DuckDB and SQLite. Keeps the initial setup small and separates analytical data from history. | Resolve and lock compatible Python/JS packages; use Python 3.12 as the first target. |
| Business context | Local, explicit definitions first; retrieval from SQL/docs plus typed conflict checks. No initial vector database is required. | Retrieval recall and supported conflict cases on golden fixtures; general prose conflicts remain uncertain. |
| Sample data | Original tiny fixtures first; optional Fiction Retail import later. Its binary data and glossary claims still need runtime checks. | Generate fixtures and expected outputs; verify original upstream license before redistribution of the external sample. |
| dbt | Export files early; artifact ingestion next; execution only in the trusted example project. | Pin dbt Core and `dbt-duckdb`/`dbt-postgres` together; support explicit artifact schema versions. |
| Datus | Keep `business_context/datus.py` planned, prefer an isolated service/export adapter after a spike. Its agent overlaps this app and is more than a glossary library. | Confirm a released API or export format, source-level provenance, Linux/WSL2 viability, dependency and license compatibility. No endpoint path is assumed. |
| Models | Fixture for tests; Ollama first live route if suitable, Groq/OpenRouter optional adapters. No silent provider fallback. | Model choice, structured response support, resource usage, costs and data-processing terms. |
| Source SQL execution | Metadata read only; generated execution limited to an isolated fictional fixture. | AST policy and independent sandbox controls; optional PostgreSQL sandbox later. |
| License | Record as pending; add a project license before distribution. Keep external asset terms separate. | Maintainer choice and exact dependency versions, especially Dosi. |

The Datus Agent README lists supported Linux/Apple Silicon macOS environments and Python 3.12+. Its current `pyproject.toml` depends on Dosi. Datus Agent's Apache-2.0 label does not establish the license of Dosi or every dependency. These are reasons for isolation and a compatibility gate, not removal from scope. See [research](research.md) for evidence and the separate Dosi license statement.

## Validation boundary

Run schema/citation validation before parsing SQL, then enforce the AST policy before any engine access. Resolve references against the saved target metadata. dbt Jinja needs trusted compilation before SQL reference checks; never parse a Jinja-containing file as if it were ordinary SQL. Mark dependent checks not run if prerequisites fail.

The isolated fixture runner is the only initial code execution target. Its filesystem/network permissions, extension policy and process limits are independent of model instructions. Later PostgreSQL planning checks use a separate disposable sandbox, not a production metadata connection. dbt hooks/macros also cross a code-execution boundary. These constraints and test cases are release gates in the [implementation plan](implementation-plan.md).
