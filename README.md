# Bigmart Sales Prediction

## Project Abstract

This project predicts sales for BigMart outlets using historical transaction and store-level feature data. The work preprocesses and engineers relevant features, handles missing values and categorical encodings, and scales numeric inputs to prepare a stable modeling dataset. Machine learning models (including ensemble regressors) are trained and tuned using cross-validation, with performance evaluated via RMSE, MAE, and R² to ensure robust generalization. The final model is serialized and integrated into a lightweight deployment layer for fast inference, enabling store-level and item-level sales estimates for inventory and demand planning. The solution emphasizes reproducibility, explainability of key predictors, and practical deployment for business decision support.

## Overview

This repository contains a Streamlit app for predicting item outlet sales using a trained model.

## Quick setup

1. Ensure you have Python 3.8+ and a virtual environment set up.
2. Install dependencies:

```powershell
cd "D:\bigmart sales prediction project"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

3. Run locally:

```powershell
& '.\.venv\Scripts\python.exe' -m streamlit run "deployment files\app.py"
```

Deploy to Streamlit Community Cloud

1. Push this repository to GitHub (use `push_to_github.ps1` to create and push if you have `gh`).
2. On https://share.streamlit.io, click "New app" → select the GitHub repo and branch.
3. Set the app file path to: `deployment files/app.py` and deploy.

Notes

- `model.sav` and `scaler.sav` are included in `deployment files/` and are small enough for GitHub.
- If you add large model files (>100MB) use Git LFS or host them externally.
