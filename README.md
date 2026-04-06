
#  Time Series Price Forecasting

##  Overview

This project focuses on forecasting average monthly prices for the next 12 months using historical data. The solution applies time series analysis techniques to support data-driven business decisions.

---

##  Problem Statement

The objective is to:

* Analyze historical price trends
* Build a forecasting model
* Predict future monthly prices

---

##  Dataset

* Format: CSV
* Features:

  * `date` – Monthly timestamp
  * `avg_monthly_price` – Target variable

---

##  Project Workflow

### 1. Data Cleaning

* Converted date column to datetime
* Sorted data chronologically
* Checked for missing values
* Retained natural outliers

---

### 2. Exploratory Data Analysis (EDA)

* Trend analysis using line plots
* Distribution analysis
* Rolling mean for trend visualization
* Seasonality check
* Outlier detection

---

### 3. Feature Engineering

* Extracted year and month from date
* Created rolling mean feature

---

### 4. Model Building

####  Prophet Model (Primary)

* Captures trend and seasonality
* Minimal preprocessing required
* Fine-tuned using key parameters

####  SARIMA Model (Comparison)

* Captures temporal dependencies
* Used for performance comparison

---

### 5. Model Evaluation

Evaluation metrics:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)

 Observation:

* SARIMA → lower error but overestimates
* Prophet → more stable and realistic predictions

Final Model: **Tuned Prophet**

---

##  Results

* Forecasted next 12 months of prices
* Captured trend effectively
* Provided stable predictions

---

##  Tech Stack

* Python
* Pandas, NumPy
* Matplotlib
* Prophet
* SARIMA (statsmodels)

---

##  Conclusion

This project demonstrates a complete time series forecasting pipeline, from data preprocessing to model building and evaluation. The final model provides reliable predictions that can support business decision-making.

---

##  Author

**Spurthi Pattanashetti**
 [spurthimp06@gmail.com](mailto:spurthimp06@gmail.com)
 Bengaluru, India

---
