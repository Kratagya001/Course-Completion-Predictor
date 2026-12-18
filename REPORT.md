# Course Completion Predictor — Machine Learning Project Report

**Name:** Kratagya Sharma\
**Project Duration:** Seven-day assignment (actual working dates and hours not confirmed)\
**Final Selected Model:** Balanced Logistic Regression\
**Decision Threshold:** 0.80\
**Final Test Accuracy:** 74.11%\
**Dropout Recall:** 95.02%

---

## 1. Executive Summary

This project uses machine learning to predict whether an online learner will complete a 12-week course using information available at the end of week 3. Logistic Regression, Decision Tree and Random Forest were compared against a majority-class baseline using stratified cross-validation. Balanced Logistic Regression was selected and achieved **74.11% test accuracy**, approximately **11.27 percentage points above the majority baseline of 62.84%**. The selected threshold identified 286 of 301 eventual dropouts in the reserved test set, and assignment submissions were the strongest predictor. The results can help mentors prioritize support, although they do not establish that outreach prevents dropout.

---

## 2. Dataset Profile & Problem Overview

The objective is to predict course completion early enough for mentors to offer learners additional support.

### Dataset Summary

- **Initial training dataset:** 2,484 rows × 19 columns.
- **Holdout dataset:** 400 rows × 18 columns.
- **Exact duplicate rows removed:** 83.
- **Rows with missing target values removed:** 9.
- **Final cleaned training dataset:** 2,392 rows × 16 columns.
- **Model inputs:** 12 original features before one-hot encoding.

### Target Variable

The target variable is `completed_course`:

| Class | Meaning          | Labelled raw records | Cleaned records |
| ----- | ---------------- | -------------------: | --------------: |
| 0     | Did not complete |       1,561 (63.07%) |  1,501 (62.75%) |
| 1     | Completed        |         914 (36.93%) |    891 (37.25%) |

The raw percentages exclude the nine missing targets but may count duplicate records. The cleaned distribution refers to unique labelled learners.

The majority-class baseline is **62.84% on the reserved test set**. This baseline predicts dropout for every learner, so it cannot distinguish individual risk.

---

## 3. Data Cleaning & Leakage Prevention

The dataset contained duplicate records, missing values, inconsistent text labels and invalid numerical values. Data cleaning was performed before model training, while fitted preprocessing was kept inside the training pipeline.

### Data problems I found and what I did about them

The counts below refer to the original training file. Some rows contain more than one problem.

| No. | Data quality problem               | Count                                                                | Action taken and reason                                                              |
| --- | ---------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| 1   | Exact duplicate rows               | 83                                                                   | Removed copies to avoid counting learners twice.                                     |
| 2   | Repeated learner IDs               | 84 excess occurrences                                                | Investigated the remaining repeated ID and retained the known outcome.               |
| 3   | Missing target values              | 9                                                                    | Removed rows without a known completion outcome.                                     |
| 4   | Missing numerical values           | Age: 152; pledged hours: 108; weekly logins: 96; video: 147          | Used median imputation inside training folds to avoid leakage.                       |
| 5   | Missing categorical values         | City tier: 53; education: 90; mentor: 64                             | Used an unknown category rather than assuming a value.                               |
| 6   | Invalid age                        | 30                                                                   | Replaced ages outside 1–100 with missing values.                                     |
| 7   | Invalid weekly pledged hours       | 9                                                                    | Replaced values above 168 hours with missing values.                                 |
| 8   | Video watch percentages above 100% | 38                                                                   | Capped at 100% to represent content coverage.                                        |
| 9   | Inconsistent categorical labels    | City tier: 12; education: 21; mentor: 10; device: 13 distinct labels | Standardised alternative spellings and labels.                                       |
| 10  | Inconsistent signup date formats   | 768 non-ISO dates                                                    | Converted dates to ISO format, assuming day-first for non-ISO dates.                 |
| 11  | Login gaps above 21 days           | 987                                                                  | Excluded from model inputs because these exceed the stated observation period.       |
| 12  | Missing final score and notes      | Final score: 1,322; notes: 1,244                                     | Excluded these fields because they are unavailable or unreliable at prediction time. |

### Cleaning Results

