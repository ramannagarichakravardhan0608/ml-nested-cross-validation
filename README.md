# Nested Cross-Validation Machine Learning Pipeline

## Overview
This repository contains a **production-ready Machine Learning pipeline** built using **Nested Cross-Validation** and **Optuna** to ensure unbiased model evaluation and prevent data leakage.

The project follows **industry-level best practices** including modular code design, custom preprocessing, hyperparameter optimization, early stopping, and artifact tracking.

---

## Why Nested Cross-Validation?
Nested Cross-Validation is used to avoid over-optimistic results during hyperparameter tuning.

- **Inner loop** → Hyperparameter tuning (Optuna)
- **Outer loop** → Model evaluation
- Prevents data leakage
- Produces reliable performance metrics

---

## Project Structure

NESTEDCROSS/

│
├── main.py
├── load_and_prepare_data.py
├── preprocessing_pipeline.py
├── custom_sklearn_transformers.py
├── model_factory.py
├── optuna_nested_cross_validation.py
├── training_and_early_stopping.py
├── metrics_and_helpers.py
├── imports_and_env_setup.py
├── config_and_constants.py
├── requirements.txt



---

## File & Folder Explanation

### main.py
Entry point of the project.  
Triggers the complete ML pipeline including data loading, nested CV, training, and artifact saving.

---

### load_and_prepare_data.py
Loads the dataset and prepares features and target variables.

---

### preprocessing_pipeline.py
Defines the sklearn preprocessing pipeline:
- Missing value imputation
- Scaling
- Encoding categorical features
- Polynomial features / PCA (optional)

---

### custom_sklearn_transformers.py
Contains custom sklearn-compatible transformers:
- Ensures DataFrame consistency
- Groups rare categorical values

---

### model_factory.py
Creates ML models dynamically (XGBoost, LightGBM, ensembles).

---

### optuna_nested_cross_validation.py
Implements Nested Cross-Validation using Optuna:
- Inner CV for hyperparameter tuning
- Outer CV for unbiased evaluation

---

### training_and_early_stopping.py
Handles model training with early stopping to prevent overfitting.

---

### metrics_and_helpers.py
Defines evaluation metrics such as RMSE, MAE, and helper utilities.

---

### imports_and_env_setup.py
Centralized imports and sklearn environment configuration.

---

### config_and_constants.py
Stores all constants and configuration values:
- Random state
- CV splits
- Artifact paths

---

### artifacts/
Automatically generated output files:
- Trained model
- Evaluation report
- Model card

(Not committed to GitHub)

---

### requirements.txt
Lists all Python dependencies required to run the project.

---

## How to Run

bash
python3 -m venv venv
source venv/bin/activate
python3 -m pip install -r requirements.txt
python3 main.py 

Output Artifacts
artifacts/
├── production_model.joblib
├── nestedcv_report.json
├── model_card.json

Technologies Used

Python

Scikit-learn

Optuna

XGBoost

LightGBM

Pandas

NumPy

Interview Summary

This project demonstrates a production-grade ML pipeline using Nested Cross-Validation and Optuna to achieve reliable model evaluation while avoiding data leakage.

Author

Ramannagari Chakravardhan


---

## ✅ FINAL STEPS (10 SECONDS)

```bash
git add README.md
git commit -m "Add professional README"
git push origin main




