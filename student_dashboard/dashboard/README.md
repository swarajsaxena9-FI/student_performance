# Dashboard (Power BI Project)

| Path | Contents |
|---|---|
| `student_performance_dashboard.pbip` | Entry point. Open this file in Power BI Desktop. |
| `student_performance_dashboard.Report/` | Report definition in PBIR format: 2 pages (Overview, Score Drivers), one `visual.json` per visual. |
| `student_performance_dashboard.SemanticModel/` | Semantic model in TMDL format: the `StudentsPerformance` table, Power Query steps, the `FolderPath` parameter and 17 measures. |

The data cache (`.pbi/cache.abf`) and machine-specific settings (`.pbi/localSettings.json`) are excluded from Git, so run **Home > Refresh** after opening. See the main [README](../README.md#how-to-open) for setup.
