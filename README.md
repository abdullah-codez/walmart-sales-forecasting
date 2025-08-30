# **🛒 Walmart Sales Forecasting**

This project focuses on **time-series regression modeling** to predict Walmart’s weekly sales using historical data. The dataset includes store-level information, macroeconomic indicators, markdown events, and holiday effects.

## **📌 Project Overview**

The main goal was to build an accurate forecasting model for **Weekly\_Sales** using various feature engineering techniques and machine learning models.

Key steps included:

* **Data Cleaning & Preprocessing**

  * Handled missing values

  * Converted `Date` column into meaningful features (e.g., `Week_of_Year, Month, Year`)

  * Checked monotonicity of numeric features

  * Created train-test split based on a **time cutoff** (`2011-12-31`)

* **Feature Engineering**

  * Lagged & rolling mean and Std features for sales trends (`Rolling_Mean_12, Rolling_Std_12`)

  * Categorical treatment of `Store` (tested target encoding vs. integer labels)

* **Modeling**

  * Implemented and compared:

    * **Random Forest Regressor**

    * **XGBoost Regressor**

  * Evaluated using **MAE, RMSE, R², MAPE and RMAPE**

## **📊 Results**

### **Random Forest (RF)**

* MAE: $55,570.84

* RMSE: $78,798.78

* R² Score: 0.9784

### **XGBoost (XGB)**

* MAE: $48,325.68

* RMSE: $70,893.78

* R² Score: 0.9825

✅ XGBoost outperformed Random Forest with lower error and higher R².

## 

## 

## 

## **🚀 How to Run**

Clone the repository:

 `git clone https://github.com/<your-username>/walmart-sales-forecast.git`  
`cd walmart-sales-forecast`

1. Install dependencies:

    `pip install -r requirements.txt`  
     
2. Run the Jupyter notebook:

    `jupyter notebook Walmart_Sales_Forecasting.ipynb`

## **🔮 Future Improvements**

* Hyperparameter tuning with Optuna / GridSearch

* Try advanced boosting models (LightGBM, CatBoost)

* Add external data sources (weather, promotions)

* Deploy model via Flask / Streamlit

---

⚡ **Author:** Muhammad Abdullah Iftikhar  
 📧 abdullahiftikhar.dev@gmail.com | 🌐 LinkedIn : https://www.linkedin.com/in/muhammad-abdullah-iftikhar-543478361/