# Blower Energy Consumption Forecasting using LSTM with Time & Holiday Features

## Overview
This project forecasts **blower energy consumption** using historical data and an LSTM (Long Short-Term Memory) neural network. The model leverages **time-based features, weekends, and India-specific holidays** to improve prediction accuracy. Multi-step autoregressive forecasting predicts future consumption over multiple timesteps.

---

## Features

- **Time Features:** Hour of day, day of week, month
- **Weekend Indicator:** Binary feature indicating Saturday/Sunday
- **Holiday Indicator:** Binary feature for India-specific holidays (2022)
- **Target Variable:** Blower energy usage (kWh)

---

## Data

- **Source:** CSV files containing blower energy consumption data
- **Columns:**
  - `TxnDate` – Transaction date
  - `TxnTime` – Transaction time
  - `Consumption` – Energy usage (kWh)
- **Files Used:**
  - `KwhConsumptionBlower78_1.csv` (1st–20th Jan)
  - `KwhConsumptionBlower78_2.csv` (21st–31st Jan)
  - `KwhConsumptionBlower78_3.csv` (1st–28th Feb)

---

## Preprocessing

1. Merge multiple CSVs into a single DataFrame.
2. Combine `TxnDate` and `TxnTime` into a `Datetime` column.
3. Sort chronologically and reset index.
4. Create additional features: `Hour`, `DayOfWeek`, `Month`, `IsWeekend`, `IsHoliday`.
5. Scale features using `MinMaxScaler`.

---

## Model

- **Architecture:** 
  - LSTM layer with 64 units (return sequences)
  - Dropout 20%
  - LSTM layer with 32 units
  - Dropout 20%
  - Dense layer with 1 output
- **Loss Function:** Mean Squared Error (MSE)
- **Optimizer:** Adam
- **Early Stopping:** Monitors validation loss with patience of 10 epochs

---

## Forecasting

- Uses **past 24 timesteps** to predict the next timestep.
- **Multi-step autoregressive forecasting**:
  - Predicts future timesteps recursively for multiple days.
  - Example: 2 days ahead at 15-minute intervals → 192 timesteps.
- Predictions are rescaled back to **original kWh values**.

---

## Visualization

- **Historical vs Predicted Consumption:** Line plot comparing actual vs predicted usage.
- **Future Forecast:** Line plot showing predicted usage for next 2 days.
- **Training & Validation Loss:** Epoch-wise plot with best epoch highlighted.

---
