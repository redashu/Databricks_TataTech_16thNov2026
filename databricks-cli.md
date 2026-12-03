# Databricks CLI for Non-Admin Users

You can demonstrate quite a lot of Databricks CLI functionality without being a workspace administrator.

> [!IMPORTANT]
> CLI authentication identifies **who you are**. Databricks permissions determine **what you can do**.

For this lab, use:

- A MacBook with Apple Silicon
- An Azure Databricks workspace
- Your normal, non-admin Databricks user identity

---

## 1. Install the Databricks CLI on macOS

Open Terminal and run:

```bash
brew tap databricks/tap
brew install databricks
```

Verify the installation:

```bash
databricks -v
databricks -h
```

> [!NOTE]
> The current Databricks CLI installation requires **Databricks CLI 0.205.0 or later**.

---

## 2. Authenticate with Your Workspace

Get your workspace URL from the browser address bar.

Example:

```text
https://adb-1234567890123456.7.azuredatabricks.net
```

Log in:

```bash
databricks auth login \
  --host https://<your-workspace-url>
```

When prompted:

1. A browser window opens.
2. Sign in with your Databricks user.
3. Approve the access request.
4. Save the profile as `training`.

Check the saved profiles:

```bash
databricks auth profiles
```

Check the authenticated identity:

```bash
databricks current-user me
```

Check the authentication configuration:

```bash
databricks auth describe
```

> [!TIP]
> OAuth user login is recommended over legacy personal access token (PAT) authentication.

---

## 3. Explore Workspace Resources

Run these commands:

```bash
# List available clusters
databricks clusters list

# List SQL warehouses
databricks warehouses list

# Get the current user's details
databricks current-user me

# List workspace folders
databricks workspace list /

# List your workspace home
databricks workspace list /Users/<your-email>

# List jobs
databricks jobs list

# List repositories
databricks repos list
```

These commands are subject to your user's permissions. Listing users or accessing a particular resource might be restricted.

---

## 4. Work with Notebooks and Workspace Files

```bash
# List the workspace root
databricks workspace list /

# Create a folder
databricks workspace mkdirs /Users/<your-email>/cli-demo

# Import a local Python notebook
databricks workspace import \
  ./demo.py \
  /Users/<your-email>/cli-demo/demo \
  --language PYTHON \
  --format SOURCE

# Check notebook status
databricks workspace get-status \
  /Users/<your-email>/cli-demo/demo

# Export a notebook
databricks workspace export \
  /Users/<your-email>/cli-demo/demo \
  ./demo-export.py \
  --format SOURCE
```

---

## 5. Work with Unity Catalog

Use an existing catalog and schema that you are permitted to access.

```bash
# List catalogs
databricks catalogs list

# List schemas
databricks schemas list \
  --catalog-name databricks_ukwest

# List tables
databricks tables list \
  --catalog-name databricks_ukwest \
  --schema-name default

# Get table metadata
databricks tables get \
  --full-name databricks_ukwest.default.ashu_student_autoloader
```

These operations depend on your Unity Catalog privileges.

---

## 6. Work with Files and Volumes

```bash
# List files
databricks fs ls dbfs:/Volumes/

# List your volume directory
databricks fs ls \
  dbfs:/Volumes/databricks_ukwest/default/<volume-name>/

# Create a directory
databricks fs mkdir \
  dbfs:/Volumes/databricks_ukwest/default/<volume-name>/cli-demo/

# Copy a local file to a volume
databricks fs cp \
  ./students.csv \
  dbfs:/Volumes/databricks_ukwest/default/<volume-name>/cli-demo/students.csv

# Read a file
databricks fs cat \
  dbfs:/Volumes/databricks_ukwest/default/<volume-name>/cli-demo/students.csv
```

Replace `<volume-name>` with a volume to which you have access.

---

## 7. Work with Clusters

```bash
# List clusters
databricks clusters list

# Get cluster details
databricks clusters get --cluster-id <cluster-id>

# Start a cluster
databricks clusters start --cluster-id <cluster-id>

# Restart a cluster
databricks clusters restart --cluster-id <cluster-id>

# List available Spark versions
databricks clusters spark-versions
```

> [!WARNING]
> You need the appropriate cluster permissions to start, restart, or manage clusters.

---

## 8. Work with Jobs

```bash
# List jobs
databricks jobs list

# Get job details
databricks jobs get <job-id>

# Run an existing job
databricks jobs run-now <job-id>

# List job runs
databricks jobs list-runs --job-id <job-id>

# Get a particular run
databricks jobs get-run <run-id>

# Get run output
databricks jobs get-run-output <run-id>
```

---

## 9. Explore Permissions

You can inspect permissions on resources where you have access.

```bash
# Check your own user details
databricks current-user me

# Check permissions on a workspace folder
databricks workspace get-permissions \
  /Users/<your-email>

# Check cluster permissions
databricks clusters get-permissions \
  <cluster-id>

# Check job permissions
databricks jobs get-permissions \
  <job-id>
```

---

## 10. Discover More CLI Capabilities

Use command help to explore available options:

```bash
databricks -h

databricks workspace -h
databricks clusters -h
databricks jobs -h
databricks catalogs -h
databricks schemas -h
databricks tables -h
databricks volumes -h
databricks permissions -h
```

The CLI also provides command groups for pipelines, Repositories, secrets, SQL warehouses, and MLflow experiments.

---

## What Can a Non-Admin Do?

| Activity | Non-admin possibility |
|---|---|
| Authenticate with the CLI | Yes |
| List accessible catalogs and tables | Yes |
| Upload files to authorized volumes | Yes |
| Import or export owned notebooks | Yes |
| Run permitted jobs | Yes |
| Start permitted clusters | Yes |
| Create schemas or tables | Depends on Unity Catalog grants |
| Manage users or groups | Usually restricted |
| Create metastore or storage credentials | Admin privileges generally required |
| Change workspace-wide settings | Admin privileges generally required |

---

## Suggested Hands-On Sequence

For a non-admin CLI demonstration, follow this sequence:

1. Install the CLI.
2. Authenticate.
3. Verify the current user.
4. Explore the workspace.
5. Import and export a notebook.
6. Explore Unity Catalog.
7. Upload a CSV to a volume.
8. Explore clusters.
9. Run an existing job.
10. Inspect permissions.