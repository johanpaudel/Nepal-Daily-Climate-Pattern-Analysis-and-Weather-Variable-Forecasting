# 🌦️ Nepal District Climate Pattern Analysis and Weather Variable Forecasting

This repository contains a comprehensive data science and machine learning pipeline to analyze historical climate trends and build forecasting models to predict daily mean temperature (`Temp_2m`) across **62 districts of Nepal**. 

Using daily weather data from **1981 to 2019**, the project spans data ingestion, memory optimization, data cleaning, exploratory visualization, time-series feature engineering, and a benchmark comparison of multiple regression, ensemble, and deep learning models.

---

## 🚀 Key Features

* **Memory Optimization:** Downcasting of raw data types and categorical conversion reducing memory footprint.
* **Robust Data Cleaning:** Imputation of missing values using district-month medians, temperature anomaly handling, and extreme outlier capping via conservative 3x IQR.
* **Exploratory Data Analysis (EDA):** Visualization of warming trends (+0.024°C/year average), monthly precipitation distributions, regional microclimates (hottest/coolest districts), and feature correlations.
* **Time-Series Feature Engineering:** Extraction of lag variables (1-day, 7-day lags), 7-day rolling statistics (mean, standard deviation), and seasonal/temporal encodings.
* **Multi-Model Evaluation:** Side-by-side performance comparison of multiple modeling approaches:
  1. **Baseline Persistence:** Naive last-value projection.
  2. **Moving Average:** 7-day rolling average benchmark.
  3. **Linear Regression:** Baseline regression with engineered features.
  4. **Random Forest:** Ensemble decision trees optimized for speed.
  5. **Gradient Boosting:** Histogram-based gradient boosting regressor (highly optimized for ~880k rows).
  6. **LSTM Deep Learning:** Sequence-to-one LSTM neural network built in Keras to model long-term temporal dependence (focused on Kathmandu).

---

## 📁 Repository Structure

```
├── climate_analysis.ipynb  # Core Jupyter Notebook containing the 10-phase pipeline
├── .gitignore               # Configured to ignore large datasets and cache files
└── README.md                # Project documentation (this file)
```

> [!NOTE]  
> The raw dataset (`dailyclimate.csv` ~116 MB) is ignored by Git to follow GitHub file size limits. You should place your dataset in the root folder before running the notebook.

---

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/johanpaudel/Nepal-Daily-Climate-Pattern-Analysis-and-Weather-Variable-Forecasting.git
   cd Nepal-Daily-Climate-Pattern-Analysis-and-Weather-Variable-Forecasting
   ```

2. **Set up a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
   ```

4. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook climate_analysis.ipynb
   ```

---

## 📊 Pipeline Phases

* **Phase 1:** Project Objective and Problem Statement
* **Phase 2:** Dataset Loading and Memory Optimization
* **Phase 3:** Advanced Data Cleaning & Imputation
* **Phase 4:** Exploratory Data Analysis & Visualizations
* **Phase 5:** Time-Series Feature Engineering (Lags, Rolling Means)
* **Phase 6:** Baseline, Moving Average, and Linear Regression Modeling
* **Phase 7:** Random Forest & Gradient Boosting Ensembles
* **Phase 8:** Deep Learning LSTM Model (Keras)
* **Phase 9:** Model Comparison & Evaluation (MAE, RMSE, $R^2$)
* **Phase 10:** Interpretation & Future Recommendations

---

## 💡 Key Findings & Next Steps

1. **Top Predictors:** Historical lag temperatures (previous day and previous week), specific humidity, atmospheric pressure, and the calendar day of the year represent the strongest indicators for next-day temperatures.
2. **Model Performance:** Gradient Boosting and LSTM show the lowest error (MAE, RMSE) and highest $R^2$ scores, significantly outperforming persistence and moving average benchmarks.
3. **Future Recommendations:** 
   * Transition from localized predictions to spatial-temporal models using **Graph Neural Networks (GNNs)** to model weather dynamics between neighboring districts.
   * Test advanced time-series transformers like **PatchTST** or **Informer** for long-horizon (e.g., 30-day ahead) forecasting.
