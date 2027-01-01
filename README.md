# SafeRoom AI

A lightweight, mobile-friendly environmental monitoring and predictive maintenance web dashboard designed for high-risk indoor spaces such as **server rooms, computer labs, and electrical rooms**.

## Live Demo
Open the live dashboard here:  
**https://basudev1234-bl.github.io/saferoom-ai/**

## Features
- **Room Presets:** Switch between Server Room, Computer Lab, and Electrical Room baselines.
- **Trend Forecasting (Client-Side ML):** Calculates rolling linear regression slope to estimate **ETA to 45°C**.
- **Anomaly Detection:** Flags sudden spikes using z-score deviation checks and threshold rules (`NORMAL`, `WATCH`, `CRITICAL`).
- **CSV Upload & Export:** Upload `sample-data.csv` (or your own sensor logs) to analyze real readings, then export updated CSV logs.
- **Interactive Demo Controls:** Built-in **Simulate Spike** button for live walkthroughs—no backend or hardware required.

## Tech Stack
- HTML5, CSS3, Vanilla JavaScript
- Chart.js (time-series visualization)
- GitHub Pages (free static hosting)

## Planned Hardware Integration (ESP32)
Originally designed to pair with an ESP32 microcontroller, DHT11 temperature/humidity sensor, MQ-2 smoke/gas sensor, buzzer, LED, and transistor-driven cooling fan.
## Predictive Anomaly Detection (ML Pipeline)
- **Notebook:** [`saferoom_ai_anomaly_detection.ipynb`](saferoom_ai_anomaly_detection.ipynb)
- **Model:** `StandardScaler` + `IsolationForest` (5-minute temperature & smoke deltas) + `LinearRegression` time-to-critical (`45°C`) forecast
- **Latest Run Results:**
  - Flagged anomalies: **24 / 300** readings
  - Forecast status: **CRITICAL NOW (47.1°C >= 45.0°C)**
  - Early-warning lead time: **155.0 minutes** (first anomaly at `02:19:00`, first `45°C` breach at `04:54:00`)

![SafeRoom AI Anomaly Report](saferoom_anomaly_report.png)
