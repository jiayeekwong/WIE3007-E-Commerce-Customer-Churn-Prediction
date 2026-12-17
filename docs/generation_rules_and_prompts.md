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

### Files used now
- Feature engineering reads `data/ecommerce_churn_v3.csv`.
- Modelling uses `data/ecommerce_churn_engineered.csv`.
- `data/ecommerce_churn.csv` is v2. It is kept so the feedback swap can be reproduced.
- Size: 1200 records
- Target: `Churn` (0 = Retained, 1 = Churned)

---

## 2. Generation Rules (Realistic Patterns)

Churn labels were guided by behavioural **tendencies**, not hard non-overlapping cutoffs.
In the final (v2) dataset, retained and churned customers **share overlapping feature ranges**,
so no single rule cleanly separates the classes.

### If Churn = 1 (churned) — typically
- Higher `Days_Since_Last_Purchase` (but some churners may still have recent purchases)
- Higher `Return_Rate`
- Higher `Complaint_Count`
- Lower `Purchase_Frequency` (with occasional higher-frequency exceptions)
- More likely lower membership tiers (Bronze/Silver)
- More often negative / dissatisfied `Customer_Feedback`

### If Churn = 0 (retained) — typically
- Lower `Days_Since_Last_Purchase` (with some inactive but still retained customers)
- Lower `Return_Rate`
- Lower `Complaint_Count`
- Higher `Purchase_Frequency`
- More likely higher membership tiers (Gold/Platinum)
- More often positive / neutral `Customer_Feedback`

### Why overlap matters
v1 used nearly non-overlapping ranges (too easy for a Decision Tree).  
v2 keeps the same directional patterns but adds realistic overlap, edge-case noise, and missing values so models can be compared fairly.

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
7. 7. v1 was overly separable by design; v2 was revised so later models can be compared meaningfully.
8. Missing values and label noise are intentionally injected, not from a real CRM system.

## 5. Files Produced
| File | Purpose |
|---|---|
| `data/ecommerce_churn_v3.csv` | Input for feature engineering |
| `data/ecommerce_churn_engineered.csv` | Dataset used for modelling |
| `data/ecommerce_churn.csv` | v2 dataset, kept so the feedback swap can be reproduced |
| `data/feedback_comments.csv` | Gemini-generated feedback source |
| `notebooks/dataset_simulation.ipynb` | Generation + merge workflow |
| `docs/dataset_schema.md` | Schema documentation |
| `docs/generation_rules_and_prompts.md` | Method, prompts, and limitations |

## 6. Dataset Versions

| Version | File | Why |
|---|---|---|
| v1 (too clean) | `data/ecommerce_churn_v1_clean.csv` | Strong class separation; models could score near-perfect with trivial splits |
| v2 | `data/ecommerce_churn.csv` | Pre-swap file. Overlapping distributions, noise, and missing values. Comments still match the churn label |
| v3 | `data/ecommerce_churn_v3.csv` | Version read by feature engineering. v2 plus a feedback swap, so comments no longer reveal the label |

## 7. Prompt D — Realistic variance revision

```text
the data created is too clean and consistent, since I want to train on different model on this assignment, I need variant to help me made the project and the result conclusion can you help me?
```

## 8. Changes introduced in v2
- Overlapping feature ranges between Churn 0 and 1 (no trivial single-threshold split)
- Edge-case / label noise (~7%): e.g. satisfied customers who still churn
- Missing values: Average_Order_Value (~24), Return_Rate (~18)
- Preserved: Customer_ID, Membership_Tier, Customer_Feedback, class balance (892 / 308)

## 9. Changes introduced in v3

### Problem in v2
- **Feedback text:** Still assigned strictly by churn label (all 308 churners negative, all 892 retained customers positive).
- **Effect:** `Sentiment_Score` predicted churn perfectly (AUC = 1.00), so models could not be compared meaningfully.

### Fix
Feedback was swapped between 77 churners (25%) and 77 retained customers.

- **Silent churners:** Churners who leave without complaining. Fewer complaints on record makes selection more likely.
- **Vocal loyal customers:** Retained customers who still complain. More complaints on record makes selection more likely.

### Result

| Check | v2 | v3 |
|---|---|---|
| Feedback tone alone predicts churn (AUC) | 1.000 | 0.832 |
| Negative comments from retained customers | 0 | 77 |
| Positive/neutral comments from churners | 0 | 77 |

### Notes
- **Unchanged from v2:** Numeric features, missing values, membership tiers and churn labels.
- **Unique text:** All 1,200 Gemini comments are each used once; no new text was generated.
- **Code:** Section "v3" at the end of `notebooks/dataset_simulation.ipynb` (seed 42, `SWAP_SHARE = 0.25`).
- **Output:** `data/ecommerce_churn_v3.csv`, used as the input for feature engineering.
- **`feedback_comments.csv`:** The `Churn` column now means the tone Gemini was asked to write, not the label of the customer who receives the comment.

| Version | File | Why |
|---|---|---|
| v3 | `data/ecommerce_churn_v3.csv` | v2 + feedback that no longer reveals the label |

## 10. Prompt E — v3 leakage fix (Claude Code)

- **AI tool used:** Claude Code (Claude Opus 5.5), run inside VS Code on the project repository.
- **Context:** After training XGBoost on the engineered dataset, every metric was ~1.00.

| Prompt | Outcome |
|---|---|
| "The recall accuracy is 1.00? is it possible?" | Found `Sentiment_Score` alone predicted churn perfectly (AUC = 1.00), i.e. target leakage |
| "Do you involve the feedback dataset while training?" | Explained that the feedback enters the model through `Sentiment_Score` |
| "What is the way we need to improve my model?" / "start with fixing the data" | Found feature engineering read the v1 file and v2 feedback still matched the label; implemented the feedback swap in section 9 after testing `SWAP_SHARE` from 0.15 to 0.30 |
| "update the feature engineering notebook" | Switched input to v3, added recency cleaning and train-only median imputation, moved the split before feature creation |

- **Human decisions:** The team member reviewed the diagnosis, approved fixing the data, and is responsible for checking the results before merging into `main`.
