# Databricks_TataTech_16thNov2026


### Hello Masking & row level secuity 

### creating metrics view using yaml 

```
%sql
-- Creating metriv view
CREATE OR REPLACE VIEW
ashu_student_view_metrics
WITH METRICS
LANGUAGE YAML 
AS
$$
version: 1.1

comment: Student academic performance metrics

source: student_records_ashu

fields:
  - name: region
    expr: source.region

  - name: final_grade
    expr: source.final_grade

measures:
  - name: student_count
    expr: COUNT(1)

  - name: average_score
    expr: AVG(source.final_exam_score)

  - name: pass_percentage
    expr: >
      100.0 *
      SUM(CASE WHEN source.final_exam_score >= 50
      THEN 1 ELSE 0 END) / COUNT(1)
$$


```