# Djezzy — Customer Satisfaction Prediction

Project goal: Predict customer satisfaction and provide actionable insights for retention at Djezzy (telecom).

Stack: Python, Pandas, scikit-learn, LightGBM/CatBoost, Optuna, SHAP, UMAP/HDBSCAN, Imbalanced-learn.

Highlights:
- Designed a hierarchical two-stage classifier to handle rare/unbalanced classes.
- Built robust feature engineering pipeline (usage aggregation, subscription features, outlier removal).
- Tuned Boosting models with Optuna; used SHAP for interpretability.
- Delivered: reproducible pipeline (Pipeline + ColumnTransformer), model artifacts, and an interactive dashboard (Streamlit).
