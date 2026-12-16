Final-day capstone: Student Performance Lakehouse Modernization
Integrated customer project
 End-to-end implementation

1. Proposed business scenario
A university currently maintains student information in two systems:
- CSV files containing student performance, attendance, study hours and grades.
- Azure MySQL containing additional student information, such as student profiles, departments and enrollment details.
The university wants to modernize its analytics platform using Azure Databricks.

Customer expectations:
1. Integrate data from CSV and Azure MySQL.
2. Build an automated ETL pipeline.
3. Establish Unity Catalog governance.
4. Protect sensitive student information.
5. Create business-ready views and metrics.
6. Enable business users to ask questions using Genie.
7. Deliver dashboards and an implementation roadmap.

2. Proposed architecture

<img src="arch1.png">

3. Data sources and ingestion strategy
We'll use the same student performance dataset throughout the exercise.

Source A: Existing CSV

Existing file:
student_performance_dataset.csv


Contains:
- Student ID
- Gender
- Study time
- Attendance
- Sleep hours
- Parental education
- Internet access
- Extracurricular activities
- Previous grade
- Final examination score
- Final grade
Source B: Azure Database for MySQL

Create a related student master table in Azure MySQL, using the same student population and student_id as the integration key.

For example:
Column	Description
student_id	Student identifier
student_name	Student name
student_email	Student email
department	Academic department
enrollment_year	Enrollment year
program	Degree/program
This is not a second unrelated dataset. It enriches the existing student data with additional business information.
Connector exercise
Use the native Databricks Lakeflow Connect MySQL connector to demonstrate database ingestion and CDC.

Important prerequisites:
- Azure Database for MySQL Flexible Server with a supported version.
- Binary logging enabled with ROW format and FULL row image.
- Replication user and required privileges.
- Network connectivity from Databricks to MySQL.
The current MySQL connector supports integrated CDC pipelines and DAB deployment. 
Microsoft Learn+2

4. ETL pipeline requirements
We'll ask participants to design and implement the following.
Layer	Expected implementation
Bronze	Ingest CSV and MySQL records
Silver	Clean, standardize, validate and join student data
Gold	Build business-oriented student performance tables
Some interesting ETL questions:
1. Identify students with low attendance and low examination scores.
2. Compare average examination scores by department.
3. Determine whether study hours correlate with examination performance.
4. Compare student performance across parental education categories.
5. Identify students whose performance has declined compared with previous grades.
6. Analyze enrollment cohorts and their performance.
The aim is to move beyond simple CSV ingestion and demonstrate actual business transformations.
5. Unity Catalog governance requirements
Participants must create a completely new set of resources for the capstone.

Proposed naming:
Object	Name
Catalog	Existing databricks_ukwest
Schema	student_capstone
Volume	student_capstone_volume
Bronze table	student_performance_bronze
Silver table	student_performance_silver
Gold table	student_performance_gold
Standard view	student_performance_summary
Metric view	student_performance_metrics
The volume should contain:
student_capstone_volume/
├── incoming_data/
├── autoloader_schema/
└── checkpoints/


The participants must demonstrate:
- Schema and volume creation.
- Managed table creation.
- Standard SQL views.
- Unity Catalog privileges.
- Ownership and grants.
- Column masking.
- Governance validation.
Special governance scenario: student16
Mandatory security test
Create or use this Databricks user:

student16@delvex.io

Our security requirement:

Student email addresses must be masked for student16.

For example:
User	student_email returned
Admin / authorized user	student01@university.edu
student16@delvex.io	s******@university.edu
Ask participants to:
1. Create a masking function.
2. Apply a column mask to student_email.
3. Grant student16 permission to query the relevant table.
4. Test the query using student16's identity.
5. Verify that the original email is not exposed.
6. Verify that authorized users can still see the original value.
Use Unity Catalog table-level column masking for this focused exercise. ABAC can be discussed as the scalable enterprise alternative. 
Databricks on AWS+1


One important technical consideration: Metric views inherit row filters and column masks from their source tables when queried, but source tables with these policies cannot be used for materialized metric views. We'll keep our security test and metric-view design compatible with that limitation. 
Microsoft Learn

6. Genie and business KPI validation
This should be a major part of the customer demonstration.

Participants will create a Genie Agent using governed tables and metric views.

Suggested business KPIs:
KPI	Business meaning
Total students	Distinct student count
Average examination score	Average final score
Average attendance	Mean attendance percentage
Pass percentage	Percentage meeting the pass threshold
High-risk students	Students meeting defined risk criteria
Average study hours	Mean study hours
Grade distribution	Count by final grade
Genie validation questions

Ask participants to test questions such as:
1. Which department has the highest average examination score?
2. What percentage of students have attendance below 75%?
3. Is there a relationship between study hours and examination scores?
4. Which parental education category has the highest average student score?
5. Show students with high attendance but low examination scores.
6. Which enrollment cohort performs best?
7. What percentage of students achieved grade A?
8. Identify students who need academic intervention.
Participants must validate that Genie generates correct SQL and returns correct business results.

Metric views should be the reusable source of business definitions rather than independently redefining KPIs in every dashboard or Genie question


7. Dashboard deliverable
Ask participants to build an AI/BI dashboard using the governed Gold data and metric views.

<img src="arch2.png">

8. Final customer implementation deliverables
Let's retain your original six requirements and make them measurable.
Deliverable	Expected outcome
End-to-end architecture presentation	Source-to-consumption architecture
Migration strategy and POC results	Existing student data migration, connector POC and validation results
Unity Catalog governance validation	Schema, volume, tables, views, grants and masking
Genie business KPI validation	KPI definitions and tested natural-language questions
Scenario-based assessment	Troubleshooting and business scenarios
Customer implementation action plan	Phased rollout, dependencies, risks, ownership and timeline