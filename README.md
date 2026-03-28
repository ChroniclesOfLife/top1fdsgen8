# Stock Prediction Dashboard

Forecasting dashboard for stock symbols and sector groups using ARIMA/ARIMAX + optional GARCH volatility modeling.

## Competition Context

This project is part of a competition program where collaborators compete for admission to the FPT University Data Science Club in Hanoi.

## What This Project Includes

- Data ingestion script for VN100 and PostgreSQL loading
- Repository layer supporting both legacy and normalized PostgreSQL schemas
- Forecasting service with Auto-ARIMA/ARIMAX order search using AIC/BIC
- Optional Auto-GARCH volatility estimation (Gaussian or Student-t)
- Streamlit dashboard with diagnostics, confidence bands, and historical validation

## Project Structure

- app.py: Streamlit frontend and chart rendering
- backend/
  - postgres_repository.py: database access and schema compatibility
  - api_repository.py: API-based data source
  - prediction_service.py: model pipeline (ARIMA/ARIMAX/GARCH)
- model/
  - arima_model.py, arima_config.py: ARIMA utilities and defaults
- docs/
  - FULL_BACKEND_FRONTEND_GUIDE.md: full architecture walkthrough
  - THUYET_MINH_KY_THUAT_FULL.md: technical defense notes

## Quick Start

1. Install dependencies

```bash
pip install -r requirements.txt
```

2. Create local environment file (.env)

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=stock
DB_USER=postgres
DB_PASSWORD=your_password
```

3. Optional database setup

```bash
python Import_Data.py --symbols-file VN100.txt --legacy-tables
```

4. Run dashboard

```bash
streamlit run app.py
```

## Model Notes

- Auto-order search tests a compact PDQ candidate set and picks lowest AIC/BIC.
- ARIMAX uses engineered exogenous features such as return, moving average, volatility proxy, and momentum.
- GARCH models residual volatility and provides risk-aware diagnostics.
- Student-t GARCH mode is configured for heavier-tail behavior compared with Gaussian mode.

## Contribution and Scope Statement

I understand the model mathematics end-to-end and performed model optimization work, especially around ARIMA/ARIMAX order selection, GARCH behavior, and validation interpretation.

I did not originally build the database layer and full backend/frontend foundation from scratch, but I understand their structure, data flow, and integration points and can explain them clearly.

For a full system walkthrough, see docs/FULL_BACKEND_FRONTEND_GUIDE.md.
