# Data Model

## Overview

| Item | Value |
|---|---|
| Storage mode | Import |
| Tables | 1 (`StudentsPerformance`) |
| Rows | 1,000 (one row per student) |
| Columns | 8 source + 5 derived in Power Query |
| Measures | 17 |
| Relationships | None (single flat table) |
| Parameter | `FolderPath` (text): folder that contains `StudentsPerformance.csv` |

A single table is the right shape here: every attribute is a low-cardinality category at the same grain as the scores, there is no date dimension, and no second fact table to share dimensions with. Splitting the categories into dimension tables would add relationships without adding analytical value.

## Table: StudentsPerformance

| Column | Data type | Sort by | Notes |
|---|---|---|---|
| gender | Text | | |
| race/ethnicity | Text | | |
| parental level of education | Text | Education Order | Sorted from lowest to highest education level |
| lunch | Text | | |
| test preparation course | Text | | |
| math score | Whole number | | |
| reading score | Whole number | | |
| writing score | Whole number | | |
| Average Score | Decimal | | Derived |
| Passed All Subjects | Text | | Derived, pass mark 40 in every subject |
| Performance Band | Text | Band Order | Derived |
| Band Order | Whole number | | Derived, helper column |
| Education Order | Whole number | | Derived, helper column |

## Power Query Steps

| Step | Purpose |
|---|---|
| `Source` | Reads `FolderPath & "StudentsPerformance.csv"` (comma delimited, 8 columns). |
| `Promoted Headers` | Uses the first row as column names. |
| `Trimmed Text` | Trims the five text columns. |
| `Changed Type` | Sets text and whole-number types. |
| `Added Average Score` | `Number.Round((math + reading + writing) / 3, 2)`. |
| `Added Passed All Subjects` | "Yes" when all three scores are at least 40. |
| `Added Band Order` | 1 to 5 from `Average Score` thresholds 80 / 70 / 60 / 50. |
| `Added Performance Band` | Label looked up from `Band Order`. |
| `Added Education Order` | 1 to 6 for the six parental education levels (99 for any unexpected value). |

## Measure Folders

| Folder | Measures |
|---|---|
| 1 Core | Total Students, Avg Math Score, Avg Reading Score, Avg Writing Score, Avg Overall Score, Pass Rate %, Excellent %, Needs Support % |
| 2 Population Mix | Female Share %, Test Prep Completion %, Free/Reduced Lunch % |
| 3 Score Gaps | Test Prep Uplift (pts), Lunch Gap (pts), Math Gap Male vs Female (pts), Reading Gap Female vs Male (pts), Writing Gap Female vs Male (pts), Parent Degree Gap (pts) |

Definitions and DAX are in [DAX_Measures.md](DAX_Measures.md).

## Assumptions

- **Pass mark:** 40 in every subject. The dataset does not define a pass mark, so this is an analytical choice. It can be changed in the `Added Passed All Subjects` step.
- **Degree:** associate's, bachelor's and master's degrees count as "degree" in `Parent Degree Gap (pts)`. "Some college" does not.
