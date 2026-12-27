## Executive Summary and Context

This analysis evaluates customer retention and churn dynamics using a synthetic dataset comprising 1,200 total customers, of whom 892 are retained and 308 have churned. This yields an overall baseline churn rate of 25.67%. 

Because the dataset is synthetic, all observed patterns, statistical relationships, and model performances must be interpreted as simulated representations of customer behavior rather than direct observations of a live commercial environment. Furthermore, feature importance metrics derived from the Decision Tree model describe associations within the data rather than proof of direct causation. 

---

## 1. Five Important Customer Behaviour Patterns Associated with Churn

Based on the exploratory data analysis and feature importance findings, five key patterns differentiate churned customers from retained customers:

1. **Extended Recency of Purchase:** Churned customers exhibit a substantially higher median time since their last purchase (163.5 days) compared to retained customers (35.0 days). 
2. **Lower Purchase Frequency:** Churned customers show a lower median purchase frequency (5.0) relative to retained customers (14.0).
3. **Elevated Product Return Proportions:** Churned customers demonstrate a higher median return rate (0.397, or roughly 39.7% of purchases) than retained customers (0.147, or 14.7%).
4. **Increased Customer Service Friction:** Churned customers record a higher median complaint count (3.0) than retained customers (1.0).
5. **Shorter Tenure with the Platform:** Churned customers have a shorter median membership duration (13.0 months) compared to retained customers (28.0 months).

---

## 2. Differences Between Retained and Churned Customers (EDA Evidence)

The exploratory data analysis provides clear numerical distinctions between the central tendencies of retained and churned cohorts:

* **Engagement Recency:** The median `Days_Since_Last_Purchase` for retained customers is 35.0 days, whereas churned customers display a median of 163.5 days. This indicates a profound lapse in transactional activity prior to churn.
* **Transaction Volume:** Retained customers engage more frequently, with a median `Purchase_Frequency` of 14.0, compared to a median of 5.0 for churned customers.
* **Post-Purchase Friction:** The median `Return_Rate` is 0.147 for retained customers and 0.397 for churned customers. Similarly, the median `Complaint_Count` is lower for retained customers (1.0) than for churned customers (3.0).
* **Relationship Length:** Retained customers maintain a longer median `Membership_Duration` of 28.0 months, while churned customers have a median duration of 13.0 months.
* **Demographic Age:** The statistical test for `Customer_Age` yields a p-value of 0.309, suggesting no statistically significant difference in age between the two groups.

---

## 3. Customer Segments Benefiting from Targeted Retention Interventions

Analysis of membership tiers and behavioural metrics highlights distinct groups that warrant focused interventions:

* **Bronze Tier Members:** The `Bronze_Churn_Rate` stands at 51.90%, indicating severe vulnerability within this entry-level segment.
* **Customers with Extended Recency Lapses:** Customers approaching or exceeding the median churn recency threshold (163.5 days) show a significant disengagement pattern.
* **High-Return Customers:** Customers exhibiting return proportions approaching the churned median (39.7%) represent a segment prone to product dissatisfaction or sizing/expectation mismatches.
* **High-Complaint Subgroups:** Customers accumulating multiple complaints (median of 3.0 among churned users) require service recovery paths.

---

## 4. Actionable Business Recommendations

*Note: Feature importance metrics (such as the 52.17% importance assigned to `Sentiment_Score` in the Decision Tree model) are presented for context. However, as ablation results demonstrate, removing sentiment features actually increases Recall from 0.7419 to 0.8710 and improves ROC-AUC from 0.7944 to 0.8468. Furthermore, synthetic customer feedback may contain target leakage. Therefore, interventions are not built solely on high-ranking feature importance.*

### Recommendation 1: Bronze Tier Re-Engagement Campaign
* **Supporting Analytical Evidence:** `Bronze_Churn_Rate` is 0.519; churned members have a median `Membership_Duration` of 13.0 months.
* **Target Customer Segment:** Bronze tier members within their first year of membership.
* **Recommended Business Action:** Implement an automated onboarding and value-reinforcement sequence focusing on early product education and milestone incentives.
* **Suggested KPI:** Bronze tier 90-day retention rate.

### Recommendation 2: Win-Back Sequence for Lapsed Customers
* **Supporting Analytical Evidence:** Churned customers show a median `Days_Since_Last_Purchase` of 163.5 days, compared to 35.0 days for retained customers.
* **Target Customer Segment:** Customers with no purchase activity between 90 and 150 days.
* **Recommended Business Action:** Deploy targeted win-back communications highlighting new catalog offerings or personalized incentives to stimulate re-engagement before complete churn occurs.
* **Suggested KPI:** Reactivation rate of lapsed accounts.

