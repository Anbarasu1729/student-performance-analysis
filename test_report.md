# Test Report - Student Performance Analysis

Expected values come from the cleaned data (497 rows). Fill the Actual and Result columns after running each test on the dashboard.

| ID | Scenario | Expected | Actual | Result |
|---|---|---|---|---|
| TC_STU_01 | Average Math KPI vs Power Query average of math_score | Both = 66.49 | | |
| TC_STU_02 | Check cleaned data for duplicate rows | 0 duplicates, 497 rows | | |
| TC_STU_03 | Select Gender = Female in the slicer | All KPIs and charts update. Total Students = 255 | | |
| TC_STU_04 | Select Gender = Male and Parental Education = High School together | Only matching students are shown on all charts and KPIs | | |
| TC_STU_05 | Sum of students by parental education vs Total Students | 131 + 102 + 116 + 108 + 40 = 497 | | |
| TC_STU_06 | Check KPI values with no filter | Total Students 497, Average Score 68.6, Pass % 95.4%, At-Risk 23 | | |
| TC_STU_07 | Clear all filters | Dashboard returns to the full data view | | |
| TC_STU_08 | Review charts for titles, labels, number formats | All charts clear and easy to read | | |
| TC_STU_09 | Check blanks are not counted as 0 | Average Math stays 66.49 (not lower) | | |
