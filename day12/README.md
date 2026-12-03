# Databricks_TataTech_16thNov2026

### sample galary to create visual / dashbaord 

<img src="dash1.png">

### task -- use your own student autoloader table dataset to create dashboard

```
Executive overview Create an executive overview with KPI counter widgets for total students, average final exam score, average attendance percentage, average study hours, A-grade percentage, and D/F-grade percentage using @ashu_student_autoloader.

Grade distribution Create a bar chart showing the number of students in each final_grade category (A, B, C, D, F). Display student counts and percentages.

Academic performance analysis Create a scatter plot comparing previous_grade with final_exam_score. Add a trend line if supported. Also create a bar chart showing average final_exam_score by gender.

Study habits analysis Create visualizations showing the relationship between study_time_hours and final_exam_score, and between attendance_percent and final_exam_score. Use scatter plots with clear axis labels.

Student segmentation Compare average final_exam_score across parental_education, internet_access, extracurricular_activities, and part_time_job categories. Use appropriate bar charts.

Dashboard filters and layout Add interactive dashboard filters for gender, final_grade, parental_education, internet_access, extracurricular_activities, and part_time_job. Apply them across all relevant visualizations. Organize the dashboard into a clean two-column layout with KPI cards at the top and charts below.

```

### Installing databricks CLi on windows

```
winget install Databricks.DatabricksCLI

```

### testing commands to verify 

```
 humanfirmware@darwin  ~/Desktop  databricks --version 
Databricks CLI v1.26.0

 humanfirmware@darwin  ~/Desktop  databricks -v        
Databricks CLI v1.26.0
 humanfirmware@darwin  ~/Desktop  


====>  login with your databricks workspace URL 

humanfirmware@darwin  ~  databricks  auth login --host  https://adb-7405619484706556.16.azuredatabricks.net --profile ashu-databricks-worksapce 
Profile ashu-databricks-worksapce was successfully saved
 humanfirmware@darwin  ~  
 humanfirmware@darwin  ~  


 humanfirmware@darwin  ~  databricks auth profiles     
Name                       Host                                                 Valid
delvex-admin (Default)     https://adb-7405619110216371.11.azuredatabricks.net  NO
delvex-account             https://accounts.azuredatabricks.net                 NO
delvex-centralus           https://adb-7405618421795651.11.azuredatabricks.net  NO
delvex-northeu             https://adb-7405619872986045.5.azuredatabricks.net   NO
delvex-centralIND          https://adb-7405610677226914.14.azuredatabricks.net  NO
delvex-ukwest              https://adb-7405619484706556.16.azuredatabricks.net  NO
ashu-databricks-worksapce  https://adb-7405619484706556.16.azuredatabricks.net  YES
 humanfirmware@darwin  ~  



====>


27  databricks workspace list  --profile ashu-databricks-worksapce /Users/ashutoshh@delvex.io
10328  databricks auth profiles
10329  databricks  auth switch --profile ashu-databricks-worksapce
10330  databricks auth profiles
10331  databricks workspace list  /
10332  databricks cluster list 
10333  databricks clusters list 
10334  databricks current-user me 



```
