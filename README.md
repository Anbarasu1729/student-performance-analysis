# Student Performance Analysis

An interactive Excel dashboard that analyses exam scores of 500 students to find weak subjects, the effect of gender and parental education, and students who are at risk.

## Dataset
- Source: student_performance_500.csv
- Rows: 500 (497 after cleaning), 8 columns
- Columns: student_id, gender, math_score, reading_score, writing_score, parental_education, study_hours, attendance_percentage

## Tools Used
Microsoft Excel (Power Query, Power Pivot, DAX, PivotTables, PivotCharts, Slicers), Git and GitHub.

## Project Structure
```
student-performance-analysis/
├── data/                 raw_student_data.csv
├── dashboard/            student_dashboard.xlsx
├── docs/
│   ├── business_questions.md
│   ├── data_cleaning_log.md
│   ├── kpi_definitions.md
│   ├── insights_report.md
│   ├── test_report.md
│   └── screenshots/
├── .gitignore
└── README.md
```

## Dashboard Features
- KPI cards: Total Students, Average Score, Pass %, At-Risk Students
- Charts: average score by subject, by gender, by parental education and by study hours
- Slicers: Gender, Parental Education, Study Hours (connected to all charts and KPI cards)

## KPI Summary
| KPI | Value |
|---|---|
| Total Students | 497 |
| Average Score | 68.62 |
| Pass % (pass mark 50) | 95.4% |
| At-Risk Students | 23 |
| Avg Math / Reading / Writing | 66.49 / 70.14 / 69.15 |

Formulas are in [KPI Definitions](docs/kpi_definitions.md).

## Key Findings
- Overall average is 68.6 with a 95.4% pass rate; 23 students are at risk.
- Math is the weakest subject (66.5) versus Reading (70.1) and Writing (69.2).
- Females score higher in Math (68.6 vs 64.4); males score higher in Writing (70.0 vs 68.3).
- Higher parental education goes with higher scores: Master 70.8 versus High School 66.4.
- Study hours and attendance show almost no relationship with scores in this data.

Full details and recommendations: [Insights Report](docs/insights_report.md)

## Data Cleaning
- 0 duplicates found
- Blank parental education (40) replaced with "Unknown"
- Blank scores, study hours and attendance kept as blank so averages are not lowered
- 3 students with no scores at all removed
- Helper column Student Avg added

See [Cleaning Log](docs/data_cleaning_log.md).

## Testing
9 test cases covering KPI accuracy, slicers, filter combinations and chart formatting. See [Test Report](docs/test_report.md).

## Screenshots
![Dashboard](docs/screenshots/01_dashboard_full.png)

![Female filter](docs/screenshots/02_filter_gender.png)

## Problems Faced and Solutions
- Blank values were first replaced with 0, which would have lowered averages. Fixed by replacing them back with blanks, because real scores never go below 35.
- Removing every row with a blank would have deleted 45% of the data. Kept the rows and let DAX AVERAGE ignore blanks.

## How to Use
Open `dashboard/student_dashboard.xlsx` in Excel and use the slicers to filter all charts and KPIs.
