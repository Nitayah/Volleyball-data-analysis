# Volleyball League Analysis and Winner Prediction

This project explores data from the Polish Men's Volleyball PlusLiga (2009–2023) to uncover patterns in match outcomes and build a simple predictive model. It demonstrates how data analysis can be used to support strategic decisions in professional sports. Additionally, it analyzes the competitiveness of the league throughout the years documented.

## Goals
- Understand the power balance within the league and quantify league competitiveness
- Understand the impact of data inconsistencies
- Identify match features associated with winning
- Train a logistic regression model to predict match winners

## Tools & Libraries
- Python (pandas, numpy, matplotlib, seaborn, scikit-learn)
- Jupyter Notebook
- Logistic Regression
- PCA for visualization

## Key Insights
- The data proved to be noisy due to substantial inconsistencies of data collection of certain features before and after 2020.
- The league is dominated 4-6 teams that equally compete for the championship. the league is not dominated by a single strong team.
- Logistic regression achieved ~92% accuracy in predicting match outcomes using match-level features.

## Model Evaluation
Model accuracy was compared across cross-validation and test sets. A test accuracy higher than CV scores was observed, likely due to variance in the sample split or easier test examples.

## Files
- `Volleyball Data Analysis.ipynb`: The complete notebook, including preprocessing, EDA, modeling, and evaluation.

## Data availability
- The dataset is avilable at https://www.kaggle.com/datasets/kacpergregorowicz/-mens-volleyball-plusliga-20082022

## Next Steps
- Try more complex models (e.g., Random Forest, XGBoost)
- Investigate prediction stability across future seasons

---

