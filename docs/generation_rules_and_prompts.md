# Generation Rules and GenAI Prompts

**Course:** WIE3007 Data Mining  
**Project:** E-Commerce Customer Churn Prediction  
**Task:** Dataset Simulation   
**GenAI tool used:** Google Gemini

---

## 1. Generation Method

The dataset was created using a hybrid approach:

1. **Numerical and categorical features** were generated in Google Colab using Python (`numpy` / `pandas`) with rule-based patterns linked to churn.
2. **Target variable (`Churn`)** was assigned with an approximate 75% retained / 25% churned split.
3. **Customer feedback text** was generated using **Google Gemini** and saved in `data/feedback_comments.csv`.
4. Feedback was merged into the main dataset (`data/ecommerce_churn.csv`) by churn label.

### Final dataset
- File: `data/ecommerce_churn.csv`
- Size: 1200 records
- Target: `Churn` (0 = Retained, 1 = Churned)

---

## 2. Generation Rules (Realistic Patterns)

### If Churn = 1 (churned)
- Higher `Days_Since_Last_Purchase`
- Higher `Return_Rate`
- Higher `Complaint_Count`
- Lower `Purchase_Frequency`
- More likely lower membership tiers (Bronze/Silver)
- Negative / dissatisfied `Customer_Feedback`

### If Churn = 0 (retained)
- Lower `Days_Since_Last_Purchase`
- Lower `Return_Rate`
- Lower `Complaint_Count`
- Higher `Purchase_Frequency`
- More likely higher membership tiers (Gold/Platinum)
- Positive / neutral `Customer_Feedback`

---

## 3. GenAI Prompts Used (Google Gemini)

### Prompt A — Churned customers (Churn = 1)

```text
You are helping create a synthetic e-commerce customer churn dataset for a university data mining assignment (WIE3007).

Generate 350 UNIQUE short customer feedback comments for customers who CHURNED (Churn = 1).

Requirements:
1. Each comment must be 1–3 sentences only.
2. Tone must be negative or strongly dissatisfied.
3. Every comment must be unique. Do not repeat the same sentence structure or wording.
4. Make the comments sound like real online shoppers.
5. Cover a mix of these complaint themes:
   - late, missing, or slow delivery
   - poor product quality or damaged items
   - high prices or hidden fees
   - bad customer service
   - difficult returns or refunds
   - website/app problems
   - wrong item received
6. Do not include customer IDs, labels, hashtags, or explanations.
7. Do not say “as an AI”.
8. Return ONLY a numbered list from 1 to 350.

Output format example:
1. ...
2. ...
3. ...
```

### Prompt B — Retained customers (Churn = 0)
```text
You are helping create a synthetic e-commerce customer churn dataset for a university data mining assignment (WIE3007).

Generate 900 UNIQUE short customer feedback comments for customers who are RETAINED (Churn = 0).

Requirements:
1. Each comment must be 1–3 sentences only.
2. Tone must be positive or neutral.
3. Every comment must be unique. Do not repeat the same sentence structure or wording.
4. Make the comments sound like real online shoppers.
5. Include mostly satisfied comments, plus some neutral comments (not all overly enthusiastic).
6. Cover a mix of these themes:
   - on-time delivery
   - good product quality
   - fair pricing / value for money
   - helpful customer service
   - easy returns
   - smooth website/app experience
   - would buy again or recommend
7. Do not include customer IDs, labels, hashtags, or explanations.
8. Do not say “as an AI”.
9. Return ONLY a numbered list from 1 to 900.

Output format example:
1. ...
2. ...
3. ...
```

### Prompt C — Convert comments into CSV
After generating the comments, Gemini was asked to create:

``feedback_comments.csv``

with columns:
- ``Churn``
- ``Customer_Feedback``
Where:
- ``Churn = 1`` for the 350 churned comments
- ``Churn = 0`` for the 900 retained comments

## 4. Limitations of the Generated Dataset
1. Synthetic data: records are simulated, not collected from a real e-commerce platform.
2. Rule-based churn labels: Churn was assigned using designed patterns, so relationships may be cleaner than in real life.
3. Gemini text limitations: feedback may contain similar phrasing or slightly unnatural wording.
4. No full customer journey: the dataset has no complete clickstream or multi-event timeline.
5. Limited external validity: models trained on this data may not generalise to real business environments.
6. Controlled class balance: the ~75/25 split was intentionally designed and may not match real churn rates.

## 5. Files Produced
| File | Purpose |
|---|---|
| `data/ecommerce_churn.csv` | Final dataset for modelling / feature extraction |
| `data/feedback_comments.csv` | Gemini-generated feedback source |
| `notebooks/dataset_simulation.ipynb` | Generation + merge workflow |
| `docs/dataset_schema.md` | Schema documentation |
| `docs/generation_rules_and_prompts.md` | Method, prompts, and limitations |
