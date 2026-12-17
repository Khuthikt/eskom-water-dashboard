# Power Plant Water Monitoring Dashboard

A web dashboard that monitors water use in power-station cooling systems — consumption, cooling performance, leak alerts and predictive insights — built with **Python Flask** and **Chart.js**.

> Learning project built during my software development learnership. Concept based on Eskom's cooling-water challenges; **not affiliated with or endorsed by Eskom**. Data is simulated.

<!-- Add a screenshot: docs/dashboard.png -->

## Features
- 💧 **Water consumption monitoring** — live-updating usage charts
- 🌡️ **Cooling system performance** — tracks efficiency against weather data (Open-Meteo API)
- 🚨 **Leak detection** — flags abnormal usage spikes
- 📈 **Predictive analytics** — trend forecasts with Pandas
- 🛠️ **Maintenance reporting** — summaries for planning

## Tech
Python · Flask · Pandas · Open-Meteo API · HTML · CSS · JavaScript · Chart.js

## Structure
```
backend/        Flask app (app.py) and data simulation (data_simulation.py)
  templates/    dashboard.html
  static/       style.css, images
documentation/  project overview and notes
```

## Run locally (Windows)
```bash
python -m venv venv
venv\Scripts\activate
pip install Flask flask-cors pandas openmeteo-requests requests-cache retry-requests
python app.py
```
Then open http://127.0.0.1:5000/

## Author
**Khuthadzo Netshiswinzhe** — Lead Software Engineer · [GitHub](https://github.com/Khuthikt)
