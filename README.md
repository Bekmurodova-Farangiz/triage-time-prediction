# Emergency Department Admission Prediction

## Project Overview

This project develops a machine learning pipeline to predict hospital admission from emergency department (ED) visits using structured clinical and administrative data.

The dataset contains 215,999 ED visits described by 972 heterogeneous features, including demographic information, triage severity indicators, administrative variables, and structured clinical complaint indicators.

The objective is to predict whether a patient will be:

- 0 → Discharged  
- 1 → Admitted  

This is a binary classification problem with moderate class imbalance.

---

## Dataset Characteristics

- 215,999 patient encounters  
- 972 features  
- Mixed data types:
  - Numerical (age, ESI, laboratory measurements)
  - Categorical (gender, race, insurance type, arrival mode)
  - Binary clinical indicators (0/1 variables)
- Real-world missingness patterns  
- High-dimensional clinical dataset  

---

## Methodology

The project follows a structured machine learning workflow:

### 1. Exploratory Data Analysis (EDA)
- Identification of feature types  
- Distribution analysis of numerical variables  
- Target variable imbalance analysis  
- Relationship analysis between key predictors (age, ESI) and admission outcome  

### 2. Preprocessing Pipeline
- Median imputation for numerical features  
- Most-frequent imputation for categorical and binary features  
- One-hot encoding for categorical variables  
- Standard scaling for continuous variables  
- Full preprocessing implemented using ColumnTransformer and Pipeline  
- Data leakage prevention by fitting preprocessing only on training data  

### 3. Modeling
- Logistic Regression (baseline model)  
- Extra Trees Classifier  
- Hyperparameter tuning using RandomizedSearchCV  
- Stratified cross-validation  

### 4. Evaluation Metrics
- ROC-AUC  
- Precision, Recall, and F1-score  
- Confusion Matrix  
- Threshold tuning for improved clinical sensitivity  

---

## Key Results

- Best ROC-AUC: approximately 0.90  
- Strong cross-validation performance  
- Threshold tuning improved recall for admitted patients  
- Reproducible preprocessing pipeline design  

---

## Technologies Used

- Python  
- pandas  
- numpy  
- scikit-learn  
- matplotlib  
- seaborn  

---

## Why This Project Matters

Early prediction of hospital admission can:

- Improve hospital bed management  
- Reduce emergency department overcrowding  
- Support triage decision-making  
- Enhance resource planning  

This project demonstrates how machine learning can be applied to real-world clinical operational challenges using structured healthcare data.
├── data/
├── notebooks/
├── models/
├── report/
├── figures/
└── README.md
Author
Bekmurodova Farangiz
