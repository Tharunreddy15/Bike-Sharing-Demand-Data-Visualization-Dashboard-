# 🚲 Bike Sharing Demand Dashboard

An interactive Streamlit dashboard for exploring bike rental demand patterns in Washington D.C., built on the Kaggle Bike Sharing Demand dataset. The app lets users filter rental data by year, season, and hour, then visualizes how demand shifts across time of day, weather conditions, and day-of-week patterns.

## Demo

Run locally with the instructions below, or deploy on Streamlit Community Cloud.

## Features

- **Interactive filters** — select one or more years, a specific season (or all seasons), and a custom hour range using a slider.
- **KPI summary cards** — total filtered rentals, average rentals per hour, peak demand hour, and the average rental count at that peak hour.
- **Hourly demand trend** — line chart showing mean rentals across each hour of the day.
- **Weather impact chart** — bar chart comparing average rentals across weather conditions (Clear, Mist/Cloudy, Light Rain/Snow, Heavy Rain/Fog).
- **Day-period breakdown** — bar chart grouping rentals into night, morning, afternoon, and evening buckets.
- **Demand heatmap** — hour-vs-weekday heatmap revealing peak commute windows and weekend usage patterns.
- **Key insights summary** — a short narrative section highlighting the main takeaways from the data.

## Tech Stack

- **Python**
- **Streamlit** — web app framework
- **Pandas** — data processing and feature engineering
- **Plotly Express** — interactive visualizations

## Dataset

The dashboard expects a `train.csv` file (the Kaggle Bike Sharing Demand dataset format) with at minimum the following columns:

| Column | Description |
|---|---|
| `datetime` | Timestamp of the rental record |
| `season` | Season code (1–4) |
| `weather` | Weather condition code (1–4) |
| `count` | Total bike rentals for that hour |

From `datetime`, the app derives `year`, `month`, `hour`, and `weekday`. Season and weather codes are mapped to readable labels, and hours are bucketed into day-period segments (night, morning, afternoon, evening).

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/Tharunreddy15/Bike-Sharing-Demand-Data-Visualization-Dashboard-.git
cd Bike-Sharing-Demand-Data-Visualization-Dashboard-
pip install streamlit pandas plotly
```

### Running the App

Place `train.csv` in the project root, then run:

```bash
streamlit run app.py
```

The app will open automatically in your default browser at `http://localhost:8501`.

## Project Structure

```
.
├── app.py          # Streamlit dashboard application
├── train.csv        # Bike sharing dataset (not included — add your own)
└── README.md
```

## Key Insights

- Rentals vary strongly by hour, with clear morning and evening peaks corresponding to commute times.
- Seasonal patterns show the highest rental volumes during summer and fall.
- Weather conditions have a substantial effect on bike usage, with clear conditions driving significantly higher demand.

## Author

**Tharun Reddy**
GitHub: [Tharunreddy15](https://github.com/Tharunreddy15)
LinkedIn: [tharun-reddy](https://www.linkedin.com/in/tharun-reddy-9a0386253/)
