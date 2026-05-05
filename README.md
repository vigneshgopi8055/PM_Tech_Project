# PM_Tech_Project
Weather Forecasting Model
# 🌍 Global Weather Forecasting & Climate Analysis

## 📌 Project Overview

This project analyzes a global weather dataset to uncover patterns, build forecasting models, and generate insights into climate trends and environmental factors. It demonstrates end-to-end data science skills including data preprocessing, exploratory data analysis (EDA), machine learning, and time series forecasting.

The objective is to predict future weather trends (temperature) and analyze relationships between weather conditions and air quality indicators.

---

## 🎯 Objectives

* Perform data cleaning and preprocessing on a real-world dataset
* Conduct exploratory data analysis to identify trends and patterns
* Build and evaluate machine learning models for temperature prediction
* Perform time series forecasting using historical weather data
* Analyze environmental factors such as air quality and climate variations
* Visualize global weather patterns using geospatial analysis

---

## 📂 Dataset

* Source: Kaggle – Global Weather Repository
* Contains 40+ features including temperature, humidity, wind, air quality, and timestamps
* Covers multiple countries and cities worldwide

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn, Plotly
* Scikit-learn
* Statsmodels (ARIMA)

---

## 🔄 Project Workflow

### 1. Data Preprocessing

* Removed redundant columns (duplicate units like Fahrenheit, mph, etc.)
* Converted `last_updated` to datetime format
* Created time-based features (hour, day, month, year)
* Engineered new features like temperature difference and day/night indicator

---

### 2. Exploratory Data Analysis (EDA)

* Analyzed temperature distribution and trends across countries
* Generated correlation heatmaps to identify relationships
* Explored precipitation and humidity patterns
* Studied air quality impact on weather conditions

---

### 3. Feature Engineering

* Created derived features:

  * `temp_diff` = temperature - feels_like temperature
  * `is_day` = day/night classification
* Selected key features for modeling

---

### 4. Machine Learning Models

#### 🔹 Linear Regression (Baseline)

* Simple model for initial benchmarking

#### 🔹 Random Forest Regressor

* Captures non-linear relationships
* Provided better performance compared to linear models

---

### 5. Model Evaluation

* Evaluation Metrics:

  * RMSE (Root Mean Squared Error)
  * R² Score

* Random Forest achieved better predictive accuracy due to handling complex feature interactions

---

### 6. Time Series Forecasting

* Resampled data into daily averages
* Applied ARIMA model for forecasting future temperature
* Visualized predicted vs actual trends

---

### 7. Advanced Analysis

#### 🔍 Anomaly Detection

* Used Z-score method to identify extreme weather conditions

#### 🌫 Air Quality Analysis

* Studied correlation between temperature and pollutants (PM2.5, CO, NO₂)

#### 🌍 Spatial Analysis

* Visualized global weather patterns using geographic plots

#### 📊 Feature Importance

* Identified key factors influencing temperature prediction

---

## 📈 Key Insights

* Temperature is strongly influenced by humidity and atmospheric pressure
* Random Forest outperformed Linear Regression due to non-linear data patterns
* Air quality indicators show moderate correlation with temperature changes
* Seasonal and temporal patterns are visible in time series analysis
* Detected anomalies indicate potential extreme weather events

---

## 📊 Visualizations

* Temperature distribution plots
* Correlation heatmaps
* Forecasting graphs
* Global geospatial maps

---

## 🚀 PM Accelerator Mission

This project aligns with the mission of PM Accelerator by applying data-driven approaches to solve real-world problems and delivering impactful insights through analytics and machine learning.

---

## 📁 Project Structure

```
weather-forecast-project/
│── data/
│── notebooks/
│── src/
│── images/
│── report/
│── README.md
│── requirements.txt
```

---

## ▶️ How to Run the Project

1. Clone the repository

```
git clone https://github.com/your-username/weather-forecast-project.git
```

2. Install dependencies

```
pip install -r requirements.txt
```

3. Run the notebook or script

```
jupyter notebook
```

---

## 📌 Future Improvements

* Implement advanced models like XGBoost and Prophet
* Improve forecasting accuracy with hyperparameter tuning
* Build an interactive dashboard using Streamlit or Power BI
* Perform deeper climate change analysis across regions

---

## 👤 Author

**Jaya Vignesh Gopi**
Aspiring Data Analyst | AI & Data Science Enthusiast

---

## ⭐ Acknowledgements

* Kaggle for providing the dataset
* Open-source libraries for enabling analysis

---

## 📬 Contact

Feel free to connect for collaboration or opportunities!
