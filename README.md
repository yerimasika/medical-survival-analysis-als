# ALS Survival Prediction with Machine Learning

This repository presents a **machine learning project** focused on predicting the survival outcomes of patients diagnosed with **Amyotrophic Lateral Sclerosis (ALS)** using clinical and demographic features.

The project addresses common challenges in medical data science, including **class imbalance**, **model calibration**, and **performance evaluation in high-stakes settings**.

It was developed as part of an academic project within a Master’s degree in **Data Science and Economics**.

---

## Project Objective

ALS is a rare and severe neurodegenerative disease with highly heterogeneous patient trajectories.  
The goal of this project is to:

- predict patient survival categories using supervised learning,
- compare multiple classification models,
- handle strong class imbalance,
- and evaluate models with appropriate metrics beyond simple accuracy.

The focus is on **robust, interpretable, and clinically meaningful predictions** rather than purely theoretical performance.

---

## Dataset

- **Type**: Clinical and demographic patient data
- **Target**: Survival outcome (binary / categorical classification)
- **Features include**:
  - Age and demographic variables
  - Clinical indicators
  - Disease progression metrics

📌 The dataset is **not included** in this repository to preserve confidentiality.  
All data used are anonymized and provided for academic purposes only.

---

## Methodology

### 1. Data Preprocessing
- Handling missing values
- Feature scaling and normalization
- Encoding categorical variables
- Train / test split with stratification

### 2. Class Imbalance Handling
Several strategies are explored:
- No rebalancing (baseline)
- Random under-sampling
- SMOTE (Synthetic Minority Over-sampling Technique)

### 3. Models Implemented
- Logistic Regression
- Random Forest
- K-Nearest Neighbors (KNN)
- Naive Bayes

### 4. Probability Calibration
To improve clinical usability:
- Isotonic regression is applied to calibrate predicted probabilities
- Comparison of calibrated vs non-calibrated models

---

## Evaluation Metrics

Given the medical context, model evaluation focuses on:
- ROC curve and **AUC**
- Sensitivity and specificity
- Youden’s Index for optimal threshold selection
- Confusion matrices
- Calibration curves

Accuracy alone is not considered sufficient.

---

## Key Results

- Random Forest achieves strong discriminatory power
- Calibration significantly improves probability reliability
- SMOTE improves recall for the minority class
- Threshold optimization leads to better clinical trade-offs
- Model interpretability remains essential for medical use

---

## Technologies Used

- Python
- Pandas / NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## Repository Structure

```
├── Code/als_survival_prediction.ipynb   # Main notebook (EDA, modeling, evaluation)
├── als_survival_prediction.pdf                   # Full project report
├── README.md
```

---

## Why This Project Matters

This project demonstrates the ability to:
- Work on **real-world medical data**
- Handle **imbalanced classification problems**
- Apply **model calibration and threshold optimization**
- Use appropriate evaluation metrics for sensitive domains
- Combine technical rigor with domain awareness

It reflects a strong interest in **applied machine learning with real societal impact**.

---

## Author

**Sika**  
Data Scientist | Applied Machine Learning & Health Analytics  

---

## Notes

This repository is shared for educational and portfolio purposes.  
It is not intended for clinical decision-making.
