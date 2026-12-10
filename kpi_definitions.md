# KPI Definitions - Student Performance Analysis

All KPIs are DAX measures created in Power Pivot on the table `students`.
They respond to the Gender, Parental Education and Study Hours slicers.

**Pass mark = 50** (applied to Student Avg). With a pass mark of 40 only 1 student would fail, which gives no useful at-risk analysis.

| KPI | Meaning | Formula (DAX) | Value (all data) |
|---|---|---|---|
| Total Students | Number of students analysed | `COUNTROWS(students)` | 497 |
| Avg Math | Average math score (blanks ignored) | `AVERAGE([math_score])` | 66.49 |
| Avg Reading | Average reading score (blanks ignored) | `AVERAGE([reading_score])` | 70.14 |
| Avg Writing | Average writing score (blanks ignored) | `AVERAGE([writing_score])` | 69.15 |
| Average Score | Average of each student's own average across available subjects | `AVERAGE([Student Avg])` | 68.62 |
| Pass % | Share of students with Student Avg of 50 or more | `DIVIDE(CALCULATE(COUNTROWS(students),[Student Avg]>=50),[Total Students])` | 95.4% |
| At-Risk Students | Students with Student Avg below 50 | `CALCULATE(COUNTROWS(students),[Student Avg]<50)` | 23 |

## Notes

- **Student Avg** is a helper column made in Power Query: `List.Average({[math_score],[reading_score],[writing_score]})`. It ignores blank scores, so a student with one missing subject is averaged on the other two.
- **Why blanks are not 0:** a blank means "not recorded". Treating it as 0 would lower averages and wrongly mark students as failed.
- **Why DIVIDE and not "/":** DIVIDE returns blank instead of an error when a slicer selection has no students.
