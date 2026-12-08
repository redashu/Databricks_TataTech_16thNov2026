# Azure Synapse to Databricks Migration Training


> A company currently runs its data platform on Azure Synapse. It wants to move workloads to Azure Data Factory and Databricks.
>
> The goal is not simply to copy pipelines. We must understand what exists, what depends on it, what should move, and how to prove the migrated workload behaves correctly.

## Start with These 3 Questions

Ask the participants:

1. **Why is the organization migrating?**
   - Cost
   - Performance
   - Platform strategy
   - Operational complexity
   - Modernization

2. **What are we migrating?**
   - Pipelines
   - Notebooks
   - SQL workloads
   - Datasets
   - Schedules
   - Linked services
   - Dependencies

3. **How will we know migration succeeded?**
   - Correct data
   - Equivalent business results
   - Acceptable performance
   - Controlled cutover

## Source-to-Target Architecture

Use this as the initial training architecture:

### Existing Azure Synapse
- Pipelines
- Spark notebooks
- SQL
- Data

### Target Architecture
**Azure Data Factory**
- Pipeline orchestration and data movement

**Databricks Jobs / Lakeflow**
- Spark and data engineering workloads

## Assess and Classify Each Workload

Classify each component into one of these categories:

- [ ] Migrate to ADF
- [ ] Migrate to Databricks
- [ ] Keep / Redesign / Investigate

## First Practical Activity

Give participants a sample Synapse environment inventory and ask them to classify each component using the categories above.