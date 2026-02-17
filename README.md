# 🧠 Brain Tumor 2-Year Survival Prediction  
### TCGA LGG Clinical Dataset | Supervised Machine Learning

---

## 📌 Project Overview

This project predicts **2-year overall survival (OS)** in patients diagnosed with **Lower-Grade Glioma (LGG)** using supervised machine learning techniques.

The task is formulated as a **binary classification problem**, where the objective is to determine whether a patient survives at least 2 years after diagnosis.

---

## 📊 Dataset

**Source:** TCGA LGG Clinical Dataset  
**DOI:** https://doi.org/10.5281/zenodo.8190154  

The dataset contains clinical and survival-related variables for patients diagnosed with lower-grade glioma.

---

## 🎯 Target Definition

The target variable `y_2yr_os` represents 2-year overall survival:

- **1** → Patient survived ≥ 2 years  
- **0** → Patient died within 2 years  

To ensure correct labeling:

- Patients censored before the 2-year horizon were excluded.
- Survival and follow-up variables were converted to numeric.
- Missing survival information was removed.

---

## 🧹 Data Preprocessing

- Removal of missing survival data
- Conversion of survival fields to numeric format
- Exclusion of censored patients with follow-up < 2 years
- Imputation of missing feature values
- Encoding of categorical variables
- Feature scaling (where applicable)

---

## 🔍 Feature Selection Methods

Two independent feature selection strategies were applied:

### 1️⃣ Mutual Information (MI)
Selects features based on statistical dependency with the target.

### 2️⃣ LASSO (L1 Regularization)
Performs embedded feature selection by shrinking less important coefficients to zero.

---

## 🤖 Models Implemented

The following classifiers were evaluated:

- Logistic Regression  
- Random Forest Classifier  
- Support Vector Machine (SVC)  

Each model was trained using both feature selection approaches.

---

## 📈 Evaluation Metrics

Model performance was assessed using:

- ROC Curve  
- Area Under the Curve (AUC)  
- Sensitivity (Recall)  
- Specificity  

ROC curves were generated to compare performance across feature selection strategies.

---

## 🚀 Run Online (Google Colab)

The full notebook can be executed directly in Google Colab:

👉 https://colab.research.google.com/drive/1tQyL41lfjl8CJgKxqFvOvoBZgVCDw860?usp=sharing  

**Note:**  
The dataset is not embedded in the notebook.  
Download it using the DOI above and upload it manually to the Colab session before execution.

---

## 👩‍💻 Author

**Almedina Katkić**
