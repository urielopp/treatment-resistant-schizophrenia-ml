# Treatment-Resistant Schizophrenia (TRS) Predictive Model

A Machine Learning project predicting Treatment-Resistant Schizophrenia (TRS) using multimodal clinical, genetic, and neuroimaging data. 

Developed as part of the Artificial Intelligence Degree (GIA) at Universitat Politècnica de Catalunya (UPC - FIB), this project balances the technical requirements of a Kaggle competition with the ethical and practical needs of a real-world clinical environment.

---

## Overview

Treatment-Resistant Schizophrenia (TRS) affects a subset of patients who do not respond adequately to standard antipsychotic treatments. Early identification is clinically valuable, as it prevents prolonged exposure to ineffective medications and enables timely escalation to alternative therapies.

This project frames TRS identification as a binary classification problem: predicting whether a patient will respond to standard treatment (NTRS = 0) or exhibit treatment resistance (TRS = 1).

---

## Dataset & Preprocessing

The dataset covers demographic, laboratory, genetic, and neuroimaging features. The training set is moderately imbalanced, containing 9,000 observations (6,162 NTRS vs. 2,838 TRS).

To ensure robust model performance, the data pipeline included:
*   **Missing Value Imputation:** Applied K-Nearest Neighbors (KNN) imputation exclusively after scaling to prevent data leakage.
*   **Feature Encoding:** One-Hot Encoding and Ordinal Encoding applied to categorical variables (e.g., `Ethnicity`, `CYP2D6_metabolic_phenotype`) depending on the algorithm requirements.
*   **Class Imbalance Handling:** Addressed during training using algorithm-specific class weights rather than resampling techniques, preventing artificial data generation.

---

## Methodology & Model Architecture

The project explores three main classification algorithms, evaluated through 5-fold cross-validation. A critical aspect of this study was the **Threshold Optimization**: shifting the decision boundary to prioritize **Recall** over Accuracy, ensuring that actual TRS patients are not missed (minimizing false negatives).

1.  **Support Vector Machines (SVM):** Tested with Linear and RBF kernels. The RBF kernel provided the best overall Kaggle metric.
2.  **XGBoost:** Tree-based ensemble evaluated for non-linear pattern recognition.
3.  **Custom Logistic Regression:** Implemented entirely from scratch using Python. It features mini-batch gradient descent, L2 regularization to prevent overfitting, and custom `fit`/`predict` methods wrapped for `GridSearchCV` compatibility.

---

## Key Results

The evaluation was split into two distinct goals: maximizing pure statistical performance (for Kaggle) and maximizing patient safety (Clinical approach).

### 1. Kaggle Competition Candidate (Max F1-Macro)
Optimized for the competition's primary metric using a standard 0.5 threshold.
*   **Model:** SVM (RBF Kernel)
*   **Validation F1-Macro:** 0.5747
*   **Kaggle Test Score:** 0.55
*   **ROC-AUC:** 0.632

### 2. Clinical Environment Candidate (Max Recall)
Optimized to act as a medical screening filter. The decision threshold was lowered to 0.40 to capture the vast majority of positive cases.
*   **Model:** Custom Logistic Regression
*   **Recall (Sensitivity):** 0.8204 (Successfully identifies ~82% of actual TRS patients)
*   **Validation F1-Macro:** 0.4593

### Model Interpretability (Explainable AI)
To provide clinical transparency, an **Explainable Boosting Machine (EBM)** was trained. Global importance analysis revealed that `Initial_response` is the strongest predictor (score ~0.3), demonstrating a clear inverse relationship: poorer initial responses drastically increase the probability of long-term treatment resistance.

---

## Limitations

While the models successfully capture underlying patterns better than random chance, precision remains low when optimizing for high recall. This means the clinical model generates false positives and should be used strictly as an early-warning filtering tool, not as a definitive diagnostic instrument.

---

*Note: The detailed academic report containing the full mathematical methodology, comprehensive statistical outputs, and deep exploratory data analysis (EDA) is available in the repository in Catalan (`memoria.pdf`).*
