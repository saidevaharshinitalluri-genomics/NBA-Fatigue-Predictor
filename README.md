
# NBA Game Predictor & Fatigue Analysis 🏀

A Machine Learning pipeline predicting NBA game outcomes by analyzing historical team performance and quantifying schedule fatigue.

## Project Highlights
* Extracted 7000+ game records from 2020-2023 seasons using nba_api.
* Engineered a fatigue_delta feature to quantify rest advantages.
* Identified a 6.9% performance drop for teams on back-to-back nights.
* Trained Logistic Regression, Random Forest, and Gradient Boosting models.
* Achieved 61.3% accuracy with the Logistic Regression baseline model.
* Generated ROC curve data formatted directly for a React frontend.

## Tech Stack
* **Data Collection:** nba_api
* **Data Processing:** Python, Pandas, NumPy
* **Machine Learning:** Scikit-Learn (LogisticRegression, GridSearchCV)
* **Data Visualization:** Matplotlib, Seaborn

## Repository Contents
* `NBA_ML_Pipeline.ipynb`: Model training and analysis code.
* `nba_3seasons_raw.csv`: Raw API data.
* `nba_engineered_features.csv`: Cleaned dataset with fatigue metrics.
* `nba_fatigue_model.joblib`: Exported prediction model.

## Key Findings
The fatigue_delta metric proved to be a significant indicator of game outcomes. When the away team is on a back-to-back, the home team's win rate spikes to 61.2%. Conversely, when the home team is on a back-to-back, their win rate drops to 47.4%.