### Recommendation 3: Return Friction Reduction Protocol
* **Supporting Analytical Evidence:** Churned customers have a median `Return_Rate` of 0.397, compared to 0.147 for retained customers.
* **Target Customer Segment:** Customers with a return rate exceeding 0.30.
* **Recommended Business Action:** Audit product listing descriptions, size guides, and quality control metrics for high-return categories to address root causes of dissatisfaction.
* **Suggested KPI:** Category-specific return rate reduction.

### Recommendation 4: Proactive Customer Service Resolution
* **Supporting Analytical Evidence:** Churned customers record a median `Complaint_Count` of 3.0, versus 1.0 for retained customers.
* **Target Customer Segment:** Customers logging multiple support tickets within a 60-day window.
* **Recommended Business Action:** Route repeat-complaint customers to a specialized priority support queue with empowered resolution authority.
* **Suggested KPI:** First-contact resolution rate and post-ticket CSAT score.

### Recommendation 5: Early-Tenure Milestone Recognition
* **Supporting Analytical Evidence:** Median `Membership_Duration` is 28.0 months for retained users versus 13.0 months for churned users.
* **Target Customer Segment:** Customers approaching their 6-month and 12-month membership anniversaries.
* **Recommended Business Action:** Provide exclusive loyalty perks or tier-upgrade pathways prior to the typical 13-month churn window.
* **Suggested KPI:** 12-month membership renewal rate.

---

## 5. Prioritisation of Recommendations

Because this dataset is synthetic and the effectiveness of these interventions has not been proven in a live commercial setting, the following priority ranking is **provisional**. Final prioritisation remains subject to business implementation costs, operational feasibility, and empirical validation through controlled testing.

1. **Priority 1: Bronze Tier Re-Engagement Campaign** (Addresses the highest observed segment churn rate of 51.90%).
2. **Priority 2: Proactive Customer Service Resolution** (Mitigates operational friction associated with higher complaint counts).
3. **Priority 3: Return Friction Reduction Protocol** (Targets elevated return rates observed in churned cohorts).
4. **Priority 4: Early-Tenure Milestone Recognition** (Focuses on the critical tenure window around 13 months).
5. **Priority 5: Win-Back Sequence for Lapsed Customers** (Addresses advanced disengagement at 163.5 median days).

---

## 6. Evaluation via Controlled Experiments (A/B Testing)

To rigorously evaluate whether the proposed interventions positively impact customer retention, the company should deploy controlled A/B/n testing protocols:

* **Experiment Design:** Randomly assign eligible customers within a target segment (e.g., Bronze tier members) to either a **Treatment Group** (receiving the specific retention intervention) or a **Control Group** (receiving standard business-as-usual treatment).
* **Randomisation:** Ensure random assignment at the customer ID level to prevent selection bias and control for confounding variables such as baseline purchase frequency or membership duration.
* **Measurement Windows:** Track retention status and primary KPIs over predefined observation periods. *Note: Suggested experiment durations must be calibrated to the specific business cycle and sample size requirements, rather than assumed definitively.*
* **Statistical Evaluation:** Apply appropriate hypothesis testing (such as chi-square tests for conversion/retention proportions or t-tests for continuous metrics) to determine whether observed differences in retention rates between treatment and control groups are statistically significant ($p < 0.05$).

---

## Summary Recommendation Table

| Priority | Recommendation | Target Customer Segment | Supporting Analytical Evidence | Recommended Business Action | Suggested KPI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Bronze Tier Re-Engagement | Bronze tier members | `Bronze_Churn_Rate` = 0.519; Median tenure 13.0 months | Automated onboarding and milestone incentives | Bronze tier 90-day retention rate |
| **2** | Proactive Service Resolution | High-complaint users | Churned median `Complaint_Count` = 3.0 vs 1.0 retained | Priority support routing for repeat tickets | First-contact resolution rate |
| **3** | Return Friction Reduction | High-return customers | Churned median `Return_Rate` = 0.397 vs 0.147 retained | Audit product listings, sizing guides, and quality | Category return rate reduction |
| **4** | Early-Tenure Recognition | Mid-tenure members | Median `Membership_Duration`: 13.0 months (churned) vs 28.0 months (retained) | Offer loyalty perks prior to the 13-month window | 12-month renewal rate |
| **5** | Lapsed Customer Win-Back | Inactive customers | Median `Days_Since_Last_Purchase`: 163.5 days (churned) vs 35.0 days (retained) | Personalized incentives for accounts inactive 90–150 days | Account reactivation rate |