# Daily Work Log

&#x20;Summary of the daily progress:

## Day 1 - Setup and Initial Exploration

### Tasks Completed

- Loaded `cohort_train.csv` and `cohort_holdout.csv` using Pandas.
- Checked dataset dimensions using `shape` and inspected rows and data types using `head()` and `info()`.
- Reviewed the data dictionary and calculated the distribution of `completed_course`.

### Key Findings

- Training dataset: **2,484 rows × 19 columns**.
- Holdout dataset: **400 rows × 18 columns**, without the target column.
- Among labelled training rows, 1,561 (63.07%) did not complete and 914 (36.93%) completed.
- Nine rows had a missing target value.

### Challenges

Understanding the difference between features and the target, and why the holdout does not contain the answer.

### What I Learned

Concept covered: how to load CSV files and interpret a dataset's structure and class distribution.

### Next Steps

Investigate missing values, duplicate records and unusual feature values.

---

## Day 2 - Data Exploration

### Tasks Completed

- Calculated missing-value counts, checked duplicate IDs and inspected value counts for every column.
- Used `describe()` and histograms to review numerical features.
- Plotted the target distribution and missing values, and compared completion rates across categories.

### Key Findings

- **83 exact duplicate rows** and **84 excess learner ID occurrences**.
- Missing numeric inputs and missing target labels.
- Inconsistent labels in `city_tier`, `education`, `has_mentor` and `device`.
- **30** ages outside 1–100, **9** pledged hours above 168 and **38** video percentages above 100%.
- **768** non-ISO signup dates and **987** login gaps beyond 21 days.
- `final_score`, `certificate_issued` and unrestricted notes could introduce data leakage.

### Challenges

The earlier missing-value graph raised `NameError: name 'missing_table' is not defined`. Running the preceding cells in order resolved it.

### What I Learned

Concept covered: data quality issues must be examined before model training, and notebook variables depend on execution order.

### Next Steps

Clean the dataset while preserving the original files.

---

## Day 3 - Data Cleaning

### Tasks Completed

- Removed exact duplicate rows, inspected the remaining duplicate ID and dropped records without a known outcome.
- Standardised category labels and date formats.
- Replaced invalid age and pledged hours with missing values, capped video coverage at 100% and labelled missing categories as unknown.
- Saved `cleaned_train.csv` without altering either original CSV.

### Final Data Quality Check

| Check                                     |                  Result |
| ----------------------------------------- | ----------------------: |
| Final dataset shape                       | 2,392 rows × 16 columns |
| Duplicate learner IDs                     |                       0 |
| Missing target values                     |                       0 |
| Invalid non-missing ages or pledged hours |                       0 |
| Video percentages above 100%              |                       0 |

- The cleaned dataset contains 1,501 dropouts and 891 completers.
- Numeric blanks are retained for median imputation inside each training fold: age 178, pledged hours 114, weekly logins 89 and video coverage 143.

### Challenges

During the AI-assisted build, a category replacement incorrectly merged city tier labels. The cleaning expression was corrected, and an assertion verified that only tiers 1, 2, 3 and unknown remained.

### What I Learned

Concept covered: cleaning a dataset without fitting preprocessing on unseen evaluation rows.

### Next Steps

Split the cleaned records and establish a majority-class baseline.

---

## Day 4 - Baseline and First Model

### Tasks Completed

- Excluded identifiers, unreliable login gaps and information unavailable at prediction time.
- Created stratified development and test sets with `train_test_split()`.
- Used median imputation, standardisation and one-hot encoding in a preprocessing pipeline.
- Trained the majority-class baseline and Logistic Regression.

### Key Findings & Performance Metrics

- Development set: 1,913 learners; reserved test set: 479 learners.
- First model: 1,530 fitting rows and 383 validation rows.
- **Validation baseline accuracy:** 62.66%.
- **Logistic Regression validation accuracy:** 75.72%.

### Challenges

Keeping evaluation data separate from training data and fitting preprocessing only on the training portion.

### What I Learned

Concept covered: the majority-class baseline provides a benchmark, and stratification helps maintain class proportions.

### Next Steps

