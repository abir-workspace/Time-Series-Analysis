# Air Passenger Forecast App

A Streamlit app that forecasts monthly Air Passengers data with a SARIMA(0,1,1)(0,1,1,12) model fitted on log values. It includes the 1949-1960 sample dataset, accepts compatible CSV uploads, and lets you download forecasts.

## Model comparison

MAPE (%), lower is better. Each year is forecast 12 months ahead using only earlier data.

| Model | 1960 | Average, 1956–1960 |
|---|---|---|
| SARIMA | 2.90 | 4.13 |
| ARIMA(2,1,2) | 8.22 | 9.58 |
| Seasonal naive | 9.99 | 9.68 |
| Simple exponential smoothing | 14.25 | 15.11 |
| 3-period moving average (recursive) | 16.11 | 17.38 |

SARIMA does not win every year (seasonal naive is better in 1958). Its specification is well known from studies of this dataset, so these results may be somewhat optimistic.

## Run locally on Windows

Open PowerShell in this folder and run:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run app.py
```

Streamlit prints the local app URL, usually http://localhost:8501.

## CSV format

Uploaded files need these columns:

```csv
Month,Passengers
1949-01,112
1949-02,118
```

Use one observation per month with no missing months, and at least 36 observations. Passenger values must be positive and are shown as thousands.

## Run the notebook

```powershell
python -m pip install -r requirements-notebook.txt
jupyter notebook Time_Series_Assignment.ipynb
```

## Deploy with Streamlit Community Cloud

1. Push this folder to a GitHub repository.
2. In Streamlit Community Cloud, choose **Create app** and connect that repository.
3. Set the app file path to `app.py`.
4. Deploy. Keep `airline-passengers.csv` and `requirements.txt` in the same folder as `app.py`.
