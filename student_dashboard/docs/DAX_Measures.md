# DAX Measures

All measures live on the `StudentsPerformance` table and are grouped into display folders. Gap measures use `CALCULATE` to compare two groups, so they keep responding to every other slicer on the page.

## 1 Core

### Total Students

Number of student records in the current filter context.

```dax
Total Students =
COUNTROWS(StudentsPerformance)
```

Format: `#,0`

### Avg Math Score

Mean math score (0-100).

```dax
Avg Math Score =
AVERAGE(StudentsPerformance[math score])
```

Format: `0.0`

### Avg Reading Score

Mean reading score (0-100).

```dax
Avg Reading Score =
AVERAGE(StudentsPerformance[reading score])
```

Format: `0.0`

### Avg Writing Score

Mean writing score (0-100).

```dax
Avg Writing Score =
AVERAGE(StudentsPerformance[writing score])
```

Format: `0.0`

### Avg Overall Score

Mean of each student's average across the three subjects.

```dax
Avg Overall Score =
AVERAGE(StudentsPerformance[Average Score])
```

Format: `0.0`

### Pass Rate %

Share of students who scored at least 40 in all three subjects (pass mark is an analytical assumption, not part of the dataset).

```dax
Pass Rate % =
DIVIDE(CALCULATE([Total Students], StudentsPerformance[Passed All Subjects] = "Yes"), [Total Students])
```

Format: `0.0%`

### Excellent %

Share of students whose average score is 80 or higher.

```dax
Excellent % =
DIVIDE(CALCULATE([Total Students], StudentsPerformance[Band Order] = 1), [Total Students])
```

Format: `0.0%`

### Needs Support %

Share of students whose average score is below 50.

```dax
Needs Support % =
DIVIDE(CALCULATE([Total Students], StudentsPerformance[Band Order] = 5), [Total Students])
```

Format: `0.0%`

## 2 Population Mix

### Female Share %

Share of female students.

```dax
Female Share % =
DIVIDE(CALCULATE([Total Students], StudentsPerformance[gender] = "female"), [Total Students])
```

Format: `0.0%`

### Test Prep Completion %

Share of students who completed the test preparation course.

```dax
Test Prep Completion % =
DIVIDE(CALCULATE([Total Students], StudentsPerformance[test preparation course] = "completed"), [Total Students])
```

Format: `0.0%`

### Free/Reduced Lunch %

Share of students on free or reduced-price lunch (a common proxy for economic disadvantage).

```dax
Free/Reduced Lunch % =
DIVIDE(CALCULATE([Total Students], StudentsPerformance[lunch] = "free/reduced"), [Total Students])
```

Format: `0.0%`

## 3 Score Gaps

### Test Prep Uplift (pts)

Average overall score of students who completed test preparation minus those who did not. Overrides any test preparation filter.

```dax
Test Prep Uplift (pts) =
CALCULATE([Avg Overall Score], StudentsPerformance[test preparation course] = "completed")
- CALCULATE([Avg Overall Score], StudentsPerformance[test preparation course] = "none")
```

Format: `+0.0;-0.0;0.0`

### Lunch Gap (pts)

Average overall score of standard-lunch students minus free/reduced-lunch students. Overrides any lunch filter.

```dax
Lunch Gap (pts) =
CALCULATE([Avg Overall Score], StudentsPerformance[lunch] = "standard")
- CALCULATE([Avg Overall Score], StudentsPerformance[lunch] = "free/reduced")
```

Format: `+0.0;-0.0;0.0`

### Math Gap Male vs Female (pts)

Male average math score minus female average math score. Overrides any gender filter.

```dax
Math Gap Male vs Female (pts) =
CALCULATE([Avg Math Score], StudentsPerformance[gender] = "male")
- CALCULATE([Avg Math Score], StudentsPerformance[gender] = "female")
```

Format: `+0.0;-0.0;0.0`

### Reading Gap Female vs Male (pts)

Female average reading score minus male average reading score.

```dax
Reading Gap Female vs Male (pts) =
CALCULATE([Avg Reading Score], StudentsPerformance[gender] = "female")
- CALCULATE([Avg Reading Score], StudentsPerformance[gender] = "male")
```

Format: `+0.0;-0.0;0.0`

### Writing Gap Female vs Male (pts)

Female average writing score minus male average writing score.

```dax
Writing Gap Female vs Male (pts) =
CALCULATE([Avg Writing Score], StudentsPerformance[gender] = "female")
- CALCULATE([Avg Writing Score], StudentsPerformance[gender] = "male")
```

Format: `+0.0;-0.0;0.0`

### Parent Degree Gap (pts)

Average overall score of students whose parents hold an associate's, bachelor's or master's degree minus students whose parents do not.

```dax
Parent Degree Gap (pts) =
CALCULATE([Avg Overall Score], StudentsPerformance[Education Order] >= 4)
- CALCULATE([Avg Overall Score], StudentsPerformance[Education Order] <= 3)
```

Format: `+0.0;-0.0;0.0`