Evaluate the first model with precision, recall, F1 and a confusion matrix, then investigate leakage.

---

## Day 5 - Model Evaluation

### Tasks Completed

- Evaluated Logistic Regression using accuracy, precision, recall, F1 and a confusion matrix.
- Tested a separate, deliberately invalid model using post-course information to demonstrate data leakage.
- Kept the leakage experiment out of final model selection and predictions.

### Evaluation Metrics

| Metric    | Valid Logistic Regression | Invalid future-field model |
| --------- | ------------------------: | -------------------------: |
| Accuracy  |                    75.72% |                     98.69% |
| Precision |                    70.49% |                     98.59% |
| Recall    |                    60.14% |                     97.90% |
| F1        |                     0.649 |                      0.982 |

### Observations

- The high score from future information is not valid for predicting outcomes at week 3.
- A dropout predicted to complete may miss support, while a completer predicted to drop out may receive unnecessary outreach.

### What I Learned

Concept covered: high accuracy can be misleading when an input contains information unavailable at prediction time.

### Next Steps

Compare additional models and use cross-validation to select a model without tuning on the reserved test set.

---

## Day 6 - Model Comparison and Improvement

### Tasks Completed

- Compared Logistic Regression, Decision Tree and Random Forest with the baseline using the same five stratified folds.
- Tested balanced class weights and two additional engagement features.
- Analysed decision thresholds and feature importance.
- Selected the final model, evaluated it on the reserved test set and generated `predictions.csv`.

### Model Comparison

| Model                        | Mean CV Accuracy | Mean Completion F1 |
| ---------------------------- | ---------------: | -----------------: |
| Majority baseline            |            62.7% |              0.000 |
| Logistic Regression          |            76.3% |              0.657 |
| Decision Tree                |            72.7% |              0.604 |
| Random Forest                |            74.9% |              0.630 |
| Balanced Logistic Regression |            73.8% |              0.680 |
| Logistic + quiet             |            76.3% |              0.657 |
| Logistic + interaction       |            76.4% |              0.660 |
| Logistic + both              |            76.4% |              0.659 |

### Final Model Selection

- Balanced Logistic Regression was selected for its highest mean completion F1 at the default cutoff.
- The two added features provided little improvement and were not retained.
- A cutoff of **0.80** was selected using development predictions and an illustrative outreach cost. It improves dropout detection at the cost of lower completion F1.
- The strongest predictive features were assignments submitted, video coverage and weekly logins.

### Challenges

Balancing model accuracy, completion F1 and identifying learners at risk of dropping out. Class-weighted probabilities also need calibration checks before operational use.

### What I Learned

Concept covered: the best model and threshold depend on the intended use, not just the highest accuracy.

### Next Steps

Verify all holdout predictions and review practical recommendations for the program team.

---

## Day 7 - Final Course Completion Review

### Objective

Verify the final model results, submission files and usefulness of the predictions.

### Work Completed

- Reviewed the comparison between the majority baseline and final model.
- Confirmed the prediction file contains all 400 holdout IDs with no duplicates or missing values.
- Verified the required column names, integer classes and probabilities rounded to four decimal places.
- Created a risk-ranked mentor outreach list in the notebook.
- Checked that a separate local rerun regenerated identical cleaned data and predictions.

### Confirmed Final Metrics

| Metric                     | Reserved Test Result |
| -------------------------- | -------------------: |
| Majority baseline accuracy |               62.84% |
| Final test accuracy        |               74.11% |
| Completion precision       |               82.14% |
| Completion recall          |               38.76% |
| Completion F1              |                0.527 |
| Dropout recall             |               95.02% |
| Decision threshold         |                 0.80 |

### Confusion Matrix

| Actual outcome | Predicted dropout | Predicted completion |
| -------------- | ----------------: | -------------------: |
| Dropout        |               286 |                   15 |
| Completion     |               109 |                   69 |

### Conclusion

The final model flagged 330 of the 400 holdout learners for possible support. In the reserved test data, ranking the first 100 learners by risk would have identified 96 eventual dropouts. Actual holdout outcomes are unknown, and the retrospective result does not prove that mentor outreach prevents dropout.
