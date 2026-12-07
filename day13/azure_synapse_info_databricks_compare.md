# Azure Synapse Overview & Synapse vs Databricks Migration Guide

## Quick Start: What to Understand Initially

You only need to understand and demonstrate **four things** initially:

1. **Synapse Workspace** — the central development and management environment
2. **Data Lake Storage Gen2** — where your source and processed files live
3. **Synapse Pipelines** — orchestration and ETL, similar to Azure Data Factory
4. **Synapse Spark** — notebooks for Python/PySpark transformations

> **Note:** We can avoid deploying a dedicated SQL pool initially; it can add cost and isn't required for a basic notebook-and-ETL migration demonstration.

---

## 1. What is Azure Synapse?

Think of Synapse as an **analytics platform that brings multiple data services together in one workspace**.

![Azure Synapse Architecture](az1.png)

Synapse integrates:
- SQL analytics
- Spark
- Pipelines
- Data-lake access

[Learn more on Microsoft Learn](https://learn.microsoft.com)

---

## 2. Synapse Components You Should Know

| Component | Simple Explanation |
|-----------|-------------------|
| **Workspace** | Main Synapse environment |
| **Synapse Studio** | Browser-based development interface |
| **ADLS Gen2** | Data storage |
| **Pipeline** | Orchestrates ETL activities |
| **Notebook** | Python / PySpark development |
| **Spark Pool** | Compute for notebooks |
| **Serverless SQL Pool** | Query data in storage without provisioning a warehouse |
| **Dedicated SQL Pool** | Provisioned data warehouse |

**For your training, focus on:** Workspace, Storage, Pipeline, Notebook, Spark Pool, and Serverless SQL.

---

## 3. Minimum Environment to Deploy

### Training POC Resources

| Resource | Purpose |
|----------|---------|
| **Resource Group** | Organize resources |
| **ADLS Gen2 Storage Account** | Store CSV input and output |
| **Synapse Workspace** | Main platform |
| **Serverless SQL Pool** | Available automatically in workspace |
| **Small Apache Spark Pool** | Run PySpark notebooks |

> **Important:** You do not need a dedicated SQL pool for this initial POC.
>
> A Synapse workspace requires an ADLS Gen2 account as its primary storage. [Learn more on Microsoft Learn](https://learn.microsoft.com)

---

## 4. Minimum Hands-On Demo to Build

Use a simple **student-performance CSV dataset**.

### Step-by-Step Flow

1. Upload `students.csv` into ADLS Gen2
2. Create a Synapse notebook and read the CSV using PySpark
3. Clean null values and calculate average exam scores
4. Write the transformed data to a curated folder in ADLS
5. Use Serverless SQL to query the output files
6. Create a pipeline that runs the notebook

### Complete ETL Flow

```
CSV → ADLS → Spark Notebook → Curated Data → Serverless SQL → Pipeline
```

---

## 5. Cost Control

**Keep costs low by following these practices:**

- ✅ Start with a **small Spark pool**
- ✅ Enable **automatic pause** with a short idle timeout
- ✅ **Stop the Spark session** after the demo
- ✅ Avoid creating a **dedicated SQL pool** for now
- ⚠️ **Remember:** 
  - Spark compute is billed while the Spark instance runs
  - Serverless SQL charges based on data processed

---

## Synapse vs Databricks — Component Mapping

| Azure Synapse | Azure Databricks Equivalent | What to Understand |
|---|---|---|
| **Synapse Workspace / Studio** | Databricks Workspace | Development and management UI |
| **ADLS Gen2** | ADLS Gen2 + Unity Catalog | Both use Azure storage; Databricks adds centralized governance |
| **Synapse Spark Pool** | Databricks compute (clusters / serverless compute) | Spark execution environment |
| **Synapse Notebook** | Databricks Notebook | PySpark, Python, SQL transformations |
| **Synapse Pipeline** | Lakeflow Jobs / ADF | Workflow orchestration; ADF may remain in target architecture |
| **Synapse Spark Notebook activity** | Databricks notebook task in a Job | Execute notebook as a scheduled workflow task |
| **Synapse Serverless SQL Pool** | Databricks SQL Warehouse | SQL analytics, but underlying query/storage model differs |
| **Synapse Dedicated SQL Pool** | Delta tables + Databricks SQL Warehouse | Not a direct lift-and-shift equivalent; often requires redesign |
| **Synapse Linked Service** | Databricks connection / credentials / external location config | Connection and authentication mapping |
| **Synapse Dataset** | Table, file path, or pipeline source/sink configuration | Dataset abstraction may be redesigned |
| **Synapse Triggers** | Lakeflow Job schedules / ADF triggers | Scheduling |
| **Synapse Monitoring** | Databricks Jobs UI, system tables, logs | Run monitoring and troubleshooting |
| **Synapse Access Controls** | Unity Catalog + workspace permissions | Data and platform governance |

> **Key Insight:** Synapse brings SQL, Spark, and pipelines into one workspace; Databricks similarly combines data engineering and analytics, but its governance and workflow model uses Unity Catalog and Lakeflow. [Learn more on Microsoft Learn](https://learn.microsoft.com)

---

## The 3 Key Differences to Remember

### 1. Spark

**Synapse Spark Pool** is a configured pool from which Spark sessions/jobs are provisioned.

**Databricks** uses compute resources configured for interactive or job workloads.

> Both run Spark, but compute configuration and runtime management differ.

[Learn more on Microsoft Learn](https://learn.microsoft.com)

---

### 2. SQL

| Component | Synapse | Databricks |
|-----------|---------|-----------|
| **On-Demand Query** | Serverless SQL Pool (query files in lake directly) | SQL Warehouse |
| **Provisioned Analytics** | Dedicated SQL Pool | SQL Warehouse (managed compute) |

⚠️ **Important:** Do not teach Dedicated SQL Pool → SQL Warehouse as a simple component replacement; data models, SQL behavior, and performance design may need migration work.

[Learn more on Microsoft Learn](https://learn.microsoft.com)

---

### 3. Pipelines

**Synapse Pipelines** use the same integration engine as Azure Data Factory.

During migration:
- Some pipelines may move to **ADF**
- Spark-centric workflows may be redesigned as **Databricks Jobs/Lakeflow**

> **It is a workload decision—not an automatic one-to-one conversion.**

[Learn more on Microsoft Learn](https://learn.microsoft.com)

---

## Mental Model for Your Training

**Think of Synapse as the existing source platform and Databricks as a possible target data engineering and analytics platform.**