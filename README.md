# Metadata Code Assistant

Turn a plain-English data request into reviewable SQL or dbt files using database metadata, existing SQL and documented business definitions. Each proposed result should explain its sources, unresolved questions, assumptions and validation evidence.

**Status: planning baseline, 26 December 2026.** The application is not implemented or runnable yet. This first step inspects the repository, researches compatibility, defines requirements and lays out the implementation. No AI calls, database ingestion or generated-code execution have been performed.

## Start here

- [Requirements and acceptance tests](docs/requirements.md)
- [Architecture and design decisions](docs/architecture.md)
- [Implementation plan](docs/implementation-plan.md)
- [Local setup and environment findings](docs/setup.md)
- [Planned demonstration](docs/demo.md)
- [Sample data and integration research](docs/research.md)

The proposed stack is React/Vite, FastAPI/Pydantic, DuckDB for the first local analytical dataset and SQLite for application history. PostgreSQL, dbt, DataHub Core, Datus, Ollama, Groq and OpenRouter remain in scope, with delivery phases and compatibility gates documented above.

The first demo will use a small, original fictional retail fixture with explicit demo rules. DataHub's Fiction Retail sample remains an optional integration dataset; it is a SQLite database with catalog setup scripts, not a ready PostgreSQL/dbt environment.

## Repository

Cloned into `C:\my_projects\metadata_code_assistant` from [AnchitaBora7/metada_code_assistant](https://github.com/AnchitaBora7/metada_code_assistant). The remote's spelling is intentional. Initial inspection found only `.gitattributes`, at commit `1801aef`. Existing Git configuration and that file were preserved. No commits or pushes were made as part of this planning step.

## Secrets and license

Real configuration belongs in an ignored `.env` or a secret store. Never place API keys in frontend variables, source control or exported runs. The [.env.example](.env.example) contains proposed variable names only; there is no configuration loader yet.

A project license has not been selected. Add `LICENSE` before distributing application code or publishing sample assets, and record third-party licenses separately. Datus Agent and its Dosi dependency need separate license checks; see [research](docs/research.md).
