# 🏠 House Price Prediction

![Python](https://img.shields.io/badge/Python-3.12-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-Regression-orange)
![scikit--learn](https://img.shields.io/badge/scikit--learn-ML-f7931e)
![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end regression project that predicts house sale prices and compares Linear Regression, Random Forest and XGBoost.

## Results

Scores on a 20% validation split (292 houses, `random_state=42`):

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 20,878 | 60,114 | 0.346 |
| Random Forest | 16,236 | 24,290 | 0.893 |
| XGBoost (baseline) | 16,284 | 22,189 | 0.911 |
| **XGBoost (tuned)** | **14,844** | 20,889 | 0.921 |
| XGBoost (tuned, log target) | 15,053 | **20,864** | **0.921** |

Tuning used 5-fold grid search over 54 parameter combinations.

## Highlights

- Exploratory data analysis of 1,460 houses and 81 columns
- Missing value handling and removal of two unusual observations
- Feature engineering, including `TotalSF`, `TotalBathrooms` and `HouseAge`
- One-hot encoding to 264 features
- Model comparison, error analysis and hyperparameter tuning

## Project Structure

```
house-price-prediction/
├── data/              # Kaggle CSV files (not committed)
├── models/            # Saved XGBoost model
├── notebooks/         # Analysis and modelling notebooks
├── outputs/           # Submission file
├── requirements.txt
├── LICENSE
└── README.md
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/muhammadtaha-ai-ml/house-price-prediction.git
   cd house-price-prediction
   ```
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Download the data from the Kaggle competition [House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) and put `train.csv`, `test.csv` and `sample_submission.csv` in `data/`.
4. Open `notebooks/house_all_models.ipynb` and run all cells.

## Known Limitations

- The scaler and imputation values are fitted before the train-validation split (data leakage).
- `models/best_xgboost_model.pkl` is the **baseline** XGBoost model, not the tuned one.
- The preprocessing steps are not saved with the model, so it cannot score raw data on its own.
- The notebooks do not yet include the code that generates `outputs/submission.csv`.

## Roadmap

- [ ] Move preprocessing and the model into one scikit-learn `Pipeline`
- [ ] Add reproducible test-set prediction
- [ ] Save the tuned model
- [ ] Build a web demo and deploy it

## License

Released under the [MIT License](LICENSE).

## Author

**Muhammad Taha**, aspiring AI Engineer
[GitHub](https://github.com/muhammadtaha-ai-ml) · [LinkedIn](https://linkedin.com/in/muhammadtaha-ai-ml) · [Kaggle](https://www.kaggle.com/muhammadtahaai)
