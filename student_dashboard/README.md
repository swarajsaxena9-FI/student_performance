# Student Exam Performance Dashboard (Power BI)

An interactive two-page Power BI report that analyses the math, reading and writing scores of 1,000 students and identifies which background factors (test preparation, lunch type, gender, parental education and race/ethnicity group) are most strongly associated with exam results.

The project is stored as a **Power BI Project (PBIP)**: the semantic model is in TMDL and the report is in PBIR (enhanced metadata) format, so every measure, query and visual is plain text and fully reviewable in Git.

![Overview page](screenshots/page1-overview.png)

---

## Business Problem

A school wants to know where to focus limited academic-support resources. The questions behind this report are:

1. How are students performing overall and in each subject?
2. Which student groups score lowest, and by how much?
3. Does the test preparation course actually improve results, and for whom?
4. Which combination of factors marks a student as most at risk of falling below a 50-point average?

## Dashboard Pages

| Page | Visuals | Question it answers |
|---|---|---|
| **1. Overview** | Slicers (gender, lunch type, test preparation, race/ethnicity); KPI cards (students, average overall, math, reading, writing, pass rate); subject scores by gender; average score by parental education; performance-band donut; average score by race/ethnicity group; parental education summary table | How are students performing, and how do results differ across groups? |
| **2. Score Drivers** | Slicers (gender, race/ethnicity, parental education); gap KPI cards (test preparation uplift, lunch gap, math and reading gender gaps, share needing support); subject scores by test preparation and by lunch type; parental education x test preparation matrix; pass rate by lunch type and test preparation | Which factors move scores the most, and where should support be targeted? |

Page navigation buttons in the header link the two pages. All slicers are dropdowns and are grouped so a selection on one page carries to the other where the same field appears.

## Dashboard Preview

| Overview | Score Drivers |
|---|---|
| ![Overview](screenshots/page1-overview.png) | ![Score Drivers](screenshots/page2-score-drivers.png) |

*Design previews rendered from the report layout using the actual data. See [screenshots/README.md](screenshots/README.md).*

## Key Insights

All figures were computed from the full dataset (1,000 students, no filters).

