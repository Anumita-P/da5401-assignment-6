# Assignment 6 — Handling Missing Data in the UCI Credit Card Dataset  
**Name:** Anumita  
**Roll Number:** BE22B004  

---

## Overview
This assignment explores different methods to handle missing data using the **UCI Credit Card Dataset**, focusing on how imputation strategies impact model performance.  
Four datasets (A–D) were created using distinct missing-value handling techniques, and each was evaluated using a **Logistic Regression** classifier.

---

## Steps Performed

### 1. Data Preparation
- Loaded the dataset: `UCI_Credit_Card.csv`
- Artificially introduced **5% Missing At Random (MAR)** values in three numerical columns:  
  `AGE`, `BILL_AMT1`, and `BILL_AMT2`
- Saved the modified dataset as `UCI_Credit_Card_with_Missing.csv`

---

### 2. Imputation Strategies

| Dataset | Method | Description |
|----------|---------|-------------|
| **A** | Median Imputation | Missing values replaced with the column median. Median is robust to outliers and skewed data. |
| **B** | Linear Regression Imputation | Missing `AGE` values predicted using Linear Regression trained on other variables. Assumes data is Missing At Random (MAR). |
| **C** | KNN Regression Imputation | Non-linear regression using **K-Nearest Neighbors (k=5)** for imputation. Captures complex relationships. |
| **D** | Listwise Deletion | Rows containing missing values removed entirely from the dataset. |

---

### 3. Model Training and Evaluation
1. Split each dataset into **80% training** and **20% testing** sets.  
2. Standardized features using **StandardScaler**.  
3. Trained a **Logistic Regression** classifier (`max_iter=1000`) for each dataset.  
4. Evaluated performance using **Accuracy, Precision, Recall, and F1-score**.

---

## Results Summary

| Model | Accuracy | Precision (Class 1) | Recall (Class 1) | F1-score (Class 1) | Weighted F1-score |
|--------|-----------|---------------------|------------------|--------------------|--------------------|
| Model A (Median Imputation) | 0.8075 | 0.69 | 0.24 | 0.35 | 0.77 |
| Model B (Linear Regression Imputation) | 0.8109 | 0.72 | 0.24 | 0.36 | 0.77 |
| Model C (KNN Regression Imputation) | 0.8083 | 0.69 | 0.24 | 0.36 | 0.77 |
| Model D (Listwise Deletion) | 0.8138 | 0.73 | 0.25 | 0.37 | 0.78 |

---

## Discussion

### Listwise Deletion (Model D)
- Removes all rows with missing values → smaller dataset size  
- May introduce bias if missingness is **not MCAR**  
- Reduces statistical power and generalizability  

### Imputation Methods (Models A–C)
- Retain full dataset, preserving information and variance  
- Median imputation is simple and robust  
- Regression-based imputation leverages data relationships  
- KNN captures non-linear patterns but may risk overfitting  

---

## Insights
- **Linear Regression Imputation (Model B)** achieved the best balance between accuracy and stability.  
- It preserves all data and aligns with the assumption that missingness depends on observed variables (MAR).  
- **Recommendation:** Use **Linear Regression Imputation** for this dataset to retain information while maintaining predictive performance.

---

