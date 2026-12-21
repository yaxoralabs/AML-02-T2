# Requirements — Loan Default Prediction Model

**Domain:** AI & Machine Learning | **Difficulty:** Intermediate

> See [README.md](./README.md) to get started, and [SUBMISSION.md](./SUBMISSION.md) for the deliverables checklist, student documentation, and reflection questions.

---

## Project Overview
Lending risk analysts need to identify borrowers who may fail to repay their loans. Build a machine learning project that applies feature engineering and compares at least three distinct classification models on the same test set to predict loan default.

---

## Recommended Tech Stack & Allowed Alternatives
- **Core Stack:** Python, scikit-learn, Jupyter, feature engineering, comparing several models
- **Allowed Alternatives:**
  - **Programming Language:** R
  - **Data Processing (Python):** Polars
  - **Data Processing (R):** No approved alternative currently listed
  - **Machine Learning (R):** Tidymodels or Caret
  - **Machine Learning (Python):** scikit-learn is required for Python (no alternative listed)

---

## Mandatory Requirements
1. **Dataset & `DATA.md` (No Personal Data):** Include `DATA.md` listing source, licence, row count, and column count. Dataset must have at least **2,000 rows**, **8 feature columns**, and a binary or categorical target, without personal data.
2. **Feature Engineering:** Implement and document a feature engineering process transforming original input features into additional or modified predictive features.
3. **Compare Three+ Models:** Train at least **three distinct classification models** using the engineered features to predict loan default.
4. **Committed Model Comparison Report:** Commit a report showing **accuracy**, **precision**, **recall**, and **F1-score** for each model on the exact same test data.
5. **Model Selection Analysis:** Document findings identifying the selected model and justifying its selection using the reported comparison metrics.

---

## Dataset Deliverable
- Update **[DATA.md](./DATA.md)** with the dataset's source, licence, row count, and column count (at least 2,000 rows, 8 feature columns, and a binary or categorical target, without personal data), and commit the dataset file (or documented download script) inside `data/`.
