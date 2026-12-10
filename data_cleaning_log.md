# Data Cleaning Log - Student Performance Analysis

**Dataset:** student_performance_500.csv (500 students, 8 columns)
**Tool:** Excel Power Query
**Rows before cleaning:** 500
**Rows after cleaning:** 497

## Columns
student_id, gender, math_score, reading_score, writing_score, parental_education, study_hours, attendance_percentage

## Cleaning Steps

| # | Issue | Column(s) | Action | Rows affected |
|---|---|---|---|---|
| 1 | Duplicate rows | All columns (student_id is also unique) | Checked, none found | 0 |
| 2 | Missing parental education | parental_education | Replaced blank with "Unknown" so these students stay in the analysis and show up in the slicer | 40 |
| 3 | Missing scores | math_score, reading_score, writing_score | Blank cells kept as blank (not 0). DAX AVERAGE ignores blanks, so averages stay correct | 50 per column before step 4 (47 per column after) |
| 4 | Students with no score at all | math, reading and writing all blank | Rows removed, there is nothing to analyse | 3 |
| 5 | Missing study hours / attendance | study_hours, attendance_percentage | Blank cells kept as blank. Guessing values would add false data | 50 per column |
| 6 | Wrong data types | scores, study_hours, attendance_percentage | Set to Decimal Number; student_id to Whole Number; gender and parental_education to Text | All rows |
| 7 | Helper column added | Student Avg | Custom column `List.Average({[math_score],[reading_score],[writing_score]})`, which ignores blanks | 497 |

## Final Result

- Duplicates removed: 0
- Rows removed: 3 (no scores at all)
- Missing values filled: 40 (parental_education = "Unknown")
- Blank scores, study hours and attendance kept as blank on purpose
- No genuine 0 values exist (minimum scores: math 35, reading 40, writing 38)
- Final dataset loaded into the Excel Data Model

## Problems Faced and Solutions

- **Blank values were first replaced with 0.** Real minimum scores are 35 and above, so every 0 was fake and would have lowered averages and counted as a failure. Fixed by replacing 0 back to null (and removing the Replaced Value step). Lesson: never fill missing scores with 0.
- **Removing every row with any blank would lose 45% of the data.** 227 of 500 rows have at least one blank. Kept the rows and let DAX ignore blanks instead.
