# 📊 Customer Churn Analysis & Prediction (Telco Dataset)
### By **Parth Chetan Rajguru**

---

## 🔥 Project Overview  
This project analyzes **customer churn** for a telecommunications company and builds predictive machine‑learning models to identify customers most likely to leave.  

It includes **end‑to‑end data processing**, **feature engineering**, **EDA**, **modeling**, **evaluation**, and **business insights**—all designed to be portfolio‑ready and recruiter‑impressive.

---

## 📁 Dataset  
The dataset contains customer behavioral & service‑usage features such as:  
- Demographics  
- Account information  
- Contract type  
- Call usage  
- Internet plan  
- Customer service interactions  
- Churn flag  

---

## 🧹 Preprocessing  
✔ Missing values imputed  
✔ Categorical features encoded  
✔ Numerical features scaled  
✔ Engineered features created (usage intensity, total usage score, etc.)  
✔ Multicollinearity handled  
✔ Train-test split applied  

---

## 📈 Models Trained  
The following ML models were built and compared:  
- Logistic Regression  
- Balanced Logistic Regression  
- SMOTE Logistic Regression  
- RandomUnderSampler Logistic Regression  
- Decision Tree  
- Random Forest  
- XGBoost  
- KNN  
- Support Vector Machine (SVM)

---

## 🏆 Model Comparison Summary  
| Model | Accuracy | Precision | Recall | F1‑Score | ROC AUC |
|-------|----------|----------|--------|----------|---------|
| Random Forest | **0.9175** | **0.9375** | 0.4639 | 0.6207 | **0.8569** |
| XGBoost | **0.9190** | 0.8308 | **0.5567** | **0.6667** | 0.8357 |

**Final Best Model → Random Forest**  
Chosen for its **highest precision**, **excellent AUC**, and balanced performance.

---

## 🔍 Key Findings (Business Insights)
- Customers with **month‑to‑month contracts** churn the most.  
- **High call usage**, especially **day‑time minutes**, strongly influences churn.  
- Customers who make **many customer service calls** are at high churn risk.  
- **Fiber optic** users show significantly higher churn than DSL users.  
- Short‑tenure customers churn much more frequently.

---

## 🧠 Feature Importance (Random Forest – Top Drivers)
1. Total day minutes  
2. Total usage score  
3. Customer service calls  
4. High customer service flag  
5. Day usage intensity  
6. Evening minutes  
7. Night minutes  
8. Day calls  
9. International minutes  
10. Night calls  

---

## 🚀 How to Use This Project
1. Clone the repository  
2. Install required dependencies  
3. Run preprocessing & EDA notebooks  
4. Train models  
5. Compare outputs & generate predictions  

---

## 📂 Files Included
- `preprocessing.ipynb`  
- `EDA.ipynb`  
- `modeling.ipynb`  
- `random_forest_churn_model.joblib`  
- `preprocessed_churn_data.csv`  
- `README.md` (this file)

---

## 👨‍💻 Author  
**Parth Chetan Rajguru**  
Master of Business Analytics — Macquarie University  
Business Analyst | Data Science | AI & ML Enthusiast  

---

## ⭐ If you like this project  
Star ⭐ the repo and connect with me on LinkedIn!
