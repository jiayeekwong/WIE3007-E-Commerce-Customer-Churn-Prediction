### 1. Performance Comparison (With vs. Without Sentiment)

Comparing the performance metrics across the two experiments reveals a mixed impact when introducing the *Sentiment_Score* feature. 

* **Accuracy:** Improved from $0.8500$ to $0.8792$, a net increase of $0.0292$.
* **Precision:** Increased substantially from $0.6585$ to $0.7797$, a difference of $0.1212$.
* **Recall:** Decreased from $0.8710$ to $0.7419$, reflecting a drop of $0.1291$.
* **F1-Score:** Saw a marginal improvement, rising from $0.7500$ to $0.7603$ (a $0.0103$ increase) on the test split, and from $0.8093$ to $0.8145$ under cross-validation.
* **ROC-AUC:** Declined from $0.8468$ to $0.7944$, a reduction of $0.0524$.

While overall accuracy and precision improved, recall and ROC-AUC deteriorated with the inclusion of sentiment.

---

### 2. Explanation of Metric Changes

The individual metric shifts highlight a distinct trade-off in model behavior:

* **Accuracy:** The modest rise in accuracy indicates that the model correctly classified a slightly higher total number of instances overall when incorporating sentiment.
* **Precision:** The substantial $0.1212$ increase shows that the model became much better at avoiding false positives. When the model with sentiment predicted a customer would churn, it was correct more often.
* **Recall:** The significant $0.1291$ drop means the model with sentiment missed a larger proportion of actual churners (increased false negatives) compared to the baseline model.
* **F1-Score:** Because precision increased while recall dropped by a similar magnitude, the harmonic mean (F1-score) remained relatively stable, showing only a minor gain of $0.0103$ on the test set.
* **ROC-AUC:** The drop in ROC-AUC from $0.8468$ to $0.7944$ demonstrates that the model's overall ranking ability across all possible classification thresholds actually worsened when using the sentiment feature.

---

### 3. Feature Importance vs. Overall Model Performance

The Decision Tree feature importance table indicates that *Sentiment_Score* dominates the model, accounting for $52.17\%$ of the total importance, with the next highest feature (*Estimated_Purchase_Value*) at only $15.08\%$. However, high feature importance does not automatically guarantee superior overall model performance. 

Feature importance metrics in decision trees measure how frequently and effectively a feature is used to split the data to reduce impurity. They do not measure generalization capability, calibration, or whether the feature introduces overfitting or bias. Consequently, a feature can heavily govern a single tree's splitting logic while simultaneously degrading ranking metrics like ROC-AUC or reducing recall.

---

### 4. Potential Risk of Target Leakage

Because the dataset contains synthetic customer feedback, there is a potential risk of target leakage. Target leakage occurs when information from the target variable (churn status) inadvertently contaminates the feature space during data generation or feature extraction. If the synthetic feedback generation process embedded explicit indicators of whether a customer ultimately churned within the text itself, the RoBERTa-derived *Sentiment_Score* would act as a proxy for the target label rather than a genuine behavioral precursor. However, target leakage has not been confirmed within this project context; it remains a structural risk inherent to synthetic text generation pipelines.

---

### 5. Confounding Effects of Independent Hyperparameter Tuning

It is important to acknowledge that both models were independently tuned. Therefore, not every performance difference can be attributed solely to the addition of sentiment. The optimization process yielded different hyperparameters for each configuration:

* **With Sentiment:** Max depth of $5$, min samples leaf of $1$, and *None* for class weight.
* **Without Sentiment:** Max depth of $3$, min samples leaf of $2$, and a *balanced* class weight.

These structural differences—particularly the use of class balancing in the baseline model—directly influence metrics like recall and precision. The baseline model's higher recall ($0.8710$) and better ROC-AUC ($0.8468$) may be partially driven by these alternative hyperparameters rather than the absence of sentiment alone.

---

### 6. Recommendations for Feature Retention

Based on the verified findings, *Sentiment_Score* should **not** be unconditionally retained. 

**Conditions for retention:**
* Sentiment should be kept only if the business application prioritizes precision over recall (i.e., minimizing false alarms when targeting retention incentives at customers predicted to churn).
* Retention is viable only after auditing the synthetic feedback generation pipeline to rule out target leakage.
* Sentiment should be re-evaluated using models where hyperparameters are controlled or held constant to isolate its true predictive utility.

---

### 7. Proposed Future Work

To rigorously validate the usefulness of the sentiment feature, the following experiments are proposed as future work:

1. **Controlled Hyperparameter Experiments:** Train both models (with and without sentiment) using identical hyperparameters to isolate the exact marginal impact of the feature.
2. **Model Generalization Tests:** Evaluate whether the dominance of *Sentiment_Score* persists across other classification algorithms (e.g., Logistic Regression, Random Forests, Gradient Boosting), acknowledging that Decision Tree findings do not automatically apply to all model types.
3. **Data Leakage Audits:** Inspect the text generation rules or perform permutation importance and residual diagnostics to ensure the synthetic feedback does not contain direct markers of the churn label.
4. **Causal Analysis:** Conduct feature ablation studies and out-of-time validations to verify whether sentiment acts as a true behavioral predictor rather than a retrospective artifact, noting that feature importance must not be interpreted as causal evidence.