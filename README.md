# Impact of Social Media Usage on User Behavior / Perception

**Project goal:** Predict a user behavioral/perceptual measure based on social media exposure and content features using Linear Regression.

**Dataset used:** `social media content and misinformation data.csv` (uploaded by user).

**Auto-detected target variable:** **`Engagement_Score`**

> If you'd like a different target variable, open the notebook `social_behavior_regression.ipynb` and set the `TARGET_COLUMN` variable to the column you prefer.

---

## Files in this repository

- `social_behavior_regression.ipynb` - Jupyter notebook with data loading, EDA, preprocessing, model training, evaluation, and conclusions.
- `requirements.txt` - Python packages required to run the notebook.
- `social media content and misinformation data.csv` - Original dataset (already uploaded to this folder).

---

## How to run

1. Create a new virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # on Windows use `venv\Scripts\activate`
   pip install -r requirements.txt
   ```

2. Open the notebook:
   ```bash
   jupyter notebook social_behavior_regression.ipynb
   ```

3. Set `TARGET_COLUMN` at the top of the notebook if you want to predict a different column. Then run all cells.

---

## Key steps performed in the notebook

1. Data loading and basic inspection.  
2. Exploratory Data Analysis (distributions, correlations, scatter plots).  
3. Preprocessing (missing-value handling, encoding categorical variables, feature selection).  
4. Linear Regression model training and evaluation (R², MAE, MSE).  
5. Interpretation of coefficients and insights.  

---

## Notes / Suggestions

- The notebook is written to be runnable out-of-the-box, but you may want to:
  - Improve feature engineering (text-based features, interactions).
  - Use cross-validation, regularization (Ridge/Lasso), or more complex models if performance is low.
  - Clean or filter data rows with inconsistent values.

---

If you want, I can also:
- Produce a short LinkedIn post text summarizing the project.
- Create a Streamlit demo for interactive predictions.

