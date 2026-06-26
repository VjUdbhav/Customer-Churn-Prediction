# 🔮 Customer Churn Prediction

An end-to-end Machine Learning project to predict whether a telecom customer will churn, built using the IBM Telco Customer Churn dataset.

---

## 📁 Project Structure

```
Customer_Churn_Prediction/
├── Customer_Churn_Prediction.ipynb   ← Main notebook (clean version)
├── README.md
├── Dataset/
│   └── customer_churn.csv
├── Models/
│   └── best_customer_churn_model.pkl ← Saved best model (Random Forest)
└── Output/
    ├── plots/                         ← 13 EDA visualisations
    ├── confusion_matrices/            ← Side-by-side confusion matrices
    ├── feature_importance/            ← DT, RF, XGBoost importance plots
    └── model_comparison/              ← Performance table + bar chart
```

---

## 📊 Dataset

- **Source:** IBM Telco Customer Churn (Kaggle)
- **Rows:** 7,043 customers | **Columns:** 21
- **Target:** `Churn` (Yes / No)
- **Class imbalance:** ~73.5% No vs 26.5% Yes

---

## 🔧 Libraries Used

| Library | Purpose |
|---------|---------|
| `pandas`, `numpy` | Data manipulation |
| `matplotlib`, `seaborn` | Visualisation |
| `scikit-learn` | Preprocessing, modelling, evaluation |
| `imbalanced-learn` | SMOTE oversampling |
| `xgboost` | Gradient boosting classifier |
| `joblib` | Model serialisation |

---

## 🚀 How to Run

1. **Install dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost joblib
   ```

2. **Place dataset:**  
   Put `customer_churn.csv` inside the `Dataset/` folder.

3. **Open the notebook:**  
   ```bash
   jupyter notebook Customer_Churn_Prediction.ipynb
   ```

4. **Run all cells** (Kernel → Restart & Run All).

---

## 🤖 Models Trained

| Model | Accuracy |
|-------|----------|
| Decision Tree | ~76% |
| **Random Forest** | **~78%** ✅ Best |
| XGBoost | ~77% |

**Best Model: Random Forest** — saved to `Models/best_customer_churn_model.pkl`

---

## 🔑 Key Insights

1. **Contract type** is the strongest churn predictor — month-to-month customers churn 8× more than two-year contract customers.
2. **Fiber optic internet** users churn at nearly twice the rate of DSL users.
3. **Electronic check** payers are highest-risk payment segment.
4. **Short tenure** (<12 months) customers are the most vulnerable group.
5. **High monthly charges** ($70+) strongly correlate with churn.

---

## 🔮 Predictive System

The notebook includes a `predict_churn()` function that accepts raw customer data and returns:
- Predicted class (Churn / Not Churn)  
- Churn probability  
- Actionable recommendation

---

## 📝 Author

Built as a portfolio-ready end-to-end ML project demonstrating data preprocessing, EDA, class imbalance handling, multi-model training, evaluation, and deployment patterns.
