# Cairo Air Quality Forecasting & Public Health Early-Warning System

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://nha-5-152-cairo-air-quality-forecasting.streamlit.app/)

Forecasts **PM2.5** and **health-risk days** 24, 48 and 72 hours ahead for five Greater Cairo districts, using only free data sources. The forecasts are published through a public dashboard, a REST API and a Telegram alert bot, and they refresh automatically every day.

**Live dashboard:** [Cairo PM2.5 Forecast Dashboard · Streamlit](https://nha-5-152-cairo-air-quality-forecasting.streamlit.app/)

---

## Table of contents

1. [Overview](#overview)
2. [How it works](#how-it-works)
3. [Data sources](#data-sources)
4. [Models and results](#models-and-results)
5. [Alert levels](#alert-levels)
6. [Forecast file format](#forecast-file-format)
7. [Repository structure](#repository-structure)
8. [Getting started](#getting-started)
9. [Daily automation](#daily-automation)
10. [Limitations](#limitations)
11. [Roadmap](#roadmap)
12. [Documentation](#documentation)
13. [Team](#team)
14. [Data attribution](#data-attribution)

---

## Overview

Air pollution is a daily health risk in Greater Cairo, yet most residents only learn that the air is bad once they are already breathing it. This project gives them a one- to three-day warning so that people can change plans, and so that schools, clinics and city authorities can react.

For each district the system produces, every day:

- the **predicted PM2.5** concentration (µg/m³) for tomorrow, the day after and the third day;
- the **probability that the day is a health-risk day** (PM2.5 above 55.4 µg/m³, the EPA "Unhealthy" level);
- an **alert level** (`none`, `warning` or `high`) and an **AQI category** for map colours and health advice.

| District id | Area | Latitude | Longitude |
|---|---|---|---|
| `downtown` | Downtown Cairo (Tahrir Square) | 30.0444 | 31.2357 |
| `helwan` | Helwan, industrial south | 29.8490 | 31.3342 |
| `shobra` | Shobra El-Kheima, industrial north | 30.1286 | 31.2422 |
| `new_cairo` | New Cairo / 5th Settlement, eastern suburbs | 30.0074 | 31.4913 |
| `october` | 6th of October City, western desert edge | 29.9723 | 30.9458 |

## How it works

```
 Open-Meteo weather + air-quality APIs (free, no key)
                    |
                    v
   Forecast pipeline  (src/pipeline)           <-- runs every day on GitHub Actions
     - builds the 76 model features
     - runs 3 regression + 3 classification models
     - applies the alert thresholds
                    |
                    v
        forecasts.csv  +  forecast_log.csv      (one real copy, in src/pipeline)
          |       |             
          |        - - - - - - - - |
          v                        v
  Streamlit dashboard     FastAPI service + Telegram bot
     (public link)               (src/api_bot)
```

The dashboard, the API and the bot never compute anything themselves. They only read `forecasts.csv`, so the models can be improved without touching them. Every forecast is also appended to `forecast_log.csv`, which is later compared with what actually happened (`src/deployment_report/check_accuracy.py`).

## Data sources

| Source | Used for | Cost |
|---|---|---|
| [Open-Meteo](https://open-meteo.com) Air Quality API | PM2.5, PM10, NO2, SO2, CO, ozone, UV index (CAMS-based model data) | free, no key |
| Open-Meteo Weather API | Temperature, humidity, pressure, precipitation, wind speed and direction | free, no key |
| [OpenStreetMap](https://www.openstreetmap.org) (via `osmnx`) | Road density and industrial-zone features for each district (fixed table) | free |
| Copernicus Sentinel-5P (Google Earth Engine) | Satellite NO2 / O3 columns, tested during model building and **removed from production** (no accuracy gain, hardest part to automate) | free |
| [OpenAQ](https://openaq.org) | Reference station readings used to check the model-derived PM2.5 | free key |

PM2.5 is the Open-Meteo estimate multiplied by a calibration factor of **2.18** (`pm2_5_corrected`), which is the target the models predict.

## Models and results

**Targets.** `pm2_5_corrected` (regression) and `is_health_risk`, i.e. PM2.5 above 55.4 µg/m³ (classification), each at 24 h, 48 h and 72 h.

**Training data.** 5 districts × 1,086 days (September 2023 to August 2026). The most recent months are a frozen hold-out that was never used for tuning.

**Features (76).** Daily weather statistics (mean, max, min, standard deviation); wind as a vector mean with sine/cosine and downwind flags for the Helwan and Shobra industrial areas; pollutant lags (1, 2, 3, 7 days) and 3/7-day rolling means; dust and temperature-inversion proxies; calendar flags (weekend, Ramadan, Khamsin dust season, month, season); and fixed OpenStreetMap road and industry features per district. Today's PM2.5 is deliberately **not** a feature.

**Validation.** Rolling-origin time-series cross-validation with a purge gap equal to the horizon, so no future information leaks into training. Hyper-parameters were tuned with Optuna and tracked with MLflow.

| Horizon | Regression model | Cross-validated RMSE | Risk classifier | AUC |
|---|---|---|---|---|
| 24 h | XGBoost | ≈ 14.9 µg/m³ | XGBoost | 0.81 |
| 48 h | LightGBM | ≈ 17.0 µg/m³ | XGBoost | 0.72 |
| 72 h | LightGBM | ≈ 17.4 µg/m³ | XGBoost | 0.65 |

Skill drops with the horizon, as expected. The full evaluation is in `docs/WEEK4_MODEL_EVALUATION_REPORT.pdf`.

## Alert levels

The classifier output (`risk_prob`) is compared with two thresholds per horizon, stored in `src/pipeline/models_v2/alert_config.json`. They can be changed **without retraining**.

| Horizon | `warning` if risk_prob ≥ | `high` if risk_prob ≥ | Warning level: share of warnings that were real risk days | Warning level: share of risk days caught |
|---|---|---|---|---|
| 24 h | 0.362 | 0.587 | ~65 % | ~70 % |
| 48 h | 0.557 | 0.802 | ~55 % | ~65 % |
| 72 h | 0.445 | 0.863 | ~50 % | ~57 % |

`warning` means "worth watching" and accepts false alarms in order to catch more real events. `high` is set for about 75 % precision, so it fires only when a risk day is very likely. `risk_prob` is a ranking score, not a calibrated percentage.

## Forecast file format

`src/pipeline/forecasts.csv` has 15 rows (5 districts × 3 horizons) and is overwritten each day. `forecast_log.csv` has the same columns and keeps every day's forecasts.

| Column | Meaning |
|---|---|
| `station` | `downtown`, `helwan`, `new_cairo`, `october` or `shobra` |
| `issue_date` | Day the forecast was made (UTC) |
| `target_date` | Day being forecast (`issue_date` + horizon) |
| `horizon` | 1, 2 or 3 days ahead |
| `pred_pm25` | Predicted PM2.5 in µg/m³ |
| `risk_prob` | Score for "PM2.5 above 55.4 µg/m³" (0 to 1) |
| `alert_level` | `none`, `warning` or `high` |
| `aqi_category` | EPA category computed from `pred_pm25` |

## Repository structure

```
.
├── README.md
├── Dockerfile.api                  optional container recipe for the API (build from the repo root)
├── .gitignore
├── .github/workflows/
│   └── daily_forecast.yml          daily forecast run + commit of the results
├── docs/                           project proposal and weekly reports (PDF)
└── src/
    ├── pipeline/                   forecast pipeline: the heart of the system
    │   ├── forecasts.csv           today's forecasts (the one real copy)
    │   ├── forecast_log.csv        every forecast ever made
    │   ├── pipeline/               features.py, run_forecast.py, splitting.py
    │   ├── models_v2/              6 saved models, features_76.json, alert_config.json, station_static.csv
    │   ├── sample_output/          example output
    │   └── requirements.txt
    ├── dashboard/                  Streamlit dashboard (app.py)
    ├── api_bot/                    FastAPI service and Telegram bot
    │   ├── app/                    API: endpoints, forecast file reader and validator
    │   ├── bot/                    Telegram bot: commands, daily notifier, subscribers
    │   ├── scripts/                demo, sample-data and daily-check scripts
    │   ├── tests/                  178 automated tests
    │   ├── docs/                   API_REFERENCE.md and BOT_GUIDE.md
    │   ├── data/                   default demo forecast file (the bot's subscriber database is created here at run time)
    │   ├── sample_data/            sample inputs used by the tests
    │   └── sample_output/          example API responses and bot transcripts (Arabic and English)
    ├── deployment_report/          integration and monitoring
    │   ├── run_chain.py            end-to-end check: file, API, alert message, dashboard
    │   ├── check_accuracy.py       compares logged forecasts with observed PM2.5
    │   ├── DEPLOYMENT_GUIDE.md     hosting and redeploy notes
    │   └── sample_output/          latest check results
    └── model_training/             everything from Weeks 1-4 (notebooks and scripts)
        ├── Data Collecting/        Open-Meteo fetch, Sentinel-5P extraction, OpenStreetMap features
        ├── Data Cleaning/          cleaning, outlier handling, statistical tests
        ├── Data Visualization/     exploratory data analysis
        ├── Feature Engineering/    AQI classes, wind angles, spatial and time-series features, tuning set-up
        ├── Data Dashboard & Reporting/   EDA dashboard and the Week 2 analysis report
        └── Model Selection/        baselines (SARIMA, Prophet), LightGBM, XGBoost, Random Forest + SHAP,
                                    LSTM/GRU, tuning.py, splitting.py, model_cards.json, alert optimisation
```

## Getting started

Requirements: **Python 3.13** (the version used to train and save the models; the GitHub Action uses it too) and `pip`. Run every command from the folder shown. On Windows, a short-path virtual environment such as `python -m venv C:\aqenv` avoids "path too long" install errors.

### 1. Generate today's forecast

```bash
cd src/pipeline
pip install -r requirements.txt
python pipeline/run_forecast.py
```

This downloads the latest data from Open-Meteo, builds the features, runs the six models and writes `forecasts.csv` (overwritten) and `forecast_log.csv` (appended). Run it once a day; running it twice on the same day replaces that day's rows instead of duplicating them.

### 2. Dashboard

```bash
cd src/dashboard
pip install -r requirements.txt
streamlit run app.py
```

It reads `src/pipeline/forecasts.csv`. Use the sidebar to switch between 24 h, 48 h and 72 h and to choose a district, or click a marker on the map. Each district shows its predicted PM2.5, risk probability, alert level, plain-language health advice and a reliability note. The public version is at the [live dashboard link](https://nha-5-152-cairo-air-quality-forecasting.streamlit.app/).

### 3. API and Telegram bot

```bash
cd src/api_bot
pip install -r requirements.txt
cp .env.example .env          # Windows: copy .env.example .env
```

In `.env` set `FORECASTS_PATH=../pipeline/forecasts.csv` and, for the bot, `TELEGRAM_BOT_TOKEN` (create one with `@BotFather` in Telegram). **Never commit `.env`.** Then:

```bash
python run.py                 # API at http://127.0.0.1:8000 (docs at /docs); the bot starts if a token is set
```

| Endpoint | Purpose |
|---|---|
| `GET /forecast?district=helwan&horizon=1` | Forecast of one district (horizon optional) |
| `GET /alerts?level=warning` | Current alerts (`warning` or `high`) with the thresholds |
| `GET /districts` | The five districts (English and Arabic names) |
| `GET /health` | Service and data health (`ok`, `stale`, `missing`, `invalid`) |

Bot commands: `/subscribe`, `/unsubscribe`, `/status`, `/forecast <district>`, `/districts`, `/lang`, `/help`. The bot works in Arabic and English and sends one daily message after 08:00 Cairo time to subscribers whose alert level was reached. Run only **one** copy of the bot per token. Details are in `src/api_bot/docs/API_REFERENCE.md` and `BOT_GUIDE.md`.

### 4. Tests and checks

```bash
cd src/api_bot
pip install -r requirements-dev.txt
python -m pytest                                  # 178 tests

# from the repository root
python src/deployment_report/run_chain.py --skip-pipeline   # end-to-end check of file, API, alert and dashboard
python src/deployment_report/check_accuracy.py              # compare past forecasts with observed PM2.5
```

`check_accuracy.py` reports MAE, RMSE and bias by horizon and district, plus whether each alert was a hit, a miss or a false alarm. It is only meaningful once the log covers several weeks.

## Daily automation

`.github/workflows/daily_forecast.yml` installs the pipeline, runs it, and commits the new `forecasts.csv` and `forecast_log.csv` back to the repository. It is scheduled for 01:00 UTC and can also be started by hand from the repository's **Actions** tab (**Run workflow**), which is a good idea shortly before a demo. GitHub often delays scheduled runs by several hours, so the new forecast usually appears in the late morning, Cairo time. The dashboard picks up the new file after the commit.

## Limitations

- **48 h and 72 h alerts miss many high-pollution days**, especially in spring (dust season) and summer. The warning level catches only about 57 % to 65 % of risk days at those horizons, and the dashboard and bot say so.
- **PM2.5 is model-based**, from the Open-Meteo / CAMS global model (roughly 45 km grid) with a fixed calibration factor, not from a dense ground-station network.
- **Predictions are smoothed toward typical values**, so sudden clean-air or smog days are under- or over-estimated. Early live checks confirm larger errors at 72 h.
- **Training weather came from the archive, live weather from the forecast service**, so small differences are expected. Extreme-value cleaning used in training is not repeated in production.
- The API and the Telegram bot are run locally for the demo. Free hosting either sleeps when idle (which stops a polling bot) or asks for a payment card.
- Ramadan dates for 2027 are approximate.

## Roadmap

- Add **today's PM2.5 and tomorrow's weather forecast** as features, which should improve the 48 h and 72 h alerts.
- Retrain before the spring dust season and before winter, using the logged forecasts for drift checks.
- Validate against OpenAQ ground stations as live data accumulates.
- Host the API and bot permanently, and add a mobile-friendly alert channel.

## Documentation

| File | Content |
|---|---|
| `docs/Project Proposal.pdf` | Project proposal and plan |
| `docs/Task5_EDA_Visualizations_Youssef.pdf` | Exploratory data analysis |
| `docs/Week2_Data_Analysis_Report.pdf` | Statistical analysis and feature insights |
| `docs/WEEK4_MODEL_EVALUATION_REPORT.pdf` | Model comparison, tuning and evaluation |
| `src/api_bot/docs/` | API reference and Telegram bot guide |
| `src/deployment_report/DEPLOYMENT_GUIDE.md` | Hosting and redeploy notes |

## Team

Six-person student team:

- Abdelrahman Rafiq Fathy
- Mohamed Amr
- Abdullah Alaa
- Abdelrahman Ashraf
- Yousif Mamdouh
- Yousif Sherif

## Data attribution

Weather and air-quality data by [Open-Meteo.com](https://open-meteo.com) (CC BY 4.0). Map tiles and road and industry features © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL). Satellite data: contains modified Copernicus Sentinel-5P data. Reference stations: [OpenAQ](https://openaq.org). Health categories follow the U.S. EPA AQI breakpoints. Forecasts are estimates and are not medical advice.
