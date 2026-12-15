# Databricks_TataTech_16thNov2026

### using cicd to auto sync & deploy assests in databricks workspaces

### testing databricks cli with version 

```
databricks  version 

Databricks CLI v1.29.0

 humanfirmware@darwin  ~  

 ====> check and login profile 

 
 databricks auth login --host https://adb-7405619484706556.16.azuredatabricks.net --profile delvex-ukwest

 === verify by 

 databricks auth profiles 


==> creating folder 

manfirmware@darwin  ~  mkdir  demo-databricks-dab   
 humanfirmware@darwin  ~  cd demo-databricks-dab 
 humanfirmware@darwin  ~/demo-databricks-dab  ls 
 humanfirmware@darwin  ~/demo-databricks-dab  



 ```

### creating bundle 

```
databricks bundle  init   default-minimal 
Welcome to the minimal Declarative Automation Bundle template!

This template creates a minimal project structure without sample code, ideal for advanced users.
(For getting started with Python or SQL code, use the default-python or default-sql templates instead.)

Your workspace at https://adb-7405619484706556.16.azuredatabricks.net?w=7405619484706556 is used for initialization.
(See https://docs.databricks.com/dev-tools/cli/profiles.html for how to change your profile.)

Unique name for this project [my_project]: ashu-demo-dab    
Validation failed: invalid value for project_name: "ashu-demo-dab". Name must consist of letters, numbers, and underscores.

Unique name for this project [my_project]: ashu_demo19_dab
Default catalog for any tables created by this project [databricks_ukwest]: 
Initial language for this project: python

✨ Your new project has been created in the 'ashu_demo19_dab' directory!

To get started, refer to the project README.md file and the documentation at https://docs.databricks.com/dev-tools/bundles/index.html.


```

### verify 

```
 ls
ashu_demo19_dab
 humanfirmware@darwin  ~/demo-databricks-dab  ls -a
.               ..              ashu_demo19_dab
 humanfirmware@darwin  ~/demo-databricks-dab  ls  ashu_demo19_dab 
AGENTS.md      databricks.yml fixtures       pyproject.toml README.md      resources      src            tests
 humanfirmware@darwin  ~/demo-databricks-dab  tree ashu_demo19_dab 
ashu_demo19_dab
├── AGENTS.md
├── databricks.yml
├── fixtures
├── pyproject.toml
├── README.md
├── resources
├── src
└── tests
    └── conftest.py

5 directories, 5 files

```




