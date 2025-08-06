This project analyzes and forecasts household electricity consumption using time series techniques. It processes raw consumption data, handles missing values, resamples into different granularities, and applies multiple forecasting models to predict future electricity usage.

The main models implemented are:

ARIMA (AutoRegressive Integrated Moving Average)

SARIMA (Seasonal ARIMA)

Facebook Prophet

XGBoost Regressor

The goal is to compare their forecasting performance using metrics like RMSE and MAE.

📂 Dataset
Source: household_power_consumption.txt

Key features:

Global_active_power (target variable)

Time-indexed readings in minutes

Preprocessing:

Missing values handled via forward fill

Converted to numeric values

Resampled to hourly and 3-hour averages for efficiency

⚙️ Workflow
Data Loading & Cleaning

Load dataset from text file (; separated)

Combine Date and Time into a Datetime column

Handle missing values and convert to numeric

Resampling

Create hourly (1H) and 3-hour (3H) average datasets

Focus on the last 6 months for faster computation

Train-Test Split

Last 30 days reserved as test set

Remaining data used for model training

Modeling

ARIMA for short-term linear dependencies

SARIMA to capture daily seasonality (8 periods = 24/3 hours)

Prophet for automated seasonality/trend detection

XGBoost Regressor for machine learning–based forecasting

Evaluation

Forecast plotted against test data

RMSE & MAE calculated for each model

📦 Requirements
Make sure to install the dependencies before running the notebook:

bash
Copy
Edit
pip install pandas numpy matplotlib scikit-learn statsmodels prophet xgboost
▶️ How to Run
Clone or download this repository.

Place household_power_consumption.txt in the same directory as TSA_3.ipynb.

Open the notebook in Jupyter or Google Colab.

Run all cells sequentially.

📈 Results
Visualizations:

Time series plot of Global_active_power over time

Forecast vs actual comparison for each model

Model Performance:

ARIMA, SARIMA, Prophet, and XGBoost evaluated on RMSE & MAE
