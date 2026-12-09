# Large-Scale Azure Synapse to Databricks Migration

For a large Azure Synapse environment with hundreds or thousands of ETL notebooks, migrating notebooks manually one by one is not practical. A repeatable migration factory should use APIs, Git, CI/CD, Databricks tooling, and automated validation.

```mermaid
flowchart LR
    A[Discover] --> B[Export]
    B --> C[Convert]
    C --> D[Validate]
    D --> E[Deploy]
    E --> F[Orchestrate]
    F --> G[Cut over]
```

> [!IMPORTANT]
> CI/CD can automate the movement and deployment of notebook artifacts, but it does not automatically guarantee that Synapse Spark code, dependencies, data semantics, and pipeline behavior will work identically in Databricks.

## 1. Proposed Enterprise Migration Architecture

```mermaid
flowchart LR
    A[Azure Synapse] -->|Inventory and automated extraction| B[Migration Factory]

    subgraph Source["Source"]
        A1[Workspace artifacts]
        A2[Notebooks and Spark pools]
        A3[Pipelines and linked services]
        A4[Triggers and dependencies]
    end

    subgraph Factory["Migration Factory"]
        B1[Azure CLI / REST APIs]
        B2[Python inventory scripts]
        B3[Genie Migrate]
        B4[Git repository]
    end

    subgraph Delivery["Build and Test"]
        C1[Azure DevOps or GitHub Actions]
        C2[Automated tests]
        C3[Conversion checks]
        C4[Deployment approval]
    end

    subgraph Target["Azure Databricks"]
        D1[Imported notebooks]
        D2[Unity Catalog]
        D3[Lakeflow Jobs]
        D4[Delta tables]
    end

    A --> A1
    A1 --> B1
    A2 --> B1
    A3 --> B2
    A4 --> B2
    B1 --> B3
    B2 --> B3
    B3 --> B4
    B4 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> C4
    C4 --> D1
    D1 --> D2
    D2 --> D3
    D3 --> D4

    D4 --> E[Validate and Cut Over]
    E --> F[Compare results]
    F --> G[Switch consumers]
    G --> H[Retire Synapse]
```

The migration can be divided into six stages:

1. Discover and inventory
2. Bulk export
3. Automated conversion
4. Git and CI/CD
5. Deployment and orchestration
6. Validation and cutover

## 2. Stage 1 — Discover and Inventory Synapse Notebooks

Do not export everything blindly. Create a complete, dependency-aware inventory first.

For every notebook, capture the following metadata:

| Metadata | Example |
|---|---|
| Notebook name | `01_ingest_customer` |
| Language | Python / Scala / SQL |
| Spark pool | `sparkpool01` |
| Input datasets | Customer raw files |
| Output datasets | Customer silver |
| Dependencies | Notebook B depends on Notebook A |
| Pipeline references | `pl_customer_etl` |
| Linked services | ADLS connection |
| Parameters | `load_date` |
| Schedule | Daily |

### Automation

- Synapse workspace Git integration can provide version-controlled artifacts.
- Synapse REST APIs can list and retrieve workspace artifacts.
- Python can call those APIs, process the JSON definitions, and generate a central inventory in CSV or JSON format.
- Azure CLI can authenticate and manage Azure resources, but REST APIs provide better control for detailed artifact extraction.

The result should be a migration inventory, not just a folder of exported notebooks.

## 3. Stage 2 — Bulk Export Notebooks

Instead of exporting hundreds of notebooks manually:

1. Authenticate using a service principal or managed identity.
2. Call the Synapse workspace artifact APIs.
3. Retrieve notebook definitions.
4. Save each notebook in a structured export directory.
5. Preserve the original name, folder, language, and metadata.

### Recommended Export Structure

```text
synapse-export/
├── notebooks/
│   ├── customer/
│   │   ├── 01_ingest_customer.ipynb
│   │   └── 02_clean_customer.ipynb
│   └── sales/
│       ├── 01_ingest_sales.ipynb
│       └── 02_sales_analytics.ipynb
├── pipelines/
│   ├── pl_customer_etl.json
│   └── pl_sales_etl.json
├── linked-services/
├── triggers/
└── inventory/
    └── migration_inventory.csv
```

Preserve the original source exports separately from the converted output.

## 4. Stage 3 — Automated Code Conversion

```mermaid
flowchart TD
    A[Synapse Notebook] --> B{Notebook Type}
    B -->|Standard PySpark| C[Bulk import]
    B -->|Synapse-specific PySpark| D[Automated refactoring]
    B -->|SQL-heavy| E[SQL conversion tooling]

    C --> F[Compatibility checks]
    D --> G[Static analysis]
    D --> H[AI-assisted review]
    D --> I[Manual review]
    E --> J[Genie Migrate or supported converter]

    F --> K[Converted notebook]
    G --> K
    H --> K
    I --> K
    J --> K
```

Notebooks generally fall into three categories:

| Notebook type | Migration approach |
|---|---|
| Standard PySpark | Bulk import, compatibility checks, and testing |
| Synapse-specific PySpark | Automated refactoring and manual review |
| SQL-heavy notebooks | SQL conversion tooling where supported |

### Genie Migrate

