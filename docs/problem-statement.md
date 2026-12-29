# Problem Formulation

## Problem Statement
Malaysian public health authorities and communities face endemic dengue outbreaks that strain healthcare services and cost an estimated RM196 million annually (RM7.14 per person). Current forecasting approaches that rely on classical statistical analysis and manual monitoring fail to model the complex, non-linear lag relationships between dengue transmission and environmental factors like temperature, rainfall, humidity, and vegetation. Because dengue outbreaks fluctuate rapidly with changing weather patterns, the inability to predict weekly case counts limits the effectiveness of vector control operations.

## Evidence & Context
Dengue has been endemic in Malaysia since the early 1970s, with transmission strongly linked to *Aedes aegypti* breeding cycles driven by warm temperatures, rainfall, relative humidity above 60%, and vegetation density (NDVI). Classical linear models such as ARIMA struggle to capture these multivariate, non-linear dynamics across weekly epidemiological timelines. Weekly confirmed case counts reported through Malaysia's Ministry of Health (`iDengue`) surveillance portal provide the historical epidemiological baseline for modeling state-level outbreak trends.

## Users and Stakeholders
* **Primary Users:** Public health officers, vector control planners (Ministry of Health Malaysia), and epidemiological data analysts.
* **Secondary Stakeholders:** Hospital resource managers, local municipal councils, and public health researchers.

## Project Scope
* **In Scope:**
  * Weekly state-level dengue case forecasting in Malaysia with a 4-week lead time.
  * Historical datasets spanning 2020–2024 (~260 weeks) combining iDengue confirmed cases with Kaggle weather (temperature, rainfall, humidity) and satellite environmental variables (NDVI, Land Surface Temperature).
  * Data preprocessing, time-lag feature engineering (4–8 weeks), and Multivariate LSTM model specification in Python (TensorFlow/Keras).
* **Out of Scope:**
  * Real-time live surveillance sensor ingestion.
  * Human mobility tracking, hospital bed capacity modeling, and socioeconomic policy simulations.
