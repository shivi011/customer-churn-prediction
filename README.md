# 📊 Customer Churn Prediction System

## 📌 Overview
This project builds an end-to-end machine learning pipeline to predict customer churn using telecom customer data. The goal is to identify high-risk customers and support proactive retention strategies by optimizing the model for business impact.

---

## 🎯 Objectives
- Predict whether a customer will churn
- Identify key drivers of churn
- Optimize model performance for recall (churn detection)
- Provide actionable business insights

---

## 🧠 Approach

### 1. Data Preprocessing
- Converted `TotalCharges` to numeric and handled missing values
- Dropped irrelevant columns such as `customerID`
- Cleaned and prepared data for modeling

---

### 2. Feature Engineering
- Applied binary encoding for Yes/No features
- Used one-hot encoding (`pd.get_dummies`) for categorical variables
- Avoided multicollinearity using `drop_first=True`
- Scaled numerical features using `StandardScaler`

---

### 3. Exploratory Data Analysis (EDA)
Performed analysis to understand churn patterns:
- Customers with **month-to-month contracts** showed higher churn
- Higher **monthly and total charges** correlated with churn
- **Fiber optic users** showed higher churn behavior

---

### 4. Model Building

#### 🔹 Logistic Regression (Baseline)
- Accuracy: 0.79  
- Recall (Churn): 0.52  
- Precision (Churn): 0.62  

---

### 5. Handling Class Imbalance

#### 🔥 Logistic Regression with Class Weights
- Used `class_weight="balanced"`
- Improved churn detection significantly:

- Accuracy: 0.73  
- Recall (Churn): 0.79  
- Precision (Churn): 0.50  

---

### 6. Model Evaluation

#### ✅ ROC-AUC Score
- Achieved **0.83**, indicating strong model performance

---

### 7. Threshold Tuning (Advanced Optimization)

- Adjusted prediction threshold from **0.5 → 0.3**
- Resulted in:

- Accuracy: 0.64  
- Recall (Churn): 0.91  
- Precision (Churn): 0.42  

👉 Trade-off:
- Higher recall (better churn detection)
- Lower precision (more false positives)

---

### 8. Feature Importance Analysis

Top drivers of churn:
- InternetService (Fiber Optic)
- Total Charges
- Streaming Services Usage
- Payment Method (Electronic Check)

---

## 📊 Key Insights
- Customers with **fiber optic internet** are more likely to churn
- Higher **charges** increase churn probability
- Customers with **short-term contracts** are at higher risk
- Usage patterns (streaming services) influence churn behavior

---

## 🏆 Business Impact
- Enables early identification of high-risk customers
- Supports targeted retention campaigns
- Reduces potential revenue loss due to churn

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

---

## 📈 Model Optimization Strategy
- Addressed class imbalance using class weighting
- Prioritized recall over accuracy
- Applied threshold tuning to maximize churn detection

---

## 💡 Key Learnings
- Accuracy is not reliable for imbalanced datasets
- Recall is critical in churn prediction problems
- Model optimization should align with business goals

---

## 🚀 Future Improvements
- Hyperparameter tuning (GridSearchCV)
- Try advanced models (XGBoost, LightGBM)
- Deploy using Streamlit or FastAPI
- Build real-time prediction pipeline

---

## 📂 Project Structure
customer_churn_project/
│
├── data/
│ └── Telco-Customer-Churn.csv
│
├── notebooks/
│ └── churn_prediction.ipynb
│
├── outputs/
│ ├── plots/
│ └── metrics.txt
│
├── src/
│
├── README.md
├── requirements.txt
└── .gitignore

---

## 👩‍💻 Author
Shivangi Sinha