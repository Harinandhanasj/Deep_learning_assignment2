# Deep Learning Assignment 2: Weather Temperature Prediction Using SimpleRNN

## 1. Project Overview

This project focuses on predicting daily weather temperatures using a Simple Recurrent Neural Network (SimpleRNN), a type of deep learning model designed to work with sequential data.

The model uses the previous 7 days of weather observations to predict the next day's average temperature. It also generates a conditional temperature forecast for the next 7 days.

The project uses historical weather data and implements data preprocessing, visualization, model building, training, evaluation, and future prediction using Python and TensorFlow.

## 2. Objectives

- To understand the application of Recurrent Neural Networks (RNN) in time-series forecasting.
- To preprocess hourly weather observations into daily averages.
- To identify patterns and trends in historical weather data.
- To build and train a SimpleRNN model.
- To predict the next day's average temperature using the previous 7 days of weather data.
- To evaluate model performance using regression evaluation metrics.
- To forecast temperatures for the next 7 days.

## 3. Dataset Description

**Dataset:** Weather History Dataset (`weatherHistory.csv`)

The dataset contains historical weather observations recorded at hourly intervals.

- Original dataset rows: 96,453
- Original dataset columns: 12
- Daily observations after preprocessing: 4,019

### Features Used

| Feature | Description |
|---|---|
| Temperature (C) | Average daily temperature in Celsius |
| Humidity | Daily average humidity |
| Wind Speed (km/h) | Average daily wind speed |
| Pressure (millibars) | Average daily atmospheric pressure |

**Target Variable:** Next day's average Temperature (C).

## 4. Technologies and Libraries Used

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 5. Project Workflow

### Step 1: Data Loading
- Uploaded and loaded the weather dataset.
- Examined dataset dimensions, columns, data types, and missing values.

### Step 2: Data Preprocessing
- Converted date and time information into a proper datetime format.
- Aggregated hourly weather observations into daily averages.
- Selected four relevant weather features.
- Checked and handled missing values in the required columns.

### Step 3: Exploratory Data Analysis
- Visualized daily average temperature trends over time.
- Observed temperature patterns in the historical weather data.

### Step 4: Data Splitting and Normalization
- Divided the dataset chronologically:
  - 70% Training data
  - 15% Validation data
  - 15% Testing data
- Applied MinMaxScaler to normalize the features.
- Fitted the scaler only on training data to prevent data leakage.

### Step 5: Sequence Creation
- Used a lookback window of 7 days.
- Each input sequence contains 7 days of historical observations.
- Used the following day's temperature as the prediction target.

### Step 6: Model Building

Developed a SimpleRNN model using TensorFlow/Keras.

**Model Architecture:**
- Input Layer: 7 time steps and 4 features.
- SimpleRNN Layer: 64 units with tanh activation.
- Dropout Layer: 0.2 dropout rate.
- Dense Layer: 1 output neuron with linear activation.

### Step 7: Model Compilation and Training

- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Evaluation Metric: Mean Absolute Error (MAE)
- Maximum Epochs: 100
- Batch Size: 32
- Early Stopping and ReduceLROnPlateau callbacks were used to improve training.

### Step 8: Model Evaluation

Evaluated the model using:
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score (Coefficient of Determination)

### Step 9: Future Prediction

- Predicted the next 7 days of temperatures.
- Visualized the forecast alongside recent historical temperatures.
- Saved the trained model in Keras format.

**Note:** Future humidity, wind speed, and pressure values are held at their latest observed values during the seven-day forecast. Therefore, this is a conditional temperature forecast rather than a complete meteorological weather forecast.

## 6. Model Performance

The model achieved the following evaluation results on the test dataset:

| Evaluation Metric | Result |
|---|---:|
| RMSE | 1.9443 °C |
| MAE | 1.4765 °C |
| R² Score | 0.9471 |

These results indicate that the model captured the temperature patterns in the test data effectively.

## 7. Visualizations

The project includes the following visualizations:

1. Daily Average Temperature Over Time
2. Training Loss vs Validation Loss
3. Actual vs Predicted Daily Temperature
4. Recent Historical Temperature vs Next 7 Days Forecast

## 8. Project Structure

```text
SimpleRNN-Weather-Prediction/
│
├── DEEP LEARNING_Assignment 2
│   SimpleRNN_Weather_Prediction.ipynb
│
├── weatherHistory.csv
│
├── weather_temperature_simple_rnn.keras
│
└── README.md
```

*Note: Include the dataset and trained model in the repository only if you intend to share those files.*

## 9. How to Run the Project

1. Open the Jupyter Notebook using Google Colab.
2. Upload the `weatherHistory.csv` dataset when prompted.
3. Run the notebook cells sequentially from beginning to end.
4. Allow the model to train and evaluate its performance.
5. View the visualizations and seven-day temperature forecast.
6. Download the trained model if required.

## 10. Conclusion

This project demonstrates how Simple Recurrent Neural Networks can be applied to time-series forecasting problems.

By using the previous seven days of temperature, humidity, wind speed, and pressure observations, the model predicts the next day's average temperature.

The project provides practical experience in time-series data preprocessing, sequence generation, deep learning model development, model evaluation, and future forecasting.

---

**Project Category:** Deep Learning | Time Series Forecasting | Regression

**Model Used:** Simple Recurrent Neural Network (SimpleRNN)
