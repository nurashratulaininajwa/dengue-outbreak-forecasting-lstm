# User Stories and Acceptance Criteria

Each user story below maps directly to one or more functional requirements (`FR1`–`FR5`) to ensure every user goal has verifiable acceptance criteria.

### US1: Automated Multivariate Data Preparation (Linked to FR1, FR2)
**As an** epidemiological data analyst, **I want** weekly dengue cases automatically merged and cleaned with weather and satellite NDVI data, **so that** I can prepare reliable multivariate time-series inputs.
* **Acceptance Criterion 1:** The merged dataset contains aligned columns (`week`, `state`, `new_cases`, `tavg`, `precip`, `rhum`, `ndvi`, `lst`) across all Malaysian states.
* **Acceptance Criterion 2:** Weeks with 3 or more consecutive missing NDVI values are removed, and extreme weather outliers are capped via the IQR method.

### US2: 4-Week Dengue Outbreak Forecasting (Linked to FR4)
**As a** vector control planner, **I want** to view predicted weekly dengue case counts 4 weeks ahead for each state, **so that** I can schedule fogging and larviciding before outbreaks peak.
* **Acceptance Criterion 1:** The model generates numerical weekly case predictions for target week `t` using lagged inputs up to `t-1`.
* **Acceptance Criterion 2:** Predicted outputs are inverse-scaled from Min-Max normalized values (`[0, 1]`) back to actual case counts.

### US3: Model Performance Benchmarking (Linked to FR5)
**As a** public health researcher, **I want** to compare LSTM error metrics against ARIMA and XGBoost baselines, **so that** I can verify whether deep learning improves outbreak prediction accuracy.
* **Acceptance Criterion 1:** The evaluation summary displays MAE, RMSE, and MSE side-by-side for LSTM, ARIMA, and XGBoost on the unseen test set.
* **Acceptance Criterion 2:** Walk-forward validation results are reproducible using fixed random seeds and documented hyperparameters.
