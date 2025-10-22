# Financial Fraud Detection

This project builds and evaluates machine learning models for credit card fraud detection using the Kaggle Credit Card Fraud Dataset.  
It demonstrates data cleaning, exploratory data analysis (EDA), handling class imbalance, and training multiple classification models with class weighting.

---

## Models Implemented

The notebook compares multiple models trained on the dataset:

- **Logistic Regression** — baseline linear model with class weights  
- **Random Forest Classifier** — ensemble model balancing precision and recall  
- **XGBoost Classifier** — gradient boosting model achieving the best overall balance  

Each model is evaluated using:
- Precision  
- Recall  
- F1-score  
- Accuracy  
- ROC-AUC  
- Confusion Matrix  

---

## Key Results (Summary)

| Model | Accuracy | ROC-AUC | Precision (Fraud) | Recall (Fraud) | F1-Score (Fraud) |
|-------|-----------|---------|-------------------|----------------|------------------|
| Logistic Regression | 0.977 | 0.93 | 0.06 | **0.89** | 0.12 |
| Random Forest | 0.999 | 0.89 | 0.85 | 0.77 | 0.81 |
| XGBoost | **0.9995** | **0.91** | **0.89** | 0.82 | **0.85** |

**XGBoost** achieved the best trade-off between precision and recall, making it the most balanced and deployment-ready model.

---

## Dataset Description

- **Source:** Kaggle - Credit Card Fraud Detection Dataset  
- **Size:** 284,807 transactions  
- **Fraudulent Cases:** 492 (≈ 0.17%)  
- **Features:**
  - Time and Amount (numeric)  
  - V1–V28 — PCA-transformed features  
  - Class — Target variable (0 = Normal, 1 = Fraud)  

---

## Future Improvements

- Apply SMOTE or ADASYN for resampling  
- Experiment with LightGBM or CatBoost  
- Optimize hyperparameters with GridSearchCV  
- Deploy model via Streamlit or Flask API  

---

## Author

**Anas MOUADA**  
Fès, Morocco  
Email: [anasmouada0@gmail.com](mailto:anasmouada0@gmail.com)