After removing duplicates and missing outcomes, the dataset contained 2,392 unique labelled learners. Numerical blanks were intentionally retained in the cleaned CSV for training-only imputation. Date and category mappings are reasonable assumptions; ambiguous dates and category definitions should be confirmed before operational use.

### Columns I excluded from the model, and why

| Column                  | Reason for exclusion                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| `final_score`           | Calculated after week 12.                                                                |
| `certificate_issued`    | Available after the course ends.                                                         |
| `notes`                 | May contain information entered after prediction time.                                   |
| `days_since_last_login` | Many values exceed the three-week observation window.                                    |
| `learner_id`            | Identifier rather than a meaningful learner feature.                                     |
| `signup_date`           | Calendar effects may be cohort-specific; reserved for possible later time-based testing. |
| `completed_course`      | Target variable, not an input.                                                           |

### Leakage Experiment

A separate validation experiment deliberately included final score and certificate status to examine the effect of future information.

| Validation Model                 | Accuracy | Completion F1 |
| -------------------------------- | -------: | ------------: |
| Valid Logistic Regression        |   75.72% |         0.649 |
| Invalid model with future fields |   98.69% |         0.982 |

The unrealistically high result demonstrated why the two post-course fields should not be used. The invalid model was discarded and was never used to generate the final predictions.

---

## 4. Feature Encoding & Data Splitting

Categorical features were converted into numerical representations using **One-Hot Encoding**. Numerical features were processed using median imputation and standardisation.

The final model used 12 original input features, including age, education, city tier, weekly pledged hours, weekly logins, assignments submitted, forum activity, video coverage, mentor status, device, referral source and payment plan.

### How I split the data

| Dataset                   | Number of learners | Purpose                      |
| ------------------------- | -----------------: | ---------------------------- |
| Development set           |        1,913 (80%) | Model training and selection |
| Reserved test set         |          479 (20%) | Final evaluation             |
| Initial fitting subset    |              1,530 | First model training         |
| Initial validation subset |                383 | First model evaluation       |

Stratified splitting was used to maintain the class distribution. Five-fold stratified cross-validation was then performed on the development set, with a random seed of 42.

The preprocessing pipeline was fitted within each training fold. Evaluating a model on rows it has already learned from can produce an overly optimistic estimate of its performance.

### Feature Engineering

Two additional features were tested:

- **Quiet:** no assignment submissions and no forum posts.
- **Login-assignment interaction:** weekly login average multiplied by assignment submissions.

The quiet feature produced no meaningful improvement, and the interaction increased ordinary Logistic Regression F1 by approximately 0.003. Neither was retained in the final model.

---

## 5. Model Training & Comparison

### Baseline

The majority baseline achieved 62.66% accuracy on the first validation split and 62.84% on the reserved test set. It was used as the benchmark before training Logistic Regression.

The first Logistic Regression model achieved 75.72% validation accuracy and 0.649 completion F1.

### Models I tried

The following table shows mean results across the same five development folds at the default cutoff of 0.50. Precision, recall and F1 refer to completed courses (class 1).

| Model                        | Accuracy | Precision | Recall |  F1-Score | Notes                     |
| ---------------------------- | -------: | --------: | -----: | --------: | ------------------------- |
| Majority Baseline            |    62.7% |     0.000 |  0.000 |     0.000 | No learned risk ranking   |
| Logistic Regression          |    76.3% |     0.714 |  0.609 |     0.657 | Standard model            |
| Decision Tree                |    72.7% |     0.662 |  0.561 |     0.604 | Depth limited to 5        |
| Random Forest                |    74.9% |     0.697 |  0.575 |     0.630 | 150 trees                 |
| Balanced Logistic Regression |    73.8% |     0.625 |  0.747 | **0.680** | Balanced class weights    |
| Logistic + quiet             |    76.3% |     0.714 |  0.609 |     0.657 | No meaningful improvement |
| Logistic + interaction       |    76.4% |     0.713 |  0.614 |     0.660 | Small improvement         |
| Logistic + both              |    76.4% |     0.714 |  0.613 |     0.659 | Small improvement         |

### Observations & Final Model Selection

The Decision Tree was limited to `max_depth=5` to control its complexity. Ordinary Logistic Regression had better mean F1 than Decision Tree and Random Forest. Balanced Logistic Regression achieved the best mean completion F1 of **0.680**, so it was selected before the reserved test set was evaluated.

