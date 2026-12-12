# HR Attrition & Workforce Analytics Dashboard (Power BI)

An end-to-end Power BI analytics project diagnosing employee turnover, overtime burnout, and salary exposure from messy HR records.

## Business Problem
HR teams often struggle to identify why talent is leaving when employee exports contain duplicates, inconsistent labels, and mixed date formats. This dashboard transforms raw HR data into an executive decision tool to pinpoint high-risk departments, tenure drop-offs, and compensation gaps.

## Tech Stack & Skills
- **Power BI Desktop** (Report Design, Interactive Slicers, Conditional Formatting)
- **Power Query (M)** (Data Cleaning, Deduplication, Type Standardization, Conditional Columns)
- **Data Modeling** (Star Schema: Fact & Dimension tables)
- **DAX** (`CALCULATE`, `DIVIDE`, `COUNTROWS`, `ADDCOLUMNS`, `CALENDAR`)

## Data Cleaning (Power Query ETL)
Cleaned **1,520 raw rows** (`hr_attrition_raw.csv`) down to **1,480 unique employee records**:
- Trimmed leading/trailing spaces and standardized casing on `FullName` and `Department`.
- Removed 40 duplicate `EmployeeID` rows.
- Unified inconsistent categories (`HR` → `Human Resources`, `M/F` → `Male/Female`, `Y/N` & `1/0` → `Yes/No`).
- Stripped `₹` and commas from `MonthlySalary_INR`, removed invalid negative `Age` values, and parsed mixed `HireDate` formats.
- Built `TenureBand` and `SalaryBand` columns with explicit `null` handling (`Unknown`).

## Star Schema & DAX Measures
Modeled into 4 tables: `Fact_Employees`, `Dim_Department`, `Dim_JobRole`, and `Dim_Date`.

Core DAX measures created in `_Measure`:
- `Total Employees`, `Active Employees`, `Attrition Count`
- `Attrition Rate %` & `Overtime Attrition Rate %`
- `Avg Monthly Salary` & `Attrition Salary Exposure`

## Dashboard Preview
### Page 1: Executive Overview
[screenshots/executive_overview.png]

### Page 2: Attrition Drivers & Risk
[screenshots/attrition_drivers.png]

## Files Included
- `HR_Attrition_Analytics.pbix` — Interactive Power BI Desktop report
- `hr_attrition_raw.csv` — Raw dataset before Power Query cleaning
- `HR_Attrition_Dashboard.pdf` — Exported 2-page PDF preview
-
