# House Price Prediction

A machine learning project that predicts residential property sale prices using the Ames Housing dataset.

The project covers exploratory data analysis, data preprocessing, regression modeling, model evaluation and error analysis.

## Technologies

- Python
- pandas
- scikit-learn
- Matplotlib
- Jupyter Notebook

## Dataset

The project uses the Ames Housing dataset from Kaggle.

- 2,919 observations
- 1,460 labeled observations
- 1,459 unlabeled observations
- 79 explanatory features
- Target variable: SalePrice

The dataset contains information about property characteristics, including living area, overall quality, construction year and neighborhood.

[Download dataset](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

## Project Structure

```text
house-price-prediction/
├── data/
├── notebooks/
│   └── house_price_prediction.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation

Create and activate a virtual environment on Windows.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies.

```powershell
python -m pip install -r requirements.txt
```

Download the dataset and place `train.csv` and `test.csv`
inside the `data/` directory.

Launch JupyterLab.

```powershell
jupyter lab
```

Open the notebook and execute all cells sequentially.

## Methodology

1. Exploratory data analysis.
2. Missing value analysis.
3. Train-validation split (80/20).
4. Numerical feature imputation using median values.
5. Categorical feature imputation and One-Hot Encoding.
6. Baseline and Random Forest training.
7. Model evaluation and error analysis.
8. Final model training on all labeled observations.

Preprocessing and model training are combined into a
scikit-learn Pipeline to prevent data leakage.

## Models

- DummyRegressor — median prediction baseline.
- RandomForestRegressor — ensemble of 100 decision trees.

## Results

Models were evaluated using Mean Absolute Error (MAE)
on the same validation dataset.

| Model | MAE ($) |
|---|---:|
| DummyRegressor | 59,568.25 |
| RandomForestRegressor | 17,788.78 |

Random Forest reduced MAE by 70.14% compared to the baseline.

## Future Improvements

- Hyperparameter tuning.
- Cross-validation.
- Feature engineering.
- Gradient boosting with CatBoost.