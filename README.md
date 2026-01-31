# Customer Satisfaction Prediction — Exploratory & Practical Baseline

**Author:** Karishma G  
**Date:** January 2026

This repository contains my hands-on analysis and a lightweight demo for predicting customer satisfaction from support ticket records (the raw CSV contains ~29k rows). The focus is practical: produce a reproducible baseline, explain the decisions I made, and highlight clear next steps a product or support team could implement.

Why I did this
- The goal was to create a small, interpretable pipeline so stakeholders can understand what drives satisfaction and where to prioritize improvements (channels, ticket types, response time, etc.).
- I intentionally kept the first model simple so the results are easy to reason about and to make it straightforward to add improvements incrementally.

What’s included
- `notebooks/01_EDA_and_model.ipynb` — annotated EDA and the modeling workflow with motivations and limitations.
- `src/train.py` — a training script that reproduces the baseline RandomForest model and saves artifacts to `models/`.
- `models/best_model.joblib` and `models/metadata.json` — the saved baseline and metadata from the first training run.
- `app/streamlit_app.py` — a tiny interactive demo to inspect data, view quick charts, and predict on uploaded CSV files.

Key findings (summary)
- Only a fraction of tickets have an explicit satisfaction rating which limits training data and creates selection bias.
- The baseline RandomForest provides a useful starting point for prioritization, but text features (TF-IDF or embeddings) and better handling of label imbalance are likely to improve performance substantially.

How to run (quick)
1. Create and activate a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   & .\.venv\Scripts\Activate.ps1   # Windows PowerShell
   pip install -r requirements.txt
   ```
2. Run the notebook for EDA and model experiments (open in Jupyter or VS Code).
3. Train / re-train the baseline model:
   ```bash
   python src/train.py --data "c:/Users/Karishma.G/Downloads/customer_support_tickets.csv" --models-dir models
   ```
4. Launch the Streamlit demo:
   ```bash
   streamlit run app/streamlit_app.py
   ```

Reproducibility & next steps
- The baseline was intentionally simple; next steps I recommend are: adding NLP-derived features (TF-IDF or transformer embeddings), more robust cross-validation and hyperparameter tuning, and calibration/fairness checks before deployment.
- Model tests and metadata are included in `models/` so experiments are traceable.

If you want, I can help add: a small NLP pipeline, a more robust evaluation notebook, or a one-page stakeholder report summarizing actionable insights.

---

> Author note: this is my original analysis and reporting; the notebook contains commentary describing why each choice was made and what it means for potential product or operational changes.