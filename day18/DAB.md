# Databricks Asset Bundles (DAB)
## Declarative Automation Bundles

> Now we'll introduce **Databricks Asset Bundles (DAB)**, currently renamed **Declarative Automation Bundles**, and convert the same project into an **Infrastructure-as-Code** and **CI/CD** workflow.
>
> 💡 **Recommendation:** Teach this using the same student-performance use case rather than creating a separate project.

---

# Part 1 — Understand DAB Before Implementation

## 1. What Problem Does DAB Solve?

Consider what we did in our previous exercise. We **manually**:

1. Created a Unity Catalog schema
2. Created a volume
3. Created a Lakeflow pipeline
4. Wrote Python transformations
5. Configured the target catalog and schema
6. Started the pipeline
7. Verified the output tables

### The Scale Problem

Now imagine you have **50 pipelines** and need to deploy the same setup to **Development, QA, and Production**.

❌ Would you manually repeat all these steps?

✅ **This is where DAB helps.**

DAB allows us to:
- Define Databricks resources and deployment configurations **as code**
- Store them in **Git**
- Validate them
- Deploy them through **automation**

### Deployment Comparison

| Aspect | Without DAB | With DAB |
|--------|-------------|----------|
| **Flow** | Engineer → Workspace UI → Create schema → Create pipeline → Configure → Run | Git repository → DAB YAML → Databricks CLI → Validate → Deploy → Run |
| **Scalability** | ❌ Manual, error-prone, repetitive | ✅ Automated, consistent, repeatable |
| **Environment management** | ❌ Ad-hoc, difficult to replicate | ✅ Declarative, version-controlled |

---

## 2. What Exactly Does DAB Manage?

DAB can define and deploy resources such as:

| Resource | Example in Our Project |
|----------|------------------------|
| Unity Catalog schema | `lakeflow_demo` |
| Lakeflow pipeline | Student performance pipeline |
| Jobs | Scheduled pipeline execution |
| Notebooks | Supporting notebooks |
| Python source files | Transformation logic |
| Permissions | Resource-level permissions |
| Deployment targets | Dev, QA, Production |

### Important Distinction

> ⚠️ **DAB can create the schema and pipeline, but it does not automatically migrate your existing data files or create every possible Unity Catalog object. We will explicitly define the resources we need.**
>
> _Reference: [Microsoft Learn](https://learn.microsoft.com)_

---

## 3. Understand the Architecture

```
┌─────────────────────────┐
│   Git Repository        │
│  Python + YAML + tests  │
└────────────┬────────────┘
             │
      ┌──────▼──────┐
      │Databricks   │
      │   CLI       │
      └──────┬──────┘
             │
      ┌──────▼──────────────────┐
      │  DAB                     │
      │  Validate · Deploy · Run │
      └──────┬──────────────────┘
             │
┌────────────▼─────────────────────┐
│ Azure Databricks Workspace        │
│ ✓ Unity Catalog schema            │
│ ✓ Lakeflow pipeline               │
│ ✓ Bronze → Silver → Gold          │
└──────────────────────────────────┘
```

---

## 4. Understand the Important DAB Files

A typical DAB project structure:

```
student-performance-modernization/
│
├── databricks.yml
│
├── resources/
│   ├── student_pipeline.pipeline.yml
│   └── student_job.job.yml
│
├── src/
│   └── student_pipeline/
│       ├── transformations/
│       │   └── transformer.py
│       ├── quality_rules.py
│       └── reconciliation.py
│
├── tests/
│   └── test_transformations.py
│
└── README.md
```

### File Responsibilities

| File | Responsibility |
|------|-----------------|
| `databricks.yml` | Main bundle configuration and environments |
| `pipeline.yml` | Pipeline configuration |
| `job.yml` | Job configuration |
| `transformer.py` | Bronze, Silver, and Gold logic |
| `tests/` | Automated testing |

> 📌 **Most important file:** `databricks.yml` is the **entry point** for the bundle.
>
> _Reference: [Databricks on AWS](https://databricks.com)_

---

# Part 2 — Convert Our Lakeflow POC into DAB

## Two Teaching Approaches

I recommend using both as a teaching opportunity:

1. **Adopt an existing pipeline:** Convert the pipeline we already created in the Databricks UI into a DAB project.
   - Demonstrates **migration to DAB**

2. **Infrastructure as Code:** Define the catalog, schema, volume, and pipeline in YAML so that another environment can be provisioned automatically.
   - Demonstrates **complete infrastructure automation**

---

## 5. What Will Our Final DAB Project Create?

We'll aim for this architecture:

### Infrastructure Stack

```
Automated Deployment
└── Databricks Asset Bundle
    ├── Unity Catalog Resources
    │   ├── Catalog: student25_governance_dab
    │   ├── Schema: lakeflow_demo
    │   └── Volume: student_data_volume
    │
    ├── Lakeflow Pipeline
    │   ├── Bronze: Auto Loader
    │   ├── Silver: Data quality
    │   └── Gold: Materialized views
    │
    └── Pipeline Execution
        ├── Pipeline deployment
        ├── Pipeline update
        └── Validation and monitoring
```

> 💡 **Note:** I'm proposing a separate catalog for this exercise so we can demonstrate catalog creation without disturbing your existing catalog.

---

## 6. How Will We Convert Our Existing Pipeline?

The migration process:

| Step | Activity | Tool |
|------|----------|------|
| 1 | Install Databricks CLI | Mac Terminal |
| 2 | Authenticate with workspace | Databricks CLI |
| 3 | Initialize DAB project | `bundle init` |
| 4 | Generate existing pipeline configuration | `bundle generate pipeline` |
| 5 | Download and organize Python source | CLI + Python |
| 6 | Define catalog, schema, and volume | DAB YAML |
| 7 | Configure pipeline resource | Pipeline YAML |
| 8 | Validate configuration | `bundle validate` |
| 9 | Deploy infrastructure and pipeline | `bundle deploy` |
| 10 | Execute pipeline | `bundle run` or `pipeline task` |

> ✅ **Official Support:** Databricks officially supports generating configuration from an existing pipeline and binding that configuration to the existing workspace resource.
>
> _Reference: [Microsoft Learn](https://learn.microsoft.com)_

---

## 7. Final DAB Project Structure

This is what we will build:

```
student-performance-dab/
│
├── databricks.yml
│
├── resources/
│   ├── catalog.yml
│   ├── schema.yml
│   ├── volume.yml
│   ├── student_pipeline.pipeline.yml
│   └── student_job.job.yml
│
├── src/
│   └── student_pipeline/
│       ├── transformations/
│       │   └── transformer.py
│       ├── quality_rules.py
│       └── reconciliation.py
│
├── tests/
│   └── test_transformations.py
│
└── README.md
```

---

## 8. Important: How DAB Creates Unity Catalog Resources

### Supported Resources

DAB supports resource definitions for:
- ✓ Catalogs
- ✓ Schemas
- ✓ Volumes
- ✓ Pipelines
- ✓ Jobs

### Version Requirements

> ⚠️ **Important:** Catalog resources require:
> - Direct deployment engine
> - Databricks CLI **0.287.0 or later** (according to current resource documentation)
>
> We'll verify your CLI version before choosing the configuration.
> _Reference: [Microsoft Learn](https://learn.microsoft.com)_

### Data Handling

> 📝 **Note:** Creating a volume does **NOT** upload your CSV automatically. We'll explicitly copy or upload the input file into the newly created volume.

---

## 9. How This Becomes CI/CD Later

Once our local DAB deployment works, we can introduce GitHub Actions or Azure DevOps:

```
Developer commits code
        │
        ▼
GitHub / Azure DevOps
        │
        ├─────────────────────────────┐
        │                             │
        ▼                             ▼
  Validate and test DAB        No
  │                           ✗ Issue?
  │                             │
  │◄────────────────────────────┘
  │
  ▼
Deploy to DEV
  │
  ▼
Test DEV environment
  │
  ├─────── ❌ Failed? ─────┐
  │                        │
  │                   Stop & Report
  │
  ▼
Approved deployment to PROD
  │
  ▼
Deploy to PROD
  │
  ▼
✅ Complete
```

### Key Benefit

> 🎯 **The same Python code can be deployed to multiple targets** with different catalog/schema variables and workspace configurations.
>
> _Reference: [Microsoft Learn](https://learn.microsoft.com)_

---

# Part 3 — Let's Start Implementation

We'll use your MacBook Terminal and Databricks workspace.

---

## Step 1 — Check Databricks CLI

### Open Mac Terminal

Run:
```bash
databricks -v
```

### Installation (if needed)

If it is not installed, install it using:

```bash
brew tap databricks/tap
brew install databricks
```

Then verify:
```bash
databricks -v
```

> 📌 **CLI Version Requirement:** For our complete catalog-creation demonstration, we want CLI version **0.287.0 or later**.

---

## Step 2 — Configure Authentication

### Authenticate with Your Workspace

Run:
```bash
databricks auth login \
  --host https://<your-workspace-url>
```

> 🔄 **Replace the URL** with your Azure Databricks workspace URL.
>
> The browser will open automatically for authentication.

### Verify Authentication

Check available profiles:
```bash
databricks auth profiles
```

Test the connection:
```bash
databricks current-user me
```

> ✅ **Expected Result:** You should see your authenticated Databricks identity.