# Indian-Rainfall-And-Weather-Prediction
Indian Rainfall And Weather Prediction Using Time Series Analysis

## Project Overview

This project focuses on analyzing historical Indian rainfall data and predicting future rainfall using Time Series Analysis and Forecasting techniques.

The project uses historical weather observations from different weather stations across India. It explores rainfall trends, seasonal patterns and stationarity before developing two forecasting models: **ARIMA** and **SARIMA**.

The performance of both models is compared using evaluation metrics to identify which model provides better predictions on historical test data. Finally, the models are used to forecast monthly rainfall for the next **24 months (2 years)**.

## Objectives

- Analyze historical Indian rainfall and weather data.
- Understand rainfall trends and seasonal patterns.
- Identify and handle missing values (NULL values).
- Perform time-series data preprocessing.
- Visualize rainfall patterns over time.
- Perform additive and multiplicative decomposition.
- Check stationarity using ADF and KPSS tests.
- Apply differencing to make the series stationary when required.
- Build ARIMA and SARIMA forecasting models.
- Compare model performance using MAE, MSE and RMSE.
- Predict monthly rainfall for the next two years.

## Dataset Description

**Dataset:** Indian Rainfall and Weather Dataset  
**Source:** Kaggle  
**File:** `india_weather_rainfall_data.xlsx`

The dataset contains approximately **970,340 records and 15 columns**.

### Dataset Features

| Column | Description |
|---|---|
| date_of_record | Date of weather observation |
| month | Month of observation |
| season | Season of observation |
| station_name | Weather station name |
| state | Indian state |
| district | District name |
| avg_temp | Average temperature |
| min_temp | Minimum temperature |
| max_temp | Maximum temperature |
| wind_speed | Wind speed |
| air_pressure | Air pressure |
| elevation | Elevation |
| latitude | Latitude |
| longitude | Longitude |
| rainfall | Recorded rainfall |

### Selected Approach

This project focuses on **All India average-station rainfall prediction**.

The date and rainfall columns are used to create a monthly time series. Daily rainfall observations are averaged across available stations and then aggregated into monthly values.

This represents a station-averaged rainfall indicator, not the total rainfall volume across India.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Openpyxl

## Project Workflow

### 1. Data Loading and Understanding
- Load the Kaggle Excel dataset.
- Explore the first few records.
- Understand dataset dimensions and data types.
- Generate descriptive statistics.

### 2. Data Cleaning and Preprocessing
- Check missing values.
- Handle NULL values appropriately.
- Convert the date column into datetime format.
- Sort observations chronologically.
- Select the required rainfall columns.

### 3. Time-Series Data Preparation
- Group rainfall observations by date.
- Calculate the average rainfall across available stations.
- Aggregate daily values into monthly rainfall data.

### 4. Data Visualization
- Plot monthly rainfall.
- Identify trends and fluctuations.
- Observe seasonal rainfall patterns.

### 5. Time-Series Decomposition

**Additive Model**

The additive model represents time-series data as:

`Y = T + S + I`

It is suitable when seasonal variations remain approximately constant.

**Multiplicative Model**

The multiplicative model represents time-series data as:

`Y = T × S × I`

It is suitable when seasonal variations change proportionally with the overall data level.

Both models are examined to understand the rainfall pattern.

### 6. Stationarity Testing

Two statistical tests are used:

- **ADF (Augmented Dickey-Fuller) Test**
- **KPSS (Kwiatkowski-Phillips-Schmidt-Shin) Test**

The significance level is set to 0.05.

These tests help determine whether the time series is stationary.

### 7. Differencing

Differencing is applied when required to make the time series stationary.

- First-order differencing
- Seasonal differencing (12 months)

### 8. ARIMA Model

ARIMA stands for AutoRegressive Integrated Moving Average.

It is represented as:

`ARIMA(p, d, q)`

The project starts with:

`ARIMA(1, 1, 1)`

This model captures non-seasonal time-series patterns.

### 9. SARIMA Model

SARIMA stands for Seasonal AutoRegressive Integrated Moving Average.

It is represented as:

`SARIMA(p, d, q)(P, D, Q, s)`

The project starts with:

`SARIMA(1, 1, 1)(1, 1, 1, 12)`

The seasonal period of 12 represents annual seasonality in monthly rainfall data.

### 10. Model Evaluation and Comparison

Both models are evaluated using:

- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error

The models are compared using the same training and testing periods. Lower error values generally indicate better prediction performance.

### 11. Future Rainfall Prediction

After model evaluation, the models are fitted again using the available historical data.

The project generates monthly rainfall forecasts for the next 24 months (2 years).

The predicted values are visualized along with historical rainfall data.

## Model Comparison

| Model | Purpose |
|---|---|
| ARIMA | Forecasts non-seasonal time-series patterns |
| SARIMA | Forecasts time-series patterns with seasonality |

The final model is selected based on the actual evaluation results, particularly MAE and RMSE.

*Note: Actual model scores and the best-performing model will be added after running the notebook.*

## Project Structure

```text
Indian-Rainfall-Weather-Prediction/
│
├── india_weather_rainfall_data.xlsx
│
├── Indian_Rainfall_Weather_Prediction.ipynb
│
├── Indian_Rainfall_Forecast.csv
│
├── README.md
│
└── requirements.txt
```



## Requirements

The project requires the following Python libraries:

```text
pandas
numpy
matplotlib
seaborn
statsmodels
scikit-learn
openpyxl
jupyter
```

## Expected Output

- Historical monthly rainfall visualization.
- Additive and multiplicative decomposition plots.
- ADF and KPSS stationarity test results.
- First-order and seasonal differencing visualizations.
- ARIMA model summary and predictions.
- SARIMA model summary and predictions.
- Model evaluation comparison table.
- Actual vs predicted rainfall visualization.
- Future monthly rainfall forecast for 24 months.
- CSV file containing forecast results.

## Applications

This project demonstrates how time-series forecasting can support:

- Rainfall trend analysis.
- Seasonal rainfall pattern analysis.
- Historical weather data analysis.
- Future rainfall estimation.
- Weather-related research and planning.

## Limitations

- The current forecasting approach uses historical rainfall values as its input.
- Temperature, wind speed and air pressure are not directly used as predictive variables.
- Forecast accuracy depends on historical data quality and model assumptions.
- Predictions are estimates and are not guaranteed actual rainfall measurements.
- Missing station observations and changing station coverage may affect the rainfall indicator.

## Future Improvements

- Include temperature, wind speed and air pressure as additional predictive variables.
- Experiment with SARIMAX and other forecasting techniques.
- Tune model parameters to improve forecasting performance.
- Compare additional time-series models.
- Develop an interactive rainfall prediction dashboard.

## Conclusion

The Indian Rainfall and Weather Prediction project demonstrates the use of time-series analysis and forecasting techniques on historical Indian weather data.

By applying data preprocessing, time-series decomposition, stationarity testing, ARIMA and SARIMA models, the project studies historical rainfall patterns and estimates monthly rainfall for the next two years.

The comparison of forecasting models helps identify which approach performs better on the historical test dataset.

---

**Project Type:** Data Science | Time Series Forecasting  
**Language:** Python  
**Models:** ARIMA and SARIMA  
**Dataset Source:** Kaggle

**Author:** Baipalli Janvi
