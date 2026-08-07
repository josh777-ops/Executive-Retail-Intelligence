# 📈 Time Series Forecasting of S&P 500 Stock Prices using ARIMA

## 📌 Project Overview

This project demonstrates the fundamentals of **time series analysis and forecasting** by predicting future **S&P 500 closing prices** using the **Autoregressive Integrated Moving Average (ARIMA)** model.

The objective is to introduce the complete time series forecasting workflow, including data preparation, visualization, stationarity testing, model building, forecasting, and performance evaluation.

This project was completed as part of a data science learning portfolio to develop practical skills in forecasting financial time series.

---

## 📊 Dataset

The dataset contains historical **S&P 500 stock market data**, including:

- Date
- Open
- High
- Low
- Close
- Adjusted Close
- Volume

For forecasting, the **Close** price was selected as the target variable.

---

## 🎯 Objectives

- Perform exploratory analysis on time series data.
- Prepare and clean historical stock market data.
- Visualize long-term market trends.
- Test the stationarity of the time series.
- Build an ARIMA forecasting model.
- Forecast future stock prices.
- Evaluate forecast accuracy using error metrics.
- Compare predicted values with actual market prices.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

```
Time-Series-Forecasting/
│
├── SP500.csv
├── Time_Series_Forecasting_Challenge_Final.ipynb
├── README.md
└── images/
    ├── closing_prices.png
    └── forecast.png
```

---

## 📈 Workflow

### 1. Data Loading

- Imported the historical S&P 500 dataset.
- Converted the Date column into a datetime format.
- Set the Date column as the index for time series analysis.

---

### 2. Data Exploration

Performed:

- Dataset inspection
- Summary statistics
- Missing value checks

---

### 3. Time Series Visualization

The closing prices were plotted to observe:

- Overall market trend
- Long-term growth
- Market volatility
- Price fluctuations over time

---

### 4. Stationarity Testing

An **Augmented Dickey-Fuller (ADF) Test** was performed to determine whether the series was stationary.

Stationarity is an important assumption when applying ARIMA models.

---

### 5. Model Development

The dataset was divided into:

- Training data
- Testing data (last 30 observations)

An **ARIMA(5,1,0)** model was trained using the historical closing prices.

---

### 6. Forecasting

The trained model generated forecasts for the final 30 trading days.

The forecast was compared with the actual market prices.

---

### 7. Model Evaluation

Forecast accuracy was measured using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

These metrics quantify how closely the model predictions matched the observed prices.

---

## 📉 Results

The ARIMA model successfully captured the overall trend of the S&P 500 closing prices.

While the model follows the general direction of the market, it is less effective at predicting sudden market movements, which is expected for a basic ARIMA implementation.

The project demonstrates the complete workflow required for introductory time series forecasting.

---

## 📷 Example Visualizations

The notebook includes:

- Historical Closing Price Trend
- Forecast vs Actual Closing Prices

---

## 🚀 Future Improvements

Potential enhancements include:

- Hyperparameter tuning using AIC/BIC
- Automatic ARIMA selection (`auto_arima`)
- Seasonal ARIMA (SARIMA)
- Facebook Prophet forecasting
- LSTM Neural Networks
- Confidence interval forecasting
- Residual diagnostics
- Cross-validation for time series

---

## 💡 Key Skills Demonstrated

- Time Series Analysis
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Stationarity Testing
- ARIMA Forecasting
- Model Evaluation
- Python for Data Science
- Financial Data Analysis

---

## 📚 What I Learned

Through this project I learned how to:

- Prepare financial time series data for analysis.
- Understand the importance of stationarity in forecasting.
- Build and train an ARIMA forecasting model.
- Evaluate prediction accuracy using statistical metrics.
- Interpret stock market trends through visualization.
- Apply a structured workflow for time series forecasting projects.

---

## 📄 License

This project is intended for educational and portfolio purposes.

---

## 👤 Author

**Joshua Kotze**

Aspiring Data Scientist | AI Developer | Machine Learning Enthusiast

**LinkedIn:** https://www.linkedin.com/in/joshua-kotze-sa/




