# NHL Goalie Performance Prediction

**Author:** Jacob Essensa  
**University:** Suffolk University – Sawyer Business School  
**Course:** ISOM 835 – Machine Learning  
**Semester:** Fall 2026

## Project Summary

This project uses machine learning to predict whether an NHL goaltender will record positive Goals Saved Above Expected (GSAx) in the following regular season. The model is designed to support NHL scouting departments by identifying promising goaltenders and prioritizing candidates for further evaluation.

## Project Objectives

- Predict next-season goaltending performance using previous-season statistics.
- Develop a machine learning model without data leakage.
- Evaluate performance using chronological validation and an independent test season.
- Compare model performance against traditional baseline methods.
- Develop a cost-effective scouting recommendation.
- Evaluate model interpretability, calibration, and performance across different goalie groups.

## Dataset

The dataset consists of proprietary NHL regular-season goaltending statistics obtained from Sportlogiq.

Seasons included:

- 2021–22
- 2022–23
- 2023–24
- 2024–25
- 2025–26

The original datasets contained 525 goalie-season records. After matching consecutive seasons, the final modeling dataset contained 336 observations.

The training dataset contained 253 observations, while the held-out test dataset contained 83 observations.

### Model Features

- Games played
- Time on ice per game
- Expected goals against
- Total goals against
- Shots on net against
- Grade A shot opportunities against
- Defensive zone rebound recovery rate
- Previous-season GSAx

### Target Variable

The target variable indicates whether a goaltender records positive GSAx in the following regular season.

The original Sportlogiq datasets are proprietary and are not publicly distributed through this repository.

## Modeling Approach

The final model is a tuned Gradient Boosting Classifier. Chronological cross-validation was used to simulate real-world forecasting conditions and prevent future information from entering the training process.

The project also incorporates:

- Baseline model comparisons
- Hyperparameter tuning
- Probability calibration
- SHAP feature explanations
- Sliced error analysis
- Scouting shortlist optimization
- Financial sensitivity analysis

## Model Results

| Evaluation Metric | Result |
|---|---:|
| Majority-Class Baseline Accuracy | 50.60% |
| Previous-Season GSAx Baseline Accuracy | 56.63% |
| Gradient Boosting Test Accuracy | 61.45% |
| Test ROC-AUC | 0.6086 |
| Chronological Validation ROC-AUC | 0.5305 |
| Model Shortlist Precision | 68.00% |
| Previous-Season GSAx Shortlist Precision | 56.00% |

The results demonstrate modest predictive improvement over traditional baseline methods. However, the limited sample size and relatively low validation ROC-AUC warrant caution when interpreting these findings.

## Business Recommendation

The recommended decision is to prioritize the 25 highest-scoring goaltenders for initial scouting review.

On the held-out test season, the model identified 17 positive-GSAx goaltenders compared with 14 using a previous-season GSAx ranking.

Under hypothetical assumptions of two hours per scouting review and a labor cost of $50 per hour:

- Full scouting review cost: $8,300
- Shortlist scouting review cost: $2,500
- Deferred initial review costs: $5,800
- Deferred initial review hours: 116
- Reduction in cost per positive-GSAx goalie identified: 17.65%

These financial estimates are illustrative and do not represent actual NHL team expenses.

## Future Predictions

The final model was refitted using all 336 completed observations to generate a ranked list of 98 goaltenders for the 2026–27 NHL regular season.

The top 25 goaltenders are recommended for initial scouting consideration. These predictions have not yet been evaluated against completed season outcomes.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- SHAP
- GitHub

## Repository Contents

- `Jacob_notebook.ipynb` – Complete machine learning notebook
- `Jacob_memo.pdf` – Executive decision-making memo
- `visualizations/` – Supporting charts and model visualizations
- `README.md` – Project documentation

## Google Colab Notebook

[Open Project in Google Colab](https://colab.research.google.com/drive/1KbKz9EKE55CUx1kM-8SHREhvmU1Kaz0P?usp=sharing)

## How to Run

1. Download the project notebook or open it in Google Colab.
2. Obtain authorized access to the five Sportlogiq season datasets.
3. Upload the datasets to the notebook environment.
4. Install any required Python libraries.
5. Select Runtime, then Run All.
6. Review the model results, visualizations, scouting recommendations, and model card.

Full reproduction requires access to the proprietary Sportlogiq datasets. Saved notebook outputs are provided for reviewing the analysis, subject to data-sharing permissions.

## Limitations

- Small held-out test sample.
- Limited number of chronological validation folds.
- Repeated goaltenders across multiple seasons.
- Limited probability calibration performance.
- No direct consideration of injuries, contracts, or roster changes.
- Predictions are conditional on future NHL participation.

The model should supplement traditional scouting and professional judgment rather than replace them.

## Author

Jacob Essensa  
Master of Science in Business Analytics  
Suffolk University – Sawyer Business School
