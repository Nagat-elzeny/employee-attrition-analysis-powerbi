# Atlas Lab – Employee Attrition Analysis (Power BI)

**Nagat Elzeny** · [LinkedIn](https://www.linkedin.com/in/nagat-elzeny-651584357) · [nagatelzeny79@gmail.com](mailto:nagatelzeny79@gmail.com)

A 4-page Power BI report on why employees leave, who leaves most, and what HR can do about it.

| Employees | Active | Left | Attrition Rate |
|:---:|:---:|:---:|:---:|
| 1,470 | 1,233 | 237 | **16.1%** |


## 🎯 Objective

Understand **why employees leave**, **which groups have the highest attrition**, and **what the likely drivers are**, so HR can act on them.

Business questions:

1. What is the overall attrition rate?
2. Which departments and job roles lose the most employees?
3. Is attrition related to overtime, business travel or tenure?
4. How does attrition differ across hiring periods?

## 🛠️ What I Did

- Built the **data model** with fact and dimension tables and defined their relationships.
- Wrote **DAX measures** for headcount, attrition, salary, satisfaction and review dates.
- Designed a **4-page interactive report** with page navigation and an employee selector.
- Analysed the results and turned them into **recommendations**.

**Tools:** Power BI · DAX · Data Modelling

## 🗂️ Data Model

| Table | Content |
|---|---|
| `DimEmployee` | Employee details (department, job role, age, overtime, travel, etc.) |
| `FactPerformanceRating` | Performance reviews and satisfaction scores |
| `DimDate` | Calendar table |
| `DimEducationLevel` | Education level lookup |
| `DimRatingLevel` | Rating level lookup |
| `DimSatisfiedLevel` | Satisfaction level lookup |
| `_Measures` | DAX measures |

![Data Model](Modeling.PNG)

Employees and performance reviews sit at the centre, supported by date, education, rating and satisfaction lookups. Where a lookup serves several columns (such as satisfaction and rating levels), one relationship is active and the others are inactive.

## 📐 Key Measures

`TotalEmployees`, `ActiveEmployees`, `InactiveEmployees`, `% Attrition Rate`, `Attrition Rate Date`, `TotalEmployeesDate`, `AverageSalary`, `JobSatisfaction`, `EnvironmentSatisfaction`, `RelationshipSatisfaction`, `WorkLifeBalance`, `SelfRating`, `ManagerRating`, `LastReviewDate`, `NextReviewDate`

## 📊 Report Pages

### 1. Overview

![Overview](Overview.PNG)

The big picture of the workforce:

- Total, active and inactive employees, and the attrition rate.
- Hiring trends over time, split by attrition status.
- Active employees by department and job role.

### 2. Demographics

![Demographics](Demographics.PNG)

Who the employees are:

- Youngest and oldest employee.
- Employees by age group, and by age and gender.
- Employees by marital status.
- Headcount and average salary by ethnicity.

### 3. Performance Tracker

![Performance Tracker](Performance_Tracker.PNG)

A drill into a single employee, selected by name:

- Start date, last review and next review.
- Job, environment and relationship satisfaction over the years.
- Work-life balance, self rating and manager rating.

### 4. Attrition

![Attrition](Attrition.PNG)

The core analysis. It compares the attrition rate by:

- Department and job role
- Overtime
- Business travel frequency
- Years at the company
- Hire date

## 🔍 Key Findings

**Overall:** 237 of 1,470 employees left, an attrition rate of **16.1%**.

| Factor | Finding |
|---|---|
| Job role | Sales Representatives (**39.8%**), HR Recruiters (**37.5%**) and Data Scientists (**23.8%**) have the highest rates |
| Overtime | About **31%** with overtime vs. **10%** without |
| Business travel | About **25%** for frequent travellers, **15%** for some travel, **8%** for no travel |
| Tenure | Highest at 1 year (about **35%**) and under 1 year (about **32%**), much lower after 6 years |
| Hire year | The 2020 (about **22%**) and 2016 (about **21%**) hires have the highest rates, 2017 the lowest (about **10%**) |

**Likely drivers (to be confirmed):** workload from overtime, frequent travel, and difficulties in the first two years such as onboarding or unclear expectations.

## 💡 Recommendations

1. Monitor overtime and rebalance workload in the teams that rely on it.
2. Review travel frequency and offer remote alternatives or compensation.
3. Strengthen onboarding, mentoring and check-ins during the first two years.
4. Run exit and stay interviews for Sales Representatives, Recruiters and Data Scientists.

> Note: these factors are associated with attrition; the report alone does not prove they cause it.

## 🚀 How to Open

1. Download `Attrition_Project.pbix`.
2. Open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

## 📬 Contact

**Nagat Elzeny** · [LinkedIn](https://www.linkedin.com/in/nagat-elzeny-651584357) · [nagatelzeny79@gmail.com](mailto:nagatelzeny79@gmail.com)
