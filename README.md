# Course Completion Predictor

A Machine Learning classification project that predicts whether an online learner will complete a 12-week course using demographic information and early engagement data.

---

## Repository

**Repository name:** Course-Completion-Predictor

The entire project is organised in a single Google Colab notebook, with separate sections for Day 1 through Day 7.

---

## Project Objective

The goal of this project is to predict whether a learner will complete the course using information available at the end of week 3.

The target variable is `completed_course`:

- `0` = Did not complete
- `1` = Completed

The predictions can help mentors identify learners who may need additional support.

---

## Dataset Overview

The original training dataset contained:

- **2,484 rows × 19 columns**
- **83 exact duplicate rows**
- **9 rows with missing target values**

After cleaning, the final training dataset contained **2,392 rows × 16 columns**.

The cleaned target distribution was:

- **1,501 learners (62.75%)** — Did not complete
- **891 learners (37.25%)** — Completed

The majority-class baseline accuracy on the reserved test set was **62.84%**.

The separate holdout dataset contains 400 learners and 18 columns. Their completion outcomes are unknown.

---

## Machine Learning Workflow

The project followed these main steps:

1. Loaded and explored the training and holdout datasets.
2. Inspected data types, missing values and target distribution.
3. Identified duplicate records, inconsistent categories and invalid numerical values.
4. Cleaned both datasets using the same rules and saved the cleaned training dataset.
5. Removed features that could cause data leakage.
6. Created stratified development and test sets.
7. Established the majority-class baseline and trained Logistic Regression.
8. Evaluated the first model and investigated data leakage.
9. Compared Logistic Regression, Decision Tree and Random Forest using five-fold cross-validation.
10. Tested two engineered features and balanced class weights.
11. Selected the final model and decision threshold.
12. Evaluated the final model on the reserved test set and examined feature importance.
13. Generated and verified predictions for the 400 holdout learners.
14. Prepared a prioritised list of learners who could benefit from mentor outreach.

---

## Data Cleaning

### Duplicate Records

- Removed 83 exact duplicate rows.
- Investigated the remaining repeated learner ID and kept the record with a known outcome.
- Removed 9 rows with missing target values.

The resulting dataset contains 2,392 uniquely identified and labelled learners.

### Invalid Values and Missing Data

- Age values outside 1–100 were treated as missing.
- Weekly pledged hours above 168 were treated as missing.
- Video watch percentages above 100% were capped at 100%.
- Missing numerical values were handled using median imputation inside the training pipeline.
- Missing categorical values were labelled as unknown.
- Inconsistent city tier, education, mentor and device labels were standardised.
- Mixed signup date formats were converted into a consistent date format.

The cleaned CSV retains missing numerical inputs so that median imputation can be fitted using training data only. The original CSV files remain unchanged.

---

## Data Leakage Prevention

The following fields were excluded from the final model:

| Column | Reason |
| --- | --- |
| `final_score` | Calculated after the course ends |
| `certificate_issued` | Available after completion |
| `notes` | May contain information added after the prediction date |
| `days_since_last_login` | Many values exceed the stated three-week observation window |
| `learner_id` | Identifier rather than a meaningful predictor |
| `signup_date` | Calendar effects may vary across learner cohorts |

The target variable is also excluded from the model inputs.

A separate experiment was performed to understand the effect of future information on model evaluation.

| Validation Model | Accuracy | Completion F1 |
| --- | ---: | ---: |
| Valid Logistic Regression | 75.72% | 0.649 |
| Invalid model with future fields | 98.69% | 0.982 |

The higher score from the invalid model would not be achievable at the intended prediction time. This model was discarded and was not used to generate holdout predictions.

---

## Feature Encoding & Data Splitting

The model uses 12 original input features covering age, education, city tier, engagement, mentor status, device, referral source and payment plan.

Categorical features were converted into numerical representations using **One-Hot Encoding**. Numerical features were processed using median imputation and standardisation.

The preprocessing pipeline was fitted only on training rows to prevent evaluation data from influencing the model.

The cleaned dataset was split using `train_test_split()`:

- **Development set:** 1,913 rows (80%)
- **Reserved test set:** 479 rows (20%)

The development set was initially divided into 1,530 fitting rows and 383 validation rows. Five-fold stratified cross-validation was then used for model comparison. A random seed of 42 was used for reproducibility.

---

## Model Training & Comparison

