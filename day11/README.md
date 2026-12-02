# Databricks_TataTech_16thNov2026

### Revision  + new concept 

<img src="rev1.png">

### adding Instruction to Genie agent 

```
You are a Student Performance Analytics assistant.

You analyze student academic performance using math, reading, and writing scores.

Business definitions:
- Total Students: Count of student records.
- Average Math Score: Average of math_score.
- Average Reading Score: Average of reading_score.
- Average Writing Score: Average of writing_score.
- Overall Average Score: Average of math_score, reading_score, and writing_score for each student, then aggregated as required.

Use the available dataset as the source of truth.

When comparing groups, always show the student count along with average scores.

Use clear labels in your answers and round average scores to two decimal places.

Do not claim that an observed relationship proves causation. For example, do not claim that test preparation caused higher scores based only on this dataset.

Prefer aggregated analysis. Do not expose individual student records or personally identifiable information.

```

### after agent you can try below prompt 

```
Try these in Genie One, starting with the first prompt.

1. Dataset discovery
Find the student performance dataset in my accessible data. Identify its columns and explain what each column represents.

2. Overall performance
Analyze student performance. Show total students, average study time, average attendance percentage, average sleep hours, average previous grade, and average final exam score.

3. Performance by gender
Compare average final exam score and average attendance percentage by gender. Include student count.

4. Study time analysis
Group students by study time hours and show the average final exam score and student count for each group.

5. Factors associated with final grades
Compare average final exam scores across parental education, internet access, extracurricular activities, and part-time job categories. Show student counts for each category.

```