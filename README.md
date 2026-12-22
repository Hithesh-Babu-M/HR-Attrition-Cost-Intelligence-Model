# HR Attrition Cost Intelligence Model

## Business Problem
In this HR dataset, **16.1% of employees (237 of 1,470) have left the company**. If each
departure costs the company between 50% and 150% of that employee's annual salary
(an assumption, not a figure from the data), the replacement cost of these departures
is an estimated **$6.8M to $20.4M**. The dataset does not state a time period, so these
are totals for the departures recorded, not an annual rate. The project looks at which
roles and working conditions go with higher attrition and where the replacement cost
is concentrated.

## Key Findings

- **Sales Representatives have the highest attrition rate: 39.8%** (33 of 83), against
  2.5% for Research Directors (2 of 80) and 4.9% for Managers (5 of 102). Laboratory
  Technicians (23.9%) and Human Resources (23.1%) are also well above the 16.1% average.
- **Most of the cost sits in larger roles, not in Sales Representatives.** Under the
  50% scenario, Sales Executives account for 38% of the replacement cost (57 leavers),
  Laboratory Technicians 16% and Research Scientists 12%. Sales Representatives are 7%
  because there are few of them and their salaries are low.
- **Overtime goes with higher attrition.** Employees working overtime left at
  **30.5%** (416 employees), nearly 3 times the rate of those who did not (**10.4%**,
  1,054 employees). The gap appears inside 8 of the 9 job roles, not only overall.
- **Department does not explain the overtime pattern.** Overtime rates are similar
  across departments (27.0% to 28.7%). Sales Representatives also work overtime at about
  the same rate as other roles (28.9%), so overtime does not explain why they leave more:
  even Sales Representatives without overtime leave at 28.8%.
- **Sales Representatives who leave have short tenure.** They average **2.1 years** at
  the company, against 3.5 for those who stay. Only 33 Sales Representatives left, so
  treat this as a pattern to check, not a conclusion.
- Only 5 Managers and 2 Research Directors left, too few to say anything about senior
  departures, so no tenure comparison is drawn for them.

## Cost Model Methodology
Replacement cost is estimated as a percentage of each departed employee's annual
salary (MonthlyIncome x 12). The 50% to 150% range is a commonly quoted rule of thumb,
not a figure derived from this dataset, so three scenarios are shown rather than one
number. The same percentage is applied to every departed employee in each scenario; the
model does not vary it by role.

| Assumption | Estimated Total Cost of Departures |
|---|---|
| 50% of salary (low) | $6,807,246 |
| 100% of salary (middle) | $13,614,492 |
| 150% of salary (high) | $20,421,738 |

## Dashboard

![Attrition Dashboard](images/dashboard_screenshot.png)

The dashboard shows employee count (1.47K), attrition rate (16.12%), the total
replacement cost under the 50% scenario (6.81M), and attrition rate by job role.

## Tools & Methods

| Tool | Purpose |
|---|---|
| **Python (pandas)** | Data inspection, cost modeling, tenure and segment analysis |
| **SQL (SQLite)** | Attrition rate by role and overtime; 50% cost scenario with CASE WHEN |
| **Power BI (DAX)** | Interactive dashboard with live-recalculating measures |

## Data Cleaning Notes
- Removed 3 columns with a single value across all 1,470 employees
  (`EmployeeCount`, `StandardHours`, `Over18`), confirmed with `.unique()` before
  dropping.
- No missing values in any of the 35 original columns, and no duplicate rows.
- Rating-scale columns (Education, JobSatisfaction, WorkLifeBalance, etc.) are stored as
  integers (for example WorkLifeBalance: 1 = Bad, 4 = Best) and were kept as they are.
  Averages of these values need the scale in mind when read.

## Limitations
- This is one snapshot with no time period, so there is no annual attrition rate and no
  trend.
- The findings show association, not cause. For example, the data does not show that
  overtime makes people leave.
- Several groups are small (33 Sales Representatives who left, 5 Managers, 2 Research
  Directors), so their percentages move a lot with a few people.
- The replacement-cost percentages are assumptions.
- IBM describes this as a sample dataset, so findings should not be read as describing
  a real company (please confirm on the Kaggle page).

## Project Structure
```
data/           Raw and cleaned datasets
notebooks/      Python analysis scripts
sql/            SQLite database and finalized queries
powerbi/        Power BI dashboard file (.pbix)
images/         Dashboard screenshots
```

## Dataset
[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
(Kaggle): 1,470 employees, 35 features.
