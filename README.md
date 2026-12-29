# 🌎 VayuTrace

### Air Quality Analysis & AQI Estimation Across Indian Cities

An end-to-end Data Science and Machine Learning project exploring air pollution patterns across Indian cities and estimating the Air Quality Index (AQI) using pollutant measurements, temporal features, and supervised regression models.

## 📌 Project Overview

VayuTrace is an end-to-end Data Science and Machine Learning project focused on analyzing air quality patterns across Indian cities and estimating the Air Quality Index (AQI).

The project combines exploratory data analysis, feature engineering, and regression models to study pollution trends and estimate AQI using pollutant concentrations and temporal features.

## 🎯 Project Objectives

- Analyze air quality and pollution trends across Indian cities.
- Explore pollutant distributions, correlations, and seasonal patterns.
- Perform data cleaning, missing value treatment, and feature engineering.
- Develop and compare regression models for AQI estimation.
- Apply time-series cross-validation and hyperparameter tuning.
- Evaluate models using MAE, RMSE, and R².
- Interpret model performance and identify key AQI influencing factors.

## 📦 Dataset

The project uses the [Air Quality Data in India (2015–2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) dataset, specifically `city_day.csv`, comprising **29,531 daily records** across multiple Indian cities and containing pollutant concentrations, temporal attributes, and AQI measurements.

- **Features:** 16 columns
- **Target Variable:** AQI (Air Quality Index)

## 🔄 Project Workflow

1. **Data Loading & Inspection** — Load the dataset and examine its structure.
2. **Data Cleaning** — Handle missing values, outliers, and invalid measurements.
3. **Exploratory Data Analysis (EDA)** — Analyze pollutant distributions, correlations, and temporal trends.
4. **Feature Engineering** — Extract temporal features and encode categorical variables.
5. **Model Development** — Train and compare multiple regression models.
6. **Model Validation & Tuning** — Apply time-series cross-validation and hyperparameter optimization.
7. **Model Evaluation** — Assess performance using MAE, RMSE, and R².
8. **Interpretation** — Analyze feature importance and model predictions.

## 🤖 Model Development & Evaluation

- **Models:** Linear, Ridge, Decision Tree, Random Forest, and Gradient Boosting Regressors.
- **Validation:** Chronological train-test split and Time Series Cross-Validation.
- **Hyperparameter Tuning:** RandomizedSearchCV for Random Forest and Gradient Boosting.
- **Evaluation Metrics:** MAE, RMSE, and R².
- **Model Interpretation:** Permutation Feature Importance.
- **Final Model:** Tuned Random Forest Regressor.

## 📈 Results & Performance

Models were evaluated using MAE, RMSE, and R² on the test set.

| Model                   |  Test MAE | Test RMSE |   Test R² |
| ----------------------- | --------: | --------: | --------: |
| **Tuned Random Forest** | **14.34** | **20.83** | **0.917** |
| Tuned Gradient Boosting |     15.10 |     21.47 |     0.912 |
| Ridge                   |     19.96 |     27.41 |     0.857 |
| Median Baseline         |     53.59 |     72.61 |    -0.005 |

### Key Results

- **Best Model:** Tuned Random Forest Regressor.
- Achieved exact AQI category classification on approximately **80%** of test days.
- **99.9%** of predictions fell within one AQI category of the actual value.

## 📊 Visualizations

### Exploratory Data Analysis

**AQI Distribution**

![AQI Distribution](reports/figures/aqi_distribution.png)

**City-wise Pollution**

![City-wise Pollution](reports/figures/city_wise_pollution.png)

**AQI & PM Trends**

![AQI & PM Trends](reports/figures/aqi_pm_trends.png)

**Pollutant–AQI Correlation**

![Pollutant AQI Correlation](reports/figures/pollutant_aqi_correlation.png)

**Pollutant Distributions**

![Pollutant Distributions](reports/figures/pollutant_distributions.png)

### Model Interpretability

**Actual vs. Predicted & Residuals**

![Actual vs Predicted & Residuals](reports/figures/actual_vs_predicted_residuals.png)

**Feature Importance**

![Feature Importance](reports/figures/feature_importance.png)

<p align="center">
  📈 <a href="reports/figures/"><b>Explore the Complete Visual Analysis →</b></a>
</p>

## 📁 Project Structure

```text
VayuTrace/
├── data/
│   ├── raw/
│   │   └── city_day.csv
│   └── processed/
│       ├── city_day_features.csv
│       ├── city_day_labeled.csv
│       └── city_day_unlabeled.csv
├── notebooks/
│   ├── 01_data_loading_and_inspection.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_feature_engineering.ipynb
│   └── 04_model_building.ipynb
├── reports/
│   ├── figures/
│   └── final_predictions.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## 🛠️ Tech Stack

- **Language:** Python
- **Data Analysis:** NumPy, Pandas, SciPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Environment:** Jupyter Notebook

## 🚀 How to Run

```bash
git clone https://github.com/manasvi-patidar/air-quality-analysis-and-prediction.git
cd air-quality-analysis-and-prediction
pip install -r requirements.txt
jupyter notebook
```

## 👩‍💻 Author

**Manasvi Patidar**

- GitHub: [@manasvi-patidar](https://github.com/manasvi-patidar)

---

_Decoding Air Quality. Predicting Tomorrow._
