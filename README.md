# Simple Linear Regression App

A Streamlit app to explore and predict restaurant tips using a simple linear regression model on the `tips` dataset.

## Preview

![App Screenshot](docs/screenshot.png)

_Add a screenshot of your deployed app at `docs/screenshot.png` (replace this path with your actual image if different)._ 

## Features
- Loads the classic `tips` dataset and shows a preview.
- Trains a simple linear regression model (Total Bill → Tip).
- Displays model metrics (MAE, RMSE, R², Adjusted R²).
- Interactive slider to predict tip for a selected bill amount.
- Scatter plot with fitted regression line.

## Setup
```bash
pip install -r requirements.txt
```

## Run Locally
```bash
streamlit run app_slr.py
```

## Deploy
You can deploy easily on Streamlit Community Cloud:
1. Push this repo to GitHub (already set up at `origin`).
2. Go to https://share.streamlit.io, connect your repo, choose `app_slr.py` as the entry point, and deploy.

## Notes
- Ensure your environment has the packages in `requirements.txt`.
- If you rename or relocate the screenshot, update the image path in this README.