Three classification algorithms were compared with the majority baseline. Ordinary and balanced Logistic Regression were also compared to understand the effect of class imbalance.

### Five-Fold Cross-Validation Results

All scores in this table are means across the same five development folds at cutoff 0.50. Precision, recall and F1 refer to course completion (class 1).

| Model | Accuracy | Precision | Recall | F1-Score |
| --- | ---: | ---: | ---: | ---: |
| Majority Baseline | 62.7% | 0.000 | 0.000 | 0.000 |
| Logistic Regression | 76.3% | 0.714 | 0.609 | 0.657 |
| Decision Tree | 72.7% | 0.662 | 0.561 | 0.604 |
| Random Forest | 74.9% | 0.697 | 0.575 | 0.630 |
| Balanced Logistic Regression | 73.8% | 0.625 | 0.747 | 0.680 |
| Logistic Regression + quiet | 76.3% | 0.714 | 0.609 | 0.657 |
| Logistic Regression + interaction | 76.4% | 0.713 | 0.614 | 0.660 |
| Logistic Regression + both features | 76.4% | 0.714 | 0.613 | 0.659 |

The Decision Tree was limited to a depth of 5 to control its complexity. The Random Forest used 150 trees.

### Feature Engineering

Two additional features were tested:

- `quiet` — Learners with no assignment submissions and no forum posts.
- `login_assignment` — Weekly logins multiplied by assignment submissions.

The interaction feature produced a small F1 improvement over ordinary Logistic Regression. The quiet feature did not improve F1. Neither was retained in the final model.

### Final Model Selection

Balanced Logistic Regression achieved the highest mean completion F1 of **0.680** at the default cutoff. It gives the minority class more influence during training.

The balanced model was selected before evaluating the reserved test set.

---

## Decision Threshold Selection

The default probability cutoff is 0.50. However, overlooking learners at risk of dropping out may be more costly than offering additional support to learners who would complete.

Using development predictions, the project tested cutoffs from 0.10 to 0.95. An illustrative cost of two units for a missed dropout and one unit for unnecessary outreach was used.

| Cutoff | Development Dropouts Missed | Illustrative Cost |
| --- | ---: | ---: |
| 0.50 | 321 | 822 |
| 0.70 | 115 | 565 |
| 0.80 | 57 | 557 |

The cutoff of **0.80** had the lowest tested illustrative cost and was selected to prioritise dropout identification. Real outreach costs and mentor capacity are not known.

---

## Final Model Evaluation

The final model was evaluated on the 479 reserved test samples.

| Model / Cutoff | Test Accuracy | Completion F1 | Dropout Recall |
| --- | ---: | ---: | ---: |
| Majority Baseline | 62.84% | 0.000 | 100.00% |
| Balanced Logistic Regression (0.50) | 77.87% | 0.728 | 76.74% |
| Balanced Logistic Regression (0.80) | 74.11% | 0.527 | 95.02% |

The chosen cutoff sacrifices some overall accuracy and completion F1 to identify more potential dropouts. The majority baseline catches every dropout by flagging every learner, but cannot distinguish individual risk.

### Final Metrics (Cutoff 0.80)

| Metric | Result |
| --- | ---: |
| Test Accuracy | 74.11% |
| Precision (Class 1) | 82.14% |
| Recall (Class 1) | 38.76% |
| F1-Score (Class 1) | 52.67% |
| Recall (Class 0) | 95.02% |

### Classification Report

Calculated from the final confusion matrix:

```text
              precision    recall  f1-score   support

           0       0.72      0.95      0.82       301
           1       0.82      0.39      0.53       178

    accuracy                           0.74       479
   macro avg       0.77      0.67      0.67       479
weighted avg       0.76      0.74      0.71       479
```

---

## Confusion Matrix

| | Predicted 0 | Predicted 1 |
| --- | ---: | ---: |
| **Actual 0** | 286 | 15 |
| **Actual 1** | 109 | 69 |

- **286 True Negatives:** Actual dropouts correctly identified.
- **15 False Positives:** Dropouts incorrectly predicted to complete.
- **109 False Negatives:** Completers incorrectly predicted to drop out.
- **69 True Positives:** Actual completers correctly identified.

The model made 355 correct predictions out of 479 test samples. The 15 missed dropouts represent learners who may not receive the support they need.

---

## Feature Importance

Permutation importance was used to identify the features the final model relied on.