| # | Insight | Evidence |
|---|---|---|
| 1 | Overall performance is moderate and the pass rate is high. | Average overall score **67.8**; **94.9%** of students score at least 40 in all three subjects. |
| 2 | Math is the weakest subject. | Average math **66.1** vs reading **69.2** and writing **68.1**; 40 students (4.0%) score below 40 in math. |
| 3 | Lunch type is the single largest gap. | Standard-lunch students average **8.6 points** higher than free/reduced-lunch students (70.8 vs 62.2). Pass rate 98.1% vs 89.0%. |
| 4 | Test preparation works across every parental education level. | Completers average **7.6 points** higher (72.7 vs 65.0). The uplift is positive in all six parental education groups, from 4.1 points (master's degree) to 9.4 points (some college). |
| 5 | Gender gaps run in opposite directions by subject. | Male students lead math by **5.1 points**; female students lead reading by **7.1** and writing by **9.2** points. |
| 6 | Parental education matters, but less than lunch or preparation. | Students whose parents hold a degree average **5.1 points** more; averages range from 63.1 (high school) to 73.6 (master's degree). |
| 7 | Risk is concentrated in one segment. | Students with free/reduced lunch **and** no test preparation are 22.4% of the cohort but **47.6%** of the students averaging below 50 (49 of 103). Their pass rate is 85.3% vs 99.6% for standard-lunch students who completed preparation. |
| 8 | Race/ethnicity group averages rise steadily from group A to group E. | 63.0 (group A) to 72.8 (group E). Group labels are anonymised in the source, so no further interpretation is possible. |

## Recommendation

Prioritise enrolment in the test preparation course for students on free or reduced-price lunch. This segment carries almost half of the students who need support, and completing preparation lifts its average by 8.8 points (59.0 to 67.8) and its pass rate from 85.3% to 95.4%. Pair this with targeted math support, since math is the weakest subject overall and the subject where female students trail most.

## Data Preparation

All transformations are done in Power Query (M) so the model refreshes cleanly from the raw CSV:

1. **Source:** `StudentsPerformance.csv` is read through a `FolderPath` text parameter, so the project can be opened on any machine by changing one value.
2. **Trim text:** all five text columns are trimmed as a safety step (the current file has no stray spaces).
3. **Data types:** scores set to whole numbers, categories to text.
4. **Average Score:** mean of the three subject scores, rounded to 2 decimals.
5. **Passed All Subjects:** "Yes" when math, reading and writing are all at least 40. The pass mark of 40 is an analytical assumption, because the dataset does not define one.
6. **Performance Band and Band Order:** Excellent (80+), Good (70-79), Average (60-69), Below Average (50-59), Needs Support (<50), with an order column used for sorting.
7. **Education Order:** numeric order (some high school = 1 ... master's degree = 6) used as the sort-by column for parental education.

Data-quality checks on the source: 1,000 rows, 8 columns, no missing values, no duplicate rows, no leading or trailing spaces. One student has a math score of 0; it was kept because it is a valid score on a 0-100 scale. Details are in [docs/Data_Model.md](docs/Data_Model.md) and the data dictionary in [data/README.md](data/README.md).

## Data Model

A single flat table, `StudentsPerformance` (1,000 rows), with 8 source columns, 5 derived columns and 17 measures in three display folders (`1 Core`, `2 Population Mix`, `3 Score Gaps`). A star schema is not needed because every attribute is a low-cardinality category on the same grain (one row per student). See [docs/Data_Model.md](docs/Data_Model.md).

## Key DAX Measures

```dax
Pass Rate % =
DIVIDE(
    CALCULATE([Total Students], StudentsPerformance[Passed All Subjects] = "Yes"),
    [Total Students]
)

Test Prep Uplift (pts) =
CALCULATE([Avg Overall Score], StudentsPerformance[test preparation course] = "completed")
    - CALCULATE([Avg Overall Score], StudentsPerformance[test preparation course] = "none")

Lunch Gap (pts) =
CALCULATE([Avg Overall Score], StudentsPerformance[lunch] = "standard")
    - CALCULATE([Avg Overall Score], StudentsPerformance[lunch] = "free/reduced")
```

The gap measures override only the column they compare, so they still respond to every other slicer. For example, selecting "female" on the Score Drivers page shows the test preparation uplift for female students only. The full list with explanations is in [docs/DAX_Measures.md](docs/DAX_Measures.md).

## Repository Structure

```
student-exam-performance-dashboard/
├── README.md
├── .gitignore
├── dashboard/
│   ├── student_performance_dashboard.pbip           # open this file
│   ├── student_performance_dashboard.Report/        # PBIR report (2 pages)
│   └── student_performance_dashboard.SemanticModel/ # TMDL model, Power Query, measures
├── data/
│   ├── StudentsPerformance.csv                      # original dataset
│   ├── students_performance_cleaned.csv             # with derived columns
│   └── README.md                                    # data dictionary
├── docs/
│   ├── DAX_Measures.md
│   └── Data_Model.md
└── screenshots/
    ├── page1-overview.png
    └── page2-score-drivers.png
```

## How to Open

1. Install the latest **Power BI Desktop** (Windows).
2. Clone or download this repository, for example to `C:\PowerBI\student-exam-performance-dashboard\`.
3. Open `dashboard/student_performance_dashboard.pbip` (not the `definition.pbir` file).
4. If you saved the repository somewhere else: **Home > Transform data > Edit parameters**, set `FolderPath` to the full path of the `data\` folder, ending with a backslash.
5. **Home > Refresh**. The data cache is not stored in Git, so the first refresh is required.

## Tools Used

- Power BI Desktop (PBIP, TMDL, PBIR)
- Power Query (M) for data preparation
- DAX for measures
- Python (pandas) to verify every number quoted in this README
- Git and GitHub for version control

## Dataset

[Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams) by Jakki Seshapanpu on Kaggle. 1,000 rows of student demographics and exam scores. Please review the dataset page for its terms of use.

## Author

**Swaraj Saxena** – Data and AI consultant, Power BI trainer.
GitHub: [swarajsaxena9-FI](https://github.com/swarajsaxena9-FI)
