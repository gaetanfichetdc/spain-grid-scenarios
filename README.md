# Spain Grid Scenarios (TensorFlow baseline + scenarios)

Hourly electricity demand forecasting for Spain with weather‑driven “what‑if” scenarios and a compact TensorFlow baseline.

## Repository Contents
- `ML_tf_minimal.ipynb`: TensorFlow notebook that trains a small dense network and exports a JSON summary consumed by the website.
- `tf_dense_regressor.keras`: saved Keras model (optional; speeds up re‑runs).
- `energy_dataset.csv`: cleaned subset of Spain's demand, generation, and pricing data.
- `weather_features.csv`: aggregated weather predictors for major cities.

Legacy files
- The older `ML.ipynb` and `web_exports/` folder have been removed. The website now reads a single JSON summary.

## Website export
The notebook writes a compact summary to the portfolio repository at:

```
/Users/gaetanfichetdeclairfontaine/portfolio/website/data/energy-grid-scenarios/tf_summary.json
```

This file powers the “Spanish Grid Scenario Forecasting” project page (headline numbers, training curves, and architecture card). Updating this JSON and redeploying the website will refresh the page; no code changes required.

## Data Source
All datasets originate from the [Kaggle European electricity consumption, generation, prices, and weather dataset](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption).