| Feature | Mean F1 Decrease |
| --- | ---: |
| Assignments submitted | 0.170 |
| Video watch percentage | 0.056 |
| Average weekly logins | 0.045 |

Assignment submissions were the strongest indicator of course completion. Learners who completed the course submitted more assignments on average in the development data.

These findings show statistical associations, not proof that increasing an activity will cause a learner to complete.

---

## Holdout Predictions & Mentor Outreach

The selected model was retrained using all 2,392 labelled learners and used to generate predictions for the 400 holdout learners.

The results were saved in `predictions.csv`.

| Predicted outcome | Learners |
| --- | ---: |
| Did not complete (0) | 330 |
| Completed (1) | 70 |
| Total | 400 |

The prediction file contains the required three columns: `learner_id`, `predicted_completed` and `predicted_probability`. IDs are unique, classes are binary and probabilities have four decimal places.

Day 7 of the notebook also ranks learners by risk. If mentors have capacity for 100 calls, they can prioritise the first 100 learners on that list. On historical reserved test data, this ranking would have reached 96 eventual dropouts in the first 100 calls, compared with approximately 63 expected by random selection.

The complete notebook was rerun locally and regenerated identical cleaned data and predictions. The true holdout outcomes and the effectiveness of mentor outreach remain unknown.

---

## Model Limitations

1. The model is based only on the supplied dataset and may not generalise to future learner populations.
2. The final cutoff identifies most dropouts but has lower recall for completers (38.76%).
3. Class-weighted probabilities may need calibration before operational use.
4. The timing of the assignment-submission feature should be verified with the data provider.
5. Model associations should not be interpreted as proof of causation.
6. The model is an outreach support tool, not an automated decision-maker.

---

## Repository Structure

```text
Course-Completion-Predictor/
│
├── data/
│   ├── DATA_DICTIONARY.md
│   ├── cohort_train.csv
│   ├── cohort_holdout.csv
│   └── cleaned_train.csv
│
├── notebooks/
│   └── Course_Completion_Predictor.ipynb
│
├── .gitignore
├── README.md
├── REPORT.md
├── LOG.md
├── AI_USAGE.md
├── predictions.csv
└── requirements.txt
```

### File Description

- **cohort_train.csv** — Original labelled training dataset.
- **cohort_holdout.csv** — Original unlabelled dataset for final predictions.
- **cleaned_train.csv** — Cleaned labelled training dataset.
- **DATA_DICTIONARY.md** — Description and timing of dataset variables.
- **Course_Completion_Predictor.ipynb** — Single notebook containing all seven days, analysis, graphs and outputs.
- **REPORT.md** — Detailed project report and limitations.
- **LOG.md** — Day-wise technical project summary.
- **AI_USAGE.md** — Disclosure of AI assistance.
- **predictions.csv** — Verified holdout predictions.
- **requirements.txt** — Pinned Python analysis dependencies.

---

## How to Run

### Google Colab

1. Extract the project ZIP and upload the entire `Course-Completion-Predictor` folder to Google Drive under My Drive.
2. Open `notebooks/Course_Completion_Predictor.ipynb` in Google Colab.
3. Connect the runtime and run the first cell. Allow access to Google Drive when prompted.
4. If you renamed the project folder, update its name in the first cell.
5. Select **Runtime → Run all** to execute the cells sequentially.

The notebook regenerates the cleaned training CSV and holdout predictions without modifying the supplied original datasets.

### Local Python Environment

Install the dependencies using Python 3.12:

```bash
pip install -r requirements.txt
pip install notebook
```

From the project directory, launch Jupyter:

```bash
jupyter notebook
```

Open `notebooks/Course_Completion_Predictor.ipynb` and run the cells from top to bottom.

The supplied outputs were verified locally using the pinned analysis dependencies. Colab and Jupyter environment versions may differ, so review regenerated results when running in a different environment.

---

## Conclusion

This project developed a Machine Learning classification pipeline for early course completion prediction. It covers data exploration, cleaning, feature encoding, leakage prevention, model comparison, cross-validation, feature engineering, class imbalance, threshold selection and evaluation.

Balanced Logistic Regression was selected using development cross-validation. At the chosen cutoff of 0.80, it achieved 74.11% accuracy and identified 95.02% of eventual dropouts on the reserved test set.

The project also produced predictions for all 400 holdout learners and a practical ranking for mentor outreach. The findings provide a starting point for identifying learners who may need support, subject to further testing and validation.
