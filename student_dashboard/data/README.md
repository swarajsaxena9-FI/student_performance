# Data

| File | Description |
|---|---|
| `StudentsPerformance.csv` | Original dataset from Kaggle ([Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)). This is the file the Power BI model reads. 1,000 rows, 8 columns. |
| `students_performance_cleaned.csv` | The same rows after the Power Query steps, including the five derived columns. Provided for reference and for analysis outside Power BI. |

## Data Dictionary

| Column | Type | Source | Description | Values |
|---|---|---|---|---|
| `gender` | Text | Original | Student gender | female (518), male (482) |
| `race/ethnicity` | Text | Original | Anonymised race/ethnicity group | group A (89), B (190), C (319), D (262), E (140) |
| `parental level of education` | Text | Original | Highest education level of the student's parents | some high school (179), high school (196), some college (226), associate's degree (222), bachelor's degree (118), master's degree (59) |
| `lunch` | Text | Original | Lunch programme | standard (645), free/reduced (355) |
| `test preparation course` | Text | Original | Whether the student completed the test preparation course | completed (358), none (642) |
| `math score` | Whole number | Original | Math exam score | 0 to 100, mean 66.1 |
| `reading score` | Whole number | Original | Reading exam score | 17 to 100, mean 69.2 |
| `writing score` | Whole number | Original | Writing exam score | 10 to 100, mean 68.1 |
| `Average Score` | Decimal | Derived | Mean of the three scores, rounded to 2 decimals | 9.0 to 100.0, mean 67.8 |
| `Passed All Subjects` | Text | Derived | "Yes" if every subject score is at least 40 (assumed pass mark) | Yes (949), No (51) |
| `Performance Band` | Text | Derived | Band based on `Average Score` | Excellent (80+) 198, Good (70-79) 261, Average (60-69) 256, Below Average (50-59) 182, Needs Support (<50) 103 |
| `Band Order` | Whole number | Derived | Sort order for `Performance Band` (1 = Excellent ... 5 = Needs Support) | 1 to 5 |
| `Education Order` | Whole number | Derived | Sort order for parental education (1 = some high school ... 6 = master's degree) | 1 to 6 |

## Quality Checks

- No missing values in any column.
- No duplicate rows.
- No leading or trailing spaces in text columns (a trim step is kept in Power Query as a safeguard).
- One student has a math score of 0. It is kept as a valid score.
