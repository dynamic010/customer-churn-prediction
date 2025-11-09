# Customer Churn Prediction (Machine Learning Project)

This project predicts which telecom customers are likely to stop using the service (churn).  
The goal is to help businesses improve customer retention strategies using data-driven insights.

---

## 📊 Key Idea
We analyze customer behavior patterns such as:
- Contract type
- Billing method
- Monthly charges
- Tenure (how long the customer has been with the company)
- Service usage (Support, Streaming, Internet Service etc.)

Then we build a **Machine Learning model** to classify whether a customer is likely to churn.

---

## 🧠 Model Performance
| Model | ROC-AUC |
|------|---------|
| Logistic Regression | 0.74 |
| Random Forest | **0.72** |

Random Forest model was used for interpretation and churn factor analysis.

---

## 🔍 Feature Importance (Churn Drivers)

Customers are more likely to churn if:

| Factor | Insight |
|--------|---------|
| Contract | **Month-to-month contracts** churn more |
| TechSupport | Customers **without tech support** churn more |
| MonthlyCharges | **Higher bills → higher churn** |
| Tenure | **New customers churn early** |
| PaperlessBilling | Some customers using paperless billing churn more |

---

## 🎯 Business Recommendations

| Action | Benefit |
|--------|---------|
| Offer discount for **6-month / 1-year plans** | Reduces churn from month-to-month users |
| Provide **onboarding & tech support follow-ups** | Helps new customers stay |
| Give **loyalty rewards** to long-term customers | Strengthens retention |
| Show billing clarity | Reduces frustration from unclear charges |

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib
- Google Colab

---

## 📂 Files in this Repository
| File | Description |
|------|-------------|
| `Churn_Project_Colab_Notebook.ipynb` | Full notebook: preprocessing, training, evaluation, visualization |
| `churn_synthetic.csv` | Dataset used for training |

---

## 🔗 Connect
If you'd like to collaborate or discuss ML projects, feel free to connect!

