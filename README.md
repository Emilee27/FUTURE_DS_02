# FUTURE_DS_02: Customer Retention & Churn Analysis

Future Interns | Data Science & Analytics | Task 2

Analysis of the Telco Customer Churn dataset to identify churn patterns, key retention drivers and customer lifetime trends, with recommendations to reduce customer loss.

Tool: Microsoft Excel (PivotTables, PivotCharts, dashboard)
Dataset: WA_Fn-UseC_-Telco-Customer-Churn.csv (7,043 rows, 21 columns)

## Dashboard

![Telco Churn Dashboard](Dashboard.png)


## Headline KPIs

| Metric | Value |
|---|---|
| Total customers | 7,032 |
| Churned customers | 1,869 |
| Churn rate | 26.6% |
| Average monthly charge | 64.80 |

## Data Preparation

- 11 rows had blank TotalCharges. All were new customers with tenure 0, so they were excluded, leaving 7,032 customers.
- TotalCharges was converted to numeric.
- Customers were grouped by tenure into 0–12, 13–24, 25–48 and 49–72 months.

## Key Insights

1. Contract type is the strongest driver. Month-to-month churn is 42.7%, versus 11.3% for one-year and 2.8% for two-year contracts. Month-to-month customers are 88.6% of all churners.
2. Early tenure is the danger zone. Churn is 47.7% in months 0–12 and drops to 9.5% after month 49. About 42% of churners leave within 6 months.
3. Fiber optic customers churn the most. Churn is 41.9% for fiber, 19.0% for DSL and 7.4% for customers with no internet. Churners pay more on average (74.40 vs 61.30 per month).
4. Support and security services protect against churn. Without tech support, churn is 41.6% (15.2% with it). Without online security, it is 41.8% (14.6% with it).
5. Electronic check users churn at 45.3%. Every other payment method sits at roughly 15–19%.
6. Other at-risk groups: senior citizens (41.7% vs 23.7%), customers with no partner (33.0% vs 19.7%) and customers with no dependents (31.3% vs 15.5%).
7. Riskiest combinations: month-to-month with fiber (54.6%) and month-to-month with electronic check (53.7%).

## Customer Lifetime

| | Average tenure (months) |
|---|---|
| Retained customers | 37.7 |
| Churned customers | 18.0 |

Churned customers leave at roughly half the tenure of retained ones, which shows how much value is lost early.

## Recommendations

1. Move month-to-month customers to longer contracts. Offer a discount or perk for a 1-year switch, targeting customers in months 6–12 first.
2. Run a 90-day onboarding program. Use check-in calls, a welcome offer and early issue resolution.
3. Bundle tech support and online security free for 3–6 months for fiber customers. Also review fiber pricing and service quality.
4. Encourage automatic payment. Offer a small bill credit for switching from electronic check to card or bank transfer.
5. Build a churn-risk score from the strongest drivers and flag high-risk customers for proactive retention offers.
6. Offer senior-friendly support and family or partner plans.

## Limitations

- Findings show association, not proven causation.
- The dataset has no churn-reason field, so reasons are inferred from patterns.
- The data is a single snapshot, so true time-based cohort retention curves are not possible.

## Repository Contents

- WA_Fn-UseC_-Telco-Customer-Churn.csv: raw dataset
- Telco_Churn_Task02.xlsx: Excel workbook with pivot tables and dashboard
- Dashboard.png: dashboard screenshot
- README.md: this report
