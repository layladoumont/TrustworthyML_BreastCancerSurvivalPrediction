# Trustworthy ML — Breast Cancer 5-Year Mortality Prediction

This repository contains the code and traceability documentation for a machine learning project predicting 5-year overall mortality on the **SEER Breast Cancer dataset**. The entire workflow is designed and audited following the **FUTURE-AI** guidelines for trustworthy medical AI.

---

## Repository Contents

Here is what each file in this repository contains and what you can expect when opening it:

* **`Breast_cancer.ipynb`**  
  The main Google Colab notebook containing the end-to-end implementation. It includes data cleaning, target construction, exploratory data analysis (EDA), custom preprocessing, model training and hyperparameter tuning, calibration checks, and the complete FUTURE-AI evaluation (fairness tests, perturbation-based robustness checks, internal–external validation for universality, and Decision Curve Analysis for usability).

* **`FUTURE-AI Criterion 3 - Traceability.pdf`**  
  The full project report documenting every methodological decision, encoding rule, validation protocol, and FUTURE-AI assessment result. It is intended to give the reader a human-readable overview of the project and allows to replicate the experimental setup without digging through the notebook cells first.

* **`traceability_report.json`**  
  It stores the exact pipeline configuration, random seed (`SEED = 42`), selected hyperparameters, learned decision thresholds, and summary evaluation metrics for auditability. It is a direct output of the Colab notebook. 

* **`traceability_split_manifest.csv`**  
  It tracks the exact train/test split assignment for the evaluable cohort (`3,270` patients: `2,452` train, `818` test). It allows an external reviewer to verify that no patient overlap or data leakage occurred between training and evaluation. It is a direct output of the Colab notebook.

* **`traceability_test_predictions.csv`**  
  It contains the archived test-set outputs of the final selected model, containing the predicted 5-year mortality probabilities and binary classifications for all `818` test patients. This file enables independent verification of all reported test metrics, calibration curves, fairness audits, and net benefit calculations. It is a direct output of the Colab notebook.

---

## Reproducibility & Usage

1. **Open the notebook:** You can run `Breast_cancer.ipynb` directly in **Google Colab** or locally in a standard Python 3 environment.
2. **Dataset:** The notebook expects the `SEER_Breast_Cancer_Dataset.csv` file (loaded via Google Drive in the original Colab setup; update the file path in Section 1 if running locally).
3. **Deterministic execution:** All splits, cross-validation folds, model training steps, and bootstrap resamples are anchored to `SEED = 42` so results can be reproduced consistently.
