# Blackmores – HR Analytics: Staff Attrition Dashboard (Tableau)

> **Disclaimer:** This is a portfolio project built on **synthetic (fictional) HR data**. It is not affiliated with, endorsed by, or connected to Blackmores Group (or its parent company, Kirin Holdings), and uses no real Blackmores employee data. The Blackmores name is used only to describe the business scenario. No Blackmores logos or brand images are used.

![Dashboard overview](images/dashboard-overview.png)

## Business question

In this simulated scenario, the HR team at an Australian health and wellness company wants to understand why staff are leaving:

1. What is the overall **attrition rate**, and how many employees are still active?
2. Which **departments** lose the most people?
3. Does attrition differ by **gender and age group**?
4. Which **education backgrounds** are most common among leavers?
5. How **satisfied** are employees in each job role, and where should HR focus first?

*(Edit this section if your brief was worded differently.)*

## Dataset

| Item | Detail |
|---|---|
| Source | Synthetic (fictional) HR dataset used for a mentored analytics project *(confirm source, e.g. IBM HR Analytics sample)* |
| Employees | 1,470 |
| Departments | R&D, Sales, Human Resources |
| Job roles | 9 (e.g. Sales Executive, Research Scientist, Laboratory Technician) |
| Fields | Age, gender, department, job role, education field, job satisfaction (1–4), attrition (Yes/No) *(confirm column names)* |

No real employee data is used, and all records are fictional.

## Tools and approach

- **Data checks** – reviewed data types, blanks and duplicates before building the views
- **Calculated fields** – attrition count, attrition rate, active employees and age-group bands (Under 25, 25–34, 35–44, 45–54, Over 55)
- **KPI cards** – employee count, attrition count, attrition rate, active employees and median age
- **Visuals** – department pie chart, age histogram with an adjustable **bin-size parameter**, education field bar chart, gender bar chart, donut charts for attrition by gender within each age group, and a highlight table of job satisfaction by job role
- **Interactive filter** – Education level filter that updates the whole dashboard

## Key findings

| Metric | Value |
|---|---|
| Employees | **1,470** |
| Leavers (attrition count) | **237** |
| Attrition rate | **16.12%** |
| Active employees | **1,233** |
| Median age | **36** |

1. **About 1 in 6 employees left.** 237 of 1,470 staff left, an attrition rate of 16.1%.
2. **R&D accounts for most leavers.** R&D made up 133 leavers (56%), Sales 92 (39%) and HR 12 (5%). R&D is also the largest department, so its rate should be checked against headcount before drawing conclusions.
3. **Early-career staff leave most.** Employees aged 25–34 made up 112 leavers (47%), and staff under 35 made up 63% (150 of 237), even though the median age is 36. Attrition falls sharply after 45 (36 leavers aged 45 and over, 15%).
4. **Men made up more of the leavers.** 150 leavers were male (63%) and 87 female (37%). In every age group, more men left than women, with the biggest gap at 25–34 (69 men vs 43 women).
5. **Science and medical backgrounds dominate leavers.** Life Sciences (89) and Medical (63) together make up 64% of leavers, which lines up with the R&D and lab roles.
6. **Job satisfaction is a warning sign.** 569 employees (39%) rated their job satisfaction 1 or 2 out of 4. Human Resources has the highest share of low ratings (26 of 52, 50%), and Laboratory Technicians have the largest number of low ratings in a technical role (104 of 259, 40%).

## Recommendations

- **Focus retention on the 25–34 group**: clear career paths, mentoring and a 12-month check-in for early-career staff, especially in R&D.
- **Run stay interviews and exit surveys in R&D and lab roles** to find out whether pay, workload or growth is driving people out.
- **Act on low job satisfaction** in Human Resources and Laboratory Technician roles first, with quick pulse surveys and manager follow-up.
- **Compare attrition rates against headcount** by department, gender and role (not only counts) to confirm which groups are truly at higher risk.
- **Track attrition monthly** on this dashboard so HR can see whether the actions are working.

## Repository contents

```
├── README.md
├── Blackmores_HR_Attrition.twbx   # Tableau packaged workbook (or link to Tableau Public)
└── images/                        # dashboard screenshot
```

## How to open

1. View the interactive version on Tableau Public: *(paste your Tableau Public link here)*
2. Or download `Blackmores_HR_Attrition.twbx` and open it in [Tableau Public Desktop](https://www.tableau.com/products/public/download) (free).
3. Use the **Education** filter (top right) and the **Age Bin Size** slider to explore.

## About me

**Preetha Sekar** – Junior Data Analyst, Sydney | Excel · SQL · Power BI · Tableau · Python
[LinkedIn](https://www.linkedin.com/in/preethasekar) · Open to junior and graduate data analyst roles.
