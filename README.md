<p align="center">
  <img src="images/banner.svg" alt="banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Excel-0b1030?style=for-the-badge&logo=microsoftexcel&logoColor=00f0ff" />
  <img src="https://img.shields.io/badge/PivotTables-0b1030?style=for-the-badge&logo=microsoftexcel&logoColor=7b61ff" />
  <img src="https://img.shields.io/badge/Dashboard-0b1030?style=for-the-badge&logo=databricks&logoColor=ff2bd6" />
</p>

# HR Analytics Dashboard (Excel)

An interactive HR dashboard built in Microsoft Excel from a dataset of **1,470 employee records**. It answers ten workforce questions about headcount, salary cost, education, job satisfaction, work-life balance, hiring trends and pay by tenure. The workbook also includes four Excel challenges on logical formulas, lookups, conditional aggregation and PivotTables, one of which uses a **14,000-row FMCG sales dataset**.

> Exam Week 1 assessment for the **AI Native Data Analytics** course at [OSTAD](https://ostad.app/en) (Batch 21).

![HR Dashboard](images/hr-dashboard.png)

## Business questions answered

| # | Question | Answer |
|---|----------|--------|
| 1 | How many current employees do we have? | **1,233** (employees with `Attrition = "No"`) |
| 2 | What is the total salary paid? | **9,559,309** |
| 3 | What is the split of current employees by gender? | 732 male (59%) and 501 female (41%) |
| 4 | What education levels do employees have? | Bachelor's is the largest group (473), followed by Master's (340) |
| 5 | How satisfied are employees with their jobs? | 776 of 1,233 (63%) rate their job satisfaction *High* or *Very High* |
| 6 | How do employees rate their work-life balance? | 62% rate it *Better*; only 4% rate it *Bad* |
| 7 | How do salaries and hiring change by month? | Hiring peaks in January (140 hires), and average salary peaks in October (6,944) |
| 8 | How do salaries spread by years at the company? | For full-time staff, average pay more than triples from under 1 year (3,901) to 15+ years (13,121) |
| 9 | How do salaries spread by total working years and gender? | Pay is close between genders in every band; at 21+ years it is 15,930 for men and 15,241 for women |
| 10 | Build a dashboard that brings all of this together. | See the screenshot above |

## What's in the workbook

| Sheet | What it shows |
|-------|---------------|
| **Dashboard** | KPI cards, 7 charts (doughnut, bar, pie and combo bar-plus-line) and summary panels |
| Challenge 1 | Nested `IF` logic: target-achievement and commission rules |
| Challenge 2 | Generating and cleaning lists with dynamic array formulas |
| Challenge 3 | `SUMIF` totals by month and by company |
| Challenge 4 | PivotTables on Dataset 1 (14,026 FMCG sales rows): delivered amount by territory, category and brand |
| Challenge 5 | The HR analysis behind the dashboard (Dataset 2) |
| Dataset 1 / Dataset 2 | Raw source data provided by the course |

## Skills demonstrated

- **KPI design:** choosing the four headline metrics and calculating them with `COUNTIF`, `SUM` and structured table references (e.g. `=COUNTIF(Dataset[Attrition],"No")`)
- **Segmentation:** using `COUNTIFS` and `AVERAGEIFS` to break headcount and salary down by gender, education, satisfaction, tenure band and experience band
- **Time analysis:** monthly hiring volume against average salary, shown on a dual-axis combo chart
- **PivotTables** on a dataset of more than 14,000 rows
- **Dashboard layout:** a consistent colour theme, a KPI strip, a supporting table panel and chart titles written as questions answered

## How to use

1. Download [`workbook/hr-analytics-dashboard.xlsx`](workbook/hr-analytics-dashboard.xlsx).
2. Open it in Microsoft Excel 365 or 2021. Some formulas use dynamic arrays, which older versions don't support.
3. Start on the **Dashboard** sheet, then open **Challenge 5** to see the calculations behind each chart.

## Tools

Microsoft Excel · PivotTables · Conditional aggregation functions · Excel charts

---
**Author:** Md. Ridwanul Kabir Mahi, BBA (MIS), BRAC University
