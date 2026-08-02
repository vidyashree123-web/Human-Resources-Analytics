# Human-Resources-Analytics
# Human Resources Analytics Dashboard — Power BI

## Project Overview
This project analyzes workforce data for a company with 3,520 employees across 15 departments and 4 business units, using **Power BI** to build a dashboard that gives HR leadership a single view of headcount, attrition, compensation, and employee wellbeing/satisfaction metrics.

## Business Problem
HR had employee records spread across many attributes (satisfaction, performance, salary, tenure, absenteeism) with no consolidated way to answer questions like:
- What does active vs. non-active (attrition) headcount look like by department, business unit, or demographic group?
- Are certain departments or job classifications paying below/above average, and is that linked to satisfaction or attrition?
- How do job satisfaction, work-life balance, and job involvement relate to performance ratings?
- Which groups have high sick-day usage or low leave balance that might signal burnout risk?

The dashboard turns the raw employee-level spreadsheet into an interactive tool for spotting these patterns.

## Data Source
| File | Description |
|---|---|
| `Human_Resources.xlsx` | Employee-level HR data: 3,520 records with department, business unit, demographics, compensation, tenure, and satisfaction/performance ratings |
| `Human_Resources_Final.pbix` | The finished Power BI report built on top of the Excel data |

**Coverage:** 3,520 employees · 15 departments · 4 business units (Seattle, New York City, Los Angeles, Houston) · Hire dates from 2013–2018

## Key Fields in the Dataset
- **Demographics**: Age, Gender, Marital Status, Education
- **Employment**: Department, Business Unit, Job Type (Full/Part Time), Employee Type (Active/Non-Active), Job Classification (White/Blue Collar/Other), Group
- **Tenure & Attendance**: Hire Date, Years in Current Role, Years Since Last Promotion, Sick Days, Leave Balance Days
- **Compensation**: Salary (range ~$70K–$120K)
- **Engagement & Performance**: Job Involvement, Job Satisfaction, Performance Rating, Relationship Satisfaction, Work-Life Balance

## Dashboard Features (Power BI)
- **Headcount overview** — total active vs. non-active employees, with breakdowns by department and business unit
- **Attrition analysis** — non-active employee trends sliced by demographics, department, and job classification
- **Compensation analysis** — average salary by department, gender, education, and job classification
- **Engagement & performance view** — job satisfaction, work-life balance, and job involvement cross-tabbed against performance rating
- **Attendance/burnout indicators** — sick days and leave balance by department or group
- **Interactive slicers** — filter by department, business unit, gender, education, and employee type for on-the-fly drill-down

## Tools & Skills Used
- **Power BI Desktop** — data modeling, DAX measures, dashboard design
- **Excel** — source data review and cleanup
- **DAX** — headcount and attrition-rate calculations, averages by category, comparative measures

## Key Insights (fill in once finalized)
> Suggested spots to summarize your findings after reviewing the dashboard:
- Which department(s) have the highest attrition (non-active) rate
- Whether attrition correlates with low job satisfaction or poor work-life balance
- Any pay gaps across gender, education, or job classification
- Departments/groups with unusually high average sick days (possible burnout signal)

## How to Use
1. Open `Human_Resources_Final.pbix` in Power BI Desktop.
2. Use the department/business unit/demographic slicers to filter the view.
3. Refresh the data if `Human_Resources.xlsx` is updated (Home → Refresh).

## Project Structure
```
├── Human_Resources.xlsx         # Employee-level source data
├── Human_Resources_Final.pbix   # Power BI dashboard
└── README.md                    # Project documentation
```

## Author
Vidyashree — Data Analyst
