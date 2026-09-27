# House Price Prediction — Phase 1

A first-phase machine-learning notebook that predicts house sale prices with scikit-learn and compares two regression models.

I built it as a first end-to-end regression workflow on a practice dataset: load data, clean it, train, evaluate and plot.

## Overview

The notebook loads a tabular housing dataset, fills missing values, splits the data into training and test sets, and trains two models on the same split:

- **Linear Regression**
- **Random Forest Regressor**

Each model is scored with **Mean Absolute Error (MAE)** on the held-out test set, and a scatter plot compares actual and predicted prices.

## Tech Stack

- Python
- pandas
- scikit-learn
- Matplotlib
- Jupyter Notebook

## How It Works

```text
house_prices_practice.csv
        ↓
Fill missing values (column mean)
        ↓
Features = all columns except SalePrice · Target = SalePrice
        ↓
80 / 20 train–test split (random_state = 42)
        ↓
Linear Regression  ·  Random Forest Regressor
        ↓
Mean Absolute Error on the test set
        ↓
Actual vs. predicted scatter plot
```

## Project Structure

```text
.
├── project-1(House Price Prediction).ipynb   # full workflow
└── README.md
```

## Installation

```bash
pip install pandas scikit-learn matplotlib jupyter
```

## Usage

1. Place `house_prices_practice.csv` in the repository root. It must contain a `SalePrice` column and numeric feature columns.
2. Open the notebook:

   ```bash
   jupyter notebook "project-1(House Price Prediction).ipynb"
   ```

3. Run the cell to train both models, print their MAE, and show the plot.

> **Note:** The dataset file is not included in this repository, so it has to be added before the notebook can run.

## Results

The saved notebook output reports these test-set MAE values:

| Model | MAE |
|---|---|
| Linear Regression | ≈ 10,432 |
| Random Forest Regressor | ≈ 20,889 |

These numbers come from a single train–test split of a practice dataset. They are not a benchmark.

## Status

Phase 1 is complete as a single-notebook baseline. The dataset file is not included in this repository.

## Future Improvements

- Include the dataset, or document where it comes from
- Explore the data and select features
- Encode categorical features instead of using only numeric ones
- Use cross-validation and more metrics (RMSE, R²)
- Tune hyperparameters for the Random Forest model

## Author

**V Vishak** · [github.com/vishak239](https://github.com/vishak239) · [Portfolio](https://vishak-portfolio-gray.vercel.app)