Balanced class weights gave the minority completion class more influence during training. This can affect probability calibration and should be considered if the scores are used operationally.

### My decision threshold

Because the goal is to identify learners who may need support, missing a dropout may be more costly than contacting a learner who would complete the course.

Using the development predictions, cutoffs from 0.10 to 0.95 were compared with an illustrative cost of 2 units per missed dropout and 1 per unnecessary contact.

| Completion cutoff | Dropouts missed | Unnecessary contacts | Illustrative cost |
| ----------------- | --------------: | -------------------: | ----------------: |
| 0.50              |             321 |                  180 |               822 |
| 0.70              |             115 |                  335 |               565 |
| 0.80              |              57 |                  443 |               557 |

The cutoff of **0.80** produced the lowest cost among the tested cutoffs under this assumption. It was selected to prioritise dropout recall, although a lower cutoff could be preferable when mentor capacity is limited. Actual costs are unknown.

---

## 6. Final Model Evaluation

The selected model was evaluated on 479 reserved test samples.

| Model                               | Test Accuracy | Completion F1 | Dropout Recall |
| ----------------------------------- | ------------: | ------------: | -------------: |
| Majority Baseline                   |        62.84% |         0.000 |        100.00% |
| Balanced Logistic Regression (0.50) |        77.87% |         0.728 |         76.74% |
| Balanced Logistic Regression (0.80) |        74.11% |         0.527 |         95.02% |

### Final Metrics

- **Test Accuracy:** 74.11%.
- **Precision (Class 1):** 82.14%.
- **Recall (Class 1):** 38.76%.
- **F1-Score (Class 1):** 52.67%.
- **Recall (Class 0):** 95.02%.

The chosen threshold increases dropout recall compared with the default cutoff, at the expense of completion F1 and overall accuracy.

### Detailed Metrics Breakdown

The classification metrics calculated from the final confusion matrix are:

| Class              | Precision | Recall | F1-Score | Support |
| ------------------ | --------: | -----: | -------: | ------: |
| 0 — Non-completers |      0.72 |   0.95 |     0.82 |     301 |
| 1 — Completers     |      0.82 |   0.39 |     0.53 |     178 |
| Macro average      |      0.77 |   0.67 |     0.67 |     479 |
| Weighted average   |      0.76 |   0.74 |     0.71 |     479 |

### Confusion Matrix

|              | Predicted 0 | Predicted 1 |
| ------------ | ----------: | ----------: |
| **Actual 0** |         286 |          15 |
| **Actual 1** |         109 |          69 |

- **286 True Negatives:** Non-completers correctly identified.
- **15 False Positives:** Non-completers predicted to complete, who may miss support.
- **109 False Negatives:** Completers predicted not to complete, who may receive unnecessary outreach.
- **69 True Positives:** Completers correctly identified.

The model made **355 correct predictions out of 479** test samples. In practice, a missed dropout may be more costly than an unnecessary mentor contact, which is the reason for the chosen threshold.

### What actually predicts dropping out

Permutation importance measured how much completion F1 decreased when a feature was shuffled.

| Feature                | Mean F1 Decrease |
| ---------------------- | ---------------: |
| Assignments submitted  |            0.170 |
| Video watch percentage |            0.056 |
| Weekly login average   |            0.045 |

Assignments submitted had the largest predictive importance. Development completers submitted 5.24 assignments on average, compared with 2.70 among dropouts. This is an association, not proof that submitting additional assignments causes successful completion.

---

## 7. Error Analysis & Challenges

### Notebook Execution Order

During the earlier data audit, the missing-value graph raised a `NameError` because `missing_table` had not been defined in the current runtime. Running the preceding cells in order resolved the error.

### Category Mapping Issue

During the AI-assisted notebook build, an incorrect replacement expression temporarily merged city tier labels. The expression was corrected and an assertion confirmed that only tiers 1, 2, 3 and unknown remained.

### Error Analysis

The model missed 14 of 61 dropouts who had submitted at least five assignments, compared with one of 240 dropouts who had submitted fewer than five.

This indicates that even learners who are active early in the course can require support. Assistance should not be limited only to those predicted to be at risk.

### Honesty section

