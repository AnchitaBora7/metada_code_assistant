# Sample data and integration research

Reviewed on 26 December 2026 using upstream documentation and source files. This is a desk review, not proof that services or packages work together locally. No external dataset, script or package was downloaded for execution.

## DataHub hackathon Fiction Retail candidate

The [hackathon resources page](https://datahub.devpost.com/resources) links Fiction Retail as a synthetic, ten-table retail example. It separately lists metadata-only datapacks; do not confuse those graphs with a populated database. The organizer states that the listed sample datasets may be used in Apache-2.0 submissions.

Inspected the [dataset directory listing](https://api.github.com/repos/datahub-project/static-assets/contents/datasets/fiction-retail) and all four text files:

| File | Observed finding |
| --- | --- |
| [README.md](https://github.com/datahub-project/static-assets/blob/main/datasets/fiction-retail/README.md) | Describes a fictional SQLite dataset, ten tables, USD order totals and unenforced foreign-key relationships. Attributes the source to Kaggle and labels the dataset CC0 1.0. |
| `fiction-retail.db` | Listing reports 99,655,680 bytes (about 95 MiB). Binary not downloaded, opened or integrity-checked. |
| [ingest.yaml](https://github.com/datahub-project/static-assets/blob/main/datasets/fiction-retail/ingest.yaml) | SQLAlchemy source uses `sqlite:///fiction-retail.db`; DataHub REST sink points to `http://localhost:8080`. No views or pipeline stages are configured. |
| [add_metadata.py](https://github.com/datahub-project/static-assets/blob/main/datasets/fiction-retail/add_metadata.py) | Defines tags, owners and six glossary terms: order status, customer segment, discount percentage, reorder threshold, return reason and shipment state. This is business context, but no complete approved revenue policy. |
| [add_lineage.py](https://github.com/datahub-project/static-assets/blob/main/datasets/fiction-retail/add_lineage.py) | Emits relationships based on declared table dependencies, not observed transformation execution. Do not present these as verified pipeline lineage or enforced joins. |

The listed tables are `customers`, `orders`, `order_items`, `products`, `suppliers`, `inventory`, `warehouses`, `shipments`, `returns` and `promotions`. These names are useful for integration planning. Counts, types and row consistency are documented claims until the binary is checked locally.

The README's setup requires `acryl-datahub[sqlalchemy,datahub-rest]` and an already running DataHub instance. Ingestion needs the SQLite file at the recipe's relative location. The enrichment scripts expect the local DataHub endpoint and write catalog metadata; do not run them against an existing shared catalog without adapting configuration and permissions. Their dry-run paths still contact DataHub. Reading SQLite locally alone would not need DataHub.

There is no dbt project, manifest, PostgreSQL server setup or transformation SQL in the inspected directory. The glossary discusses discount semantics, but does not settle revenue recognition, refund allocation or monthly reporting rules. Verify such claims against actual data and stakeholder definitions rather than treating a schema as a business rule.

### License evidence and confidence

The DataHub-maintained README explicitly labels the dataset CC0 and links the [original Kaggle page](https://www.kaggle.com/datasets/nasalakshay/fiction-retail-e-commerce-dataset). The original page returned no readable content in this session, so its license metadata was not independently confirmed. The organizer's publication statement provides additional evidence, but does not verify every bundled script's license. No external files were copied into this repository. Before redistributing the database or scripts, recheck the original dataset and applicable repository/script terms, pin a revision and retain provenance. Do not relabel the external database as original project data.

### Decision and trade-offs

Fiction Retail is suitable as a later optional catalog integration example. It is not a self-contained first fixture for this project's conflict detection and dbt export acceptance tests. Choose an original, tiny retail fixture as the default: versioned CSVs, explicit fictional business definitions, a deliberately conflicting SQL example and hand-calculated results. Build DuckDB and, later, a dbt seed project from those text files.

The original fixture is small, offline and easy to audit, with no third-party data redistribution needed. It has less volume and fewer realistic catalog relationships; bugs caused by larger or messier data may remain unseen. Retaining Fiction Retail as a second profile addresses some of that gap without pretending it comes with missing rules or infrastructure.

Before enabling that profile, download to an ignored location, record the upstream revision and local SHA-256, check the SQLite header/integrity, enumerate tables and columns, test documented value ranges and relationship multiplicity, and compare the glossary to actual data. Import selected tables into a new DuckDB file explicitly if required; do not assume SQLite is a DuckDB file or that a network-loaded extension is available. PostgreSQL loading is a separate conversion task with tests. Add app-authored rules and dbt models with separate provenance.

### Source fingerprints

Git blob identifiers returned by GitHub during review (these identify file contents, not a database integrity check):

| Asset | Blob SHA |
| --- | --- |
| Dataset README | `47c7090a6998605d061ce48e2e25707c77f29821` |
| Ingestion recipe | `0c52256a4e987398b59f2bb2d56da49b601fd4bb` |
| Metadata enrichment script | `bfd70a23a54eae3544225b707e38ed554a243fe3` |
| Relationship enrichment script | `6a37108414909f3d607cd9628108e2d64f655425` |
| Database listing entry | `ef80f7b09ce5652fcc3ef378146c940f7a7989e6` |

## Datus compatibility

The [Datus Agent README](https://github.com/Datus-ai/Datus-agent/blob/main/README.md) describes a full data engineering agent, including context and semantic functions and REST/MCP interfaces. It is not simply a drop-in business glossary. It lists Linux x86_64/aarch64 and Apple Silicon macOS for installation, Python 3.12+, and Apache-2.0 for the agent. Native Windows operation was not established; consider a WSL2/Linux service if the spike succeeds.

The reviewed [pyproject.toml](https://github.com/Datus-ai/Datus-agent/blob/main/pyproject.toml) requires Python >=3.12 and depends on `dosi-engine==0.3.0rc1`. This is the reviewed main-branch declaration, not a selected or tested release. Dosi's [release notes](https://dosi.datus.ai/release-notes/) say it changed to Elastic License 2.0 at version 0.1.9. Review the actual chosen distribution's license and restrictions separately; the agent's license does not cover all dependencies automatically.

Recommendation: retain a Datus adapter in the design, but keep it out of the base Python environment until a spike establishes a stable, documented read/context interface, provenance granularity, supported deployment and exact package compatibility. Prefer an isolated API or exported-context boundary to importing its whole agent runtime. Do not assume a particular endpoint exists or authorize its SQL/shell tools as part of context retrieval.

Reviewed blob IDs: README `cdd048119ae6ac99454b18ac1baba5b2b877b3f8`; pyproject `e8773de7fa5473b15849490dc65ff5c44cff30ee`. Recheck upstream before implementation. If no safe provenance-preserving interface is found, report the blocked integration explicitly and keep the local context resolver working.

## Providers and other integration references

| Integration | Evidence and design implication | Not established in this session |
| --- | --- | --- |
| Ollama | [Structured outputs](https://docs.ollama.com/capabilities/structured-outputs) documents JSON-schema responses for local calls; it currently notes that cloud structured outputs are unsupported. Use the native local API adapter and still validate its response. | Installed models, model quality/license, available RAM/GPU and a successful inference request. |
| Groq | [API compatibility](https://console.groq.com/docs/openai) documents the OpenAI-compatible endpoint at `https://api.groq.com/openai/v1`. Keep capability checks and error handling specific to the selected model. | Credentials, selected model support, current pricing, quotas and retention terms. |
| OpenRouter | [Quickstart](https://openrouter.ai/docs/quickstart) documents `https://openrouter.ai/api/v1` and model selection. Record actual returned provider/model; do not permit unapproved downstream routing. | Credentials, chosen route, structured output compatibility, cost and data-processing terms. |
| dbt | [Artifacts reference](https://docs.getdbt.com/reference/artifacts/dbt-artifacts) describes JSON artifacts including manifest and catalog. Read artifact schema versions explicitly and use the matching version's documentation. | Any installed dbt version, adapter pair, project compilation or supported artifact schema set. |
| DataHub Core | [Quickstart](https://docs.datahub.com/docs/quickstart) is the setup reference for the optional catalog service. Catalog availability and populated data sources are separate requirements. | Docker availability, service resource sufficiency, API credentials, ingestion or query success. |

These sources establish integration possibilities, not end-to-end compatibility. Pin package versions and record live smoke-test outcomes in the relevant delivery milestone. Documentation and model catalogs can change after the review date.
