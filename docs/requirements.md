# Part B: Requirements

These functional and non-functional requirements define the end-to-end data ingestion, preprocessing, Multivariate LSTM modeling, and evaluation pipeline for weekly dengue outbreak forecasting in Malaysia.

## B1. Functional Requirements (FRs)

| ID | Requirement | Testability Criterion |
| :--- | :--- | :--- |
| **FR1** | The system shall ingest and align weekly iDengue confirmed case records with weather (temperature, rainfall, humidity) and environmental (NDVI, LST) datasets by ISO week and Malaysian state. | Load the sample 2020–2024 CSV files and confirm all rows align with zero mismatched state or ISO week keys. |
| **FR2** | The system shall interpolate missing weather values, impute missing NDVI values from 8-day composites, and cap weather outliers using the Interquartile Range (IQR) method. | Run the preprocessing script on raw data with missing entries and confirm no null values or extreme IQR outliers remain. |
| **FR3** | The system shall generate lagged features (4 to 8 weeks), 4-week rolling statistics, and cyclical sine/cosine calendar encodings without introducing future data leakage. | Inspect the generated sliding-window arrays and confirm inputs use weeks `t-4` to `t-1` to predict target week `t`. |
| **FR4** | The system shall train a Multivariate LSTM neural network to forecast weekly state-level dengue case counts with a 4-week forecast horizon. | Execute model training on the 70% training split and confirm the model outputs weekly case predictions for unseen test weeks. |
| **FR5** | The system shall evaluate and compare forecast accuracy against baseline models (ARIMA and XGBoost) using MAE, RMSE, and MSE metrics. | Run the evaluation script on the 15% test split and confirm side-by-side MAE, RMSE, and MSE values are generated. |

## B2. Non-Functional Requirements (NFRs)

| ID | Category | Requirement | Target Metric |
| :--- | :--- | :--- | :--- |
| **NFR1** | **Performance** | The trained Multivariate LSTM model shall generate weekly dengue forecasts for all Malaysian states rapidly during inference. | Execution time <= 5 seconds per inference batch |
| **NFR2** | **Accuracy** | The Multivariate LSTM model shall achieve lower prediction error than the classical linear baseline on unseen test data. | RMSE >= 15% lower than ARIMA on the 15% test set |
| **NFR3** | **Data Integrity** | The preprocessing and scaling pipeline shall enforce strict chronological separation between training, validation, and testing splits. | 0% future data leakage across 70% / 15% / 15% splits |