The technical implementation and documentation were AI-assisted. The earlier missing-value error is documented above; the category correction happened during the AI-assisted build. Personal understanding of the code, actual work history and individual learning reflections have not yet been independently confirmed.

### What I would do with two more weeks

1. Verify the timing of engagement features and evaluate a later cohort, because the model must use information available early in the course.
2. Check probability calibration and errors across learner groups to make the risk estimates more reliable.
3. Test whether mentor outreach improves completion in a small, controlled pilot.

---

## 8. Holdout Predictions & Reproducibility

After selecting the model and threshold, it was retrained on all 2,392 labelled learners and used to generate predictions for the separate holdout dataset.

The predictions were saved in `predictions.csv` with the required columns:

```text
learner_id,predicted_completed,predicted_probability
```

| Predicted Outcome    | Number of Learners |
| -------------------- | -----------------: |
| Did not complete (0) |                330 |
| Completed (1)        |                 70 |
| Total                |                400 |

All 400 holdout IDs were included exactly once, with valid binary classes and probabilities formatted to four decimal places.

The complete notebook was independently rerun locally, and it reproduced the same cleaned data and predictions. No separate pickle model was saved; the notebook recreates the trained model when executed.

### Level 3 — what I chose to do

Day 7 includes a ranked mentor outreach list based on the predicted probability of completion.

If the program has capacity for 100 calls, mentors can contact the first 100 learners with the lowest completion scores. In the historical reserved test set, the top 100 by risk would have reached 96 actual dropouts, compared with approximately 63 expected from random selection.

### If I were advising the program team

- Contact learners with low assignment activity and offer help with difficult tasks.
- Send a check-in or mentor booking option to learners with low engagement.
- Maintain access to support for all learners, including those not flagged by the model.

The historical ranking result does not establish that mentor calls will prevent dropouts.

---

## 9. Model Limitations

1. The model should be treated as an early-warning support tool rather than an automatic decision-maker.
2. The chosen threshold has 38.76% completion recall, so some learners who would complete may receive unnecessary outreach.
3. The findings reflect associations and should not be interpreted as proof of causation.
4. Class-weighted probability estimates may need calibration before use.
5. The assignment-submission feature timing requires confirmation, and model performance may change in a later cohort.
6. True holdout outcomes are unavailable, so the external holdout accuracy is unknown.

### What is unfinished or broken in this submission

All notebook cells and generated CSVs were successfully reproduced locally. A clean dependency installation and a live Google Colab rerun have not yet been verified. Genuine personal work-log dates, hours, reflection, AI disclosure review and Git history are not confirmed. The required video walkthrough is intentionally omitted.

---

## 10. Repository File Structure

- `notebooks/Course_Completion_Predictor.ipynb` — Single notebook covering all seven days, including code, graphs and outputs.
- `data/cohort_train.csv` — Original labelled training dataset.
- `data/cohort_holdout.csv` — Original unlabelled holdout dataset.
- `data/cleaned_train.csv` — Cleaned training dataset.
- `data/DATA_DICTIONARY.md` — Dataset field definitions.
- `predictions.csv` — Verified predictions for all 400 holdout learners.
- `LOG.md` — Day-wise technical project summary.
- `AI_USAGE.md` — Disclosure of AI assistance.
- `README.md` — Project overview, results and execution instructions.
- `REPORT.md` — Detailed project findings.
- `requirements.txt` — Pinned analysis dependencies.

---

## 11. Conclusion & Key Takeaways

1. The course completion problem was implemented as a binary classification task using information intended to be available by week 3.
2. Duplicate records, invalid values and inconsistent categories were handled while preserving the original datasets.
3. Post-course fields were excluded to avoid data leakage, and preprocessing was fitted only on training rows.
4. Balanced Logistic Regression was selected using cross-validation and achieved 74.11% accuracy with the chosen threshold, compared with 62.84% for the majority baseline.
5. The selected threshold identified 95.02% of eventual dropouts in the reserved test set. Assignment submissions, video coverage and login activity were the strongest predictors.
6. Predictions were generated for all 400 holdout learners, and a risk-ranked outreach list was provided for mentors.

The project demonstrates the main stages of a machine learning classification workflow, from dataset preparation through honest evaluation and practical interpretation.
