# Student Performance Dashboard

An Excel dashboard for analysing the marks, grades and admissions of 500 students, with interactive filters, charts, summary tables and lookup formulas.

**File:** `Ashwini_Excel_Dashboard.xlsx`

## Features

- Filters for Course, Gender, City and admission month range (From / To)
- KPI cards: students, average score, highest average, pass rate, A/A+ share and at-risk students
- 9 charts across the `Dashboard` and `Charts` sheets
- Student lookup by ID or e-mail, and a Top 10 list
- 12 automated data quality checks

## Sheets

| Sheet | Purpose |
|---|---|
| `Dashboard` | Filters, KPI cards and 5 charts |
| `Charts` | 4 further charts based on `Pivot_Tables` |
| `Pivot_Tables` | Formula-based summaries: Course × Grade, Department × Subject, City × Gender, monthly admissions |
| `Formulas` | Student lookup, IF logic, reverse lookup and Top 10 |
| `Data_Cleaning` | Data quality checks with PASS / REVIEW status |
| `Clean_Data` | Main data table (`tblStudents`) with calculated columns |
| `Raw_Data` | Source data |
| `Calc` | Helper calculations for the Dashboard (do not edit) |

## How to use

1. Open the file in Microsoft Excel 2019 or Microsoft 365 (`MAXIFS` is used).
2. On `Dashboard`, choose values from the Course, Gender, City, From and To dropdowns. Select **All** to remove a Course, Gender or City filter.
3. On `Formulas`, enter a Student ID in `B5`, a subject in `B15` or an e-mail in `B25`.

## Dashboard charts

- Grade Distribution
- Average Score % by Course
- Average Marks by Subject
- Gender Split
- Monthly Admissions (Timeline)

## Charts sheet

- Grades by Course (stacked)
- Average Marks: Department × Subject
- Students by City
- Admissions by Month

## Data columns (`Clean_Data`)

| Group | Columns |
|---|---|
| Student | Student ID, First Name, Last Name, Age, Gender, City, Email |
| Academic | Course, Department, Admission Date |
| Marks | Maths, English, Science, Computer, Social Science |
| Results | Total Marks, Average, Grade, Result |
| Calculated | Admission Month, Performance, Scholarship, Rank |

## Business rules

**Pass mark:** 40%

| Average % | Performance band |
|---|---|
| 85 and above | Outstanding |
| 70 to below 85 | Very Good |
| 55 to below 70 | Good |
| 40 to below 55 | Needs Improvement |
| Below 40 | At Risk |

**Scholarship** (requires a Pass): 75 and above is Eligible, 65 to below 75 is Partial, otherwise Not Eligible.

## Snapshot (all filters on All, 2025)

| Metric | Value |
|---|---|
| Students | 500 |
| Average score | 67.7% |
| Highest average | 94.4% |
| Pass rate | 100% |
| Grade A / A+ share | 7% |
| At-risk students | 0 |

## Excel techniques used

`COUNTIFS`, `AVERAGEIFS`, `MAXIFS`, `VLOOKUP`, `INDEX`/`MATCH`, nested `IF`, `SUMPRODUCT`, `RANK`, dynamic named ranges (`OFFSET`), data validation and conditional formatting.

## Notes

- `Pivot_Tables` are formula-based, not Excel PivotTables, and do not follow the Dashboard filters. The same applies to the charts on the `Charts` sheet.
- The Monthly Admissions chart follows the Course, Gender and City filters, but not the From / To range.
- The Course chart does not apply the Course filter, and the Gender chart does not apply the Gender filter, so that all categories stay comparable.