Evaluate [Databricks Genie Migrate](https://www.databricks.com/product/genie) for supported conversions. It can analyze related source files, identify dependencies, and convert supported SQL/ETL code into Databricks notebooks or SQL.

> [!NOTE]
> Genie Migrate notebook conversion is currently documented as Beta. Documented source support includes T-SQL and other SQL dialects, as well as Informatica PowerCenter exports. It is not a universal one-click converter for every Synapse PySpark notebook.

For Synapse Spark notebooks, use a combination of:

- Bulk export
- Python-based static code analysis
- Automated replacement of known Synapse-specific APIs
- Genie Code or AI-assisted refactoring where appropriate
- Human review for unsupported behavior

For example, a conversion script could identify:

```python
mssparkutils.fs.ls(path)
```

and flag it for replacement with an appropriate Databricks-compatible filesystem or Unity Catalog operation.

Do not blindly replace every occurrence. The intended behavior and security model must be reviewed.

## 5. Stage 4 — Git and CI/CD

After conversion, store the approved notebooks in Git.

### Recommended Repository Structure

```text
databricks-migration/
├── src/
│   ├── customer/
│   │   ├── 01_ingest_customer.py
│   │   └── 02_clean_customer.py
│   └── sales/
│       ├── 01_ingest_sales.py
│       └── 02_sales_analytics.py
├── tests/
│   ├── test_customer.py
│   └── test_sales.py
├── resources/
│   ├── customer_job.yml
│   └── sales_job.yml
├── databricks.yml
└── README.md
```

Recommended tooling:

- GitHub or Azure Repos for source control
- GitHub Actions or Azure Pipelines for CI/CD
- Databricks CLI for importing and deploying assets
- Databricks Asset Bundles for defining jobs and other Databricks resources as code

Asset Bundles are useful because the same project can be deployed to development, test, and production with environment-specific configuration.

## 6. Stage 5 — Deploy Notebooks and Rebuild Orchestration

CI/CD should deploy the converted notebooks to Databricks.

The Databricks CLI supports bulk directory imports:

```bash
databricks workspace import-dir \
  ./src \
  /Shared/migration/src \
  --overwrite
```

For production, prefer Databricks Asset Bundles to deploy notebooks and their associated jobs together.

### Example Lakeflow Job

```mermaid
flowchart LR
    A[Lakeflow Job: customer_etl]
    A --> B[Task 1: ingest_customer]
    B --> C[Task 2: clean_customer]
    C --> D[Task 3: customer_analytics]
    D --> E[Task 4: data_quality_validation]
```

Translate the original Synapse pipeline dependencies into Databricks Job task dependencies. Do not merely deploy notebooks and assume orchestration has been migrated.

## 7. Stage 6 — Automated Validation

If Synapse processes 10 million customer records, verify that Databricks produces equivalent results.

| Validation | What to check |
|---|---|
| Row count | Source versus target records |
| Null count | Important columns |
| Duplicate count | Business keys |
| Aggregations | Totals and averages |
| Business logic | Filters, joins, and calculations |
| Schema | Column names and data types |
| Execution | Notebook and job success |
| Performance | Runtime and compute cost |

```mermaid
flowchart LR
    A[Run Synapse baseline] --> C[Capture results]
    B[Run Databricks workload] --> C
    C --> D[Compare metrics]
    D --> E{Critical checks pass?}
    E -->|Yes| F[Approve deployment]
    E -->|No| G[Fail pipeline or require manual approval]
```

The CI/CD pipeline should fail or require manual approval when critical validation checks fail.

## 8. Organize the Migration into Waves

Do not migrate 1,000 notebooks simultaneously. Create migration groups based on dependencies and complexity.

| Wave | Workload | Approach |
|---|---|---|
| 0 | Inventory of all assets | Automated |
| 1 | Simple, independent notebooks | Bulk conversion and import |
| 2 | Notebooks with dependencies | Group-based migration |
| 3 | Complex PySpark and Synapse APIs | Assisted or manual conversion |
| 4 | Pipelines and schedules | Rebuild as Lakeflow Jobs |
| 5 | Production workloads | Parallel run and cutover |

```mermaid
flowchart TD
    A[Notebook 1] --> B[Notebook 2]
    B --> C[Notebook 3]
    C --> D[Migrate as one dependency group]
```

If Notebook 3 depends on Notebook 2 and Notebook 2 depends on Notebook 1, migrate that group together. Dependency mapping is therefore required before conversion.

## 9. Recommended Migration Tool Stack

| Requirement | Tool |
|---|---|
| Synapse artifact discovery | Synapse REST APIs |
| Authentication | Azure CLI, service principal, or managed identity |
| Bulk export | Python and Synapse REST APIs |
| SQL/ETL conversion | Genie Migrate where supported |
| PySpark conversion | Python scripts and AI-assisted review |
| Version control | GitHub or Azure Repos |
| CI/CD | GitHub Actions or Azure Pipelines |
| Databricks deployment | Databricks CLI and Asset Bundles |
| Orchestration | Lakeflow Jobs |
| Data governance | Unity Catalog |
| Validation | PySpark and Python automated tests |

Useful documentation:

- [Databricks migration guide](https://docs.databricks.com/aws/en/migration/)
- [Genie Migrate](https://docs.databricks.com/aws/en/migration/genie-migrate/)
- [Databricks CLI workspace commands](https://docs.databricks.com/aws/en/dev-tools/cli/workspace-cli.html)
- [Databricks Asset Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/)
- [Databricks CI/CD practices](https://docs.databricks.com/aws/en/dev-tools/bundles/ci-cd.html)

## 10. Migration Factory — End-to-End Flow

For a company with 1,000 Synapse notebooks:

```mermaid
flowchart TD
    A[Discover] -->|Inventory 1,000 notebooks, pipelines, dependencies, and storage paths| B[Export]
    B --> C[Classify: simple, moderate, or complex]
    C --> D[Convert]
    D --> E[Bulk-process compatible notebooks]
    D --> F[Route complex notebooks for review]
    E --> G[Commit approved notebooks to Git]
    F --> G
    G --> H[CI/CD deploys notebooks, jobs, and configuration]
    H --> I[Execute tests and compare results with Synapse]
    I --> J[Cut over]
    J --> K[Switch schedules and consumers]
    K --> L[Retire old workloads]
```