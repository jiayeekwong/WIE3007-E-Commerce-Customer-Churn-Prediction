# Dataset Schema

## Domain
E-commerce customer churn prediction

## Target variable
- `Churn`: 0 = Retained, 1 = Churned
- Planned distribution: ~75% retained, ~25% churned

## Features
| Column | Type | Description |
|---|---|---|
| Customer_ID | ID | Unique customer identifier |
| Customer_Age | int | Customer age |
| Membership_Duration | int | Months as member |
| Purchase_Frequency | int/float | Number of purchases in a period |
| Average_Order_Value | float | Average spend per order |
| Days_Since_Last_Purchase | int | Recency |
| Return_Rate | float | Proportion of returned orders (0–1) |
| Complaint_Count | int | Number of complaints |
| Membership_Tier | category | Bronze / Silver / Gold / Platinum |
| Customer_Feedback | text | Free-text review/complaint |
| Churn | 0/1 | Target variable |

## Data quality notes (v2)
- Missing values present in `Average_Order_Value` and `Return_Rate` (for imputation practice)
- Feature distributions between churn classes intentionally overlap
