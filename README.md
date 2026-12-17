# WIE3007 E-Commerce Customer Churn Prediction

Group project for WIE3007 Data Mining.

## Topic
Customer churn prediction for e-commerce / online retail.

## Target
- `Churn`: 0 = Retained, 1 = Churned

## Feature Engineering

### Techniques Implemented

- **Data Cleaning:** Capped inconsistent recency values at the customer's membership length.
- **Missing Value Imputation:** Applied median imputation using training data only.
- **AI-Enhanced Feature Extraction:** Used the pretrained CardiffNLP RoBERTa SLM to extract customer feedback sentiment.
- **Feature Creation:** Created new behavioural features based on customer purchasing patterns, complaints and returns.
- **Feature Encoding:** Applied ordinal encoding to membership tiers.
- **Feature Scaling:** Applied StandardScaler using training data only.
- **Feature Selection:** Conducted correlation analysis and mutual information analysis to assess feature redundancy and relevance.
- **Dataset Splitting:** Applied a stratified 80:20 train-test split with `random_state=42`.

### Original Features

| Feature | Description |
|---|---|
| `Customer_Age` | Age of the customer |
| `Membership_Duration` | Duration of customer membership |
| `Purchase_Frequency` | Customer purchasing frequency |
| `Average_Order_Value` | Average value per order |
| `Days_Since_Last_Purchase` | Number of days since the last purchase |
| `Return_Rate` | Proportion of purchases returned |
| `Complaint_Count` | Number of customer complaints |

### Encoded Feature

| Feature | Encoding |
|---|---|
| `Membership_Tier_Encoded` | Bronze = 0, Silver = 1, Gold = 2, Platinum = 3 |

### SLM-Generated Feature

| Feature | Description |
|---|---|
| `Sentiment_Score` | Positive sentiment probability − Negative sentiment probability, ranging from -1 (negative) to +1 (positive) |

### Newly Engineered Features

| Feature | Formula | Purpose |
|---|---|---|
| `Estimated_Purchase_Value` | Purchase Frequency × Average Order Value | Estimate customer purchasing value |
| `Complaint_Rate` | Complaint Count / max(Purchase Frequency, 1) | Measure complaints relative to purchasing activity |
| `Estimated_Return_Count` | Purchase Frequency × Return Rate | Estimate the number of returned purchases |

### Final Dataset Summary

| Category | Count |
|---|---:|
| Original predictive features | 7 |
| Encoded features | 1 |
| SLM-generated features | 1 |
| Newly engineered features | 3 |
| Total predictive features | 12 |
| Customer identifier | 1 |
| Target variable | 1 |
| Total columns | 14 |
| Total records | 1,200 |

## Datasets for Model Training

| File | Description |
|---|---|
| `ecommerce_churn_v3.csv` | Final simulated dataset used for feature engineering |
| `ecommerce_churn_v1_clean.csv` | Original dataset version kept for reference |
| `ecommerce_churn_engineered.csv` | Final engineered dataset to be used for model training |
| `train_test_split.csv` | Predefined training and testing assignments |
| `feature_engineering.ipynb` | Complete feature engineering implementation |

### Training and Testing Configuration

- Training set: 960 records (80%)
- Testing set: 240 records (20%)
- Random state: 42
- Stratification: `Churn`

### Important Notes for Model Training

- Use `ecommerce_churn_engineered.csv` for all predictive models.
- Follow `train_test_split.csv` to ensure consistent model comparison.
- Exclude `Customer_ID` from predictive features.
- The exported dataset is unscaled. Apply scaling where required, particularly for KNN and Logistic Regression.
- Fit scalers using training data only.
- No additional sentiment extraction or membership tier encoding is required.
- Consider potential target leakage from simulated customer feedback when evaluating `Sentiment_Score`.
- Sentiment leakage was reduced in v3. Refer to `docs/generation_rules_and_prompts.md` for details.
- Missing values have already been imputed. No further imputation is required.
