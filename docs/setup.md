# Local setup

Status as of 26 December 2026: documentation and planning only. There is no backend package, frontend package, lockfile or server to start. Do not run hypothetical `pip install -e backend` or `npm run dev` commands yet.

## Inspected repository

The initially empty `C:\my_projects\metadata_code_assistant` directory was not inside a Git repository. Cloned the user-specified repository into that directory. The clone is on `main`, with `origin` set to `https://github.com/AnchitaBora7/metada_code_assistant.git`; initial commit `1801aef` contained only `.gitattributes`. No `AGENTS.md` was found in the inspected workspace or parent locations.

The initial network-restricted clone failed; a permitted retry completed. Git configuration and remote were preserved. No credentials were printed, no dependencies installed, and no commits or pushes made.

## Environment findings

| Tool or service | Observed | Meaning |
| --- | --- | --- |
| Git | Clone, status and remote inspection succeeded. | Repository access works for this task. |
| Node / npm | `v24.19.0` / `11.17.0` reported. | Frontend tools available; package compatibility is not tested. Use `npm.cmd` in PowerShell if its script wrapper is restricted. |
| Plain `python` | WindowsApps command failed to execute. | Do not rely on this alias. |
| Python via uv discovery | `uv --no-cache python list --only-installed` found Python 3.12.13 and newer runtimes. | Python 3.12 is the proposed first backend target; no virtual environment has been created. |
| Python 3.12 executable | Direct `--version` reported Python 3.12.13. | A usable interpreter executable exists; project dependencies remain untested. |
| uv | Command available. Default-cache access was denied in the sandbox; `--no-cache` discovery worked. | Use a workspace cache when implementing here; no installation is needed for planning. |
| Ollama | CLI reports `0.40.23`. | CLI presence is verified. Models, inference readiness and hardware capacity are unverified. |
| Docker | No executable found on the inspected PATH. | DataHub setup remains unverified; this does not prove Docker is absent from the machine. |
| PostgreSQL, dbt, DataHub, Datus, hosted AI | No live connection or runtime test attempted. | No compatibility or availability claim yet. |

## Preparation for implementation

Use Python 3.12 for the first backend dependency resolution and the installed Node runtime for the frontend, adjusting only if package engine requirements demand it. Resolve and lock exact package versions in milestone 1; this baseline intentionally does not invent a tested dependency matrix.

For a future backend environment, use `uv` with a project-local cache if necessary:

```powershell
Set-Location C:\my_projects\metadata_code_assistant
$env:UV_CACHE_DIR = Join-Path (Get-Location) '.cache\uv'
# Once backend/pyproject.toml and its lockfile exist:
# uv sync --project backend --python 3.12
```

That sync command is a planned step, not a command exercised in this session. Startup and verification instructions will be added when runnable code exists.

The basic demo will require DuckDB and SQLite Python support, one model route (or visibly labelled fixture mode), and original text fixtures. It will not require PostgreSQL or Docker. For Ollama, choose a model only after reviewing its memory needs, license and structured-output suitability. No model was downloaded here.

Optional profiles add a restricted PostgreSQL role, a pinned dbt Core/adapter pair, DataHub Core services and credentials, or a supported Datus deployment. DataHub's [quickstart](https://docs.datahub.com/docs/quickstart) is the optional service setup reference; test Docker/WSL2 readiness and resources first. Datus's documented platforms require a separate compatibility spike on this Windows machine. See [research](research.md).

## Configuration and privacy

[.env.example](../.env.example) defines proposed names only; no app consumes them yet. When implementation begins, keep `.env` local and backend-only. External model processing and live execution default to disabled. Set `LLM_PROVIDER=fixture` only for repeatable offline tests, and display that mode in the UI. `LLM_MODEL` must be chosen explicitly for a live provider; no model or paid service is selected automatically.

Keep history, generated exports, downloaded databases and credentials out of Git. Review future API payloads before sending private metadata to Groq/OpenRouter, and verify current provider terms and prices. There is no requirement to buy a provider subscription or run DataHub for this planning phase.
