# Egypt House Price Prediction

An exploratory data analysis and machine-learning project for predicting residential property prices in Egypt. The repository contains a scraped dataset of **27,361 listings** and a Jupyter notebook that cleans the data, explores the Egyptian housing market, engineers features, and compares regression models.

## Repository contents

| File | Description |
| --- | --- |
| `Egypt_Houses_Price.csv` | Raw housing dataset with 27,361 rows and 12 columns |
| `egypt-houses-notebook.ipynb` | Data cleaning, visualization, feature engineering, training, and evaluation workflow |

## Dataset

Each row represents a property listing. The target variable is `Price`.

| Column | Description |
| --- | --- |
| `Type` | Property type, such as apartment, duplex, studio, or villa |
| `Price` | Listed property price in Egyptian pounds (EGP) |
| `Bedrooms` | Number of bedrooms |
| `Bathrooms` | Number of bathrooms |
| `Area` | Property area in square metres |
| `Furnished` | Furnishing status |
| `Level` | Floor level |
| `Compound` | Compound name, when available |
| `Payment_Option` | Accepted payment method |
| `Delivery_Date` | Expected delivery date or readiness status |
| `Delivery_Term` | Finishing/delivery condition |
| `City` | Property location |

The raw data uses `Unknown` for some missing values. The notebook replaces or removes these values as part of preprocessing.

## Workflow

The notebook covers:

1. Loading and inspecting the raw listings.
2. Handling missing values and duplicate rows.
3. Converting numeric columns to suitable data types.
4. Normalizing property types and floor levels.
5. Removing sparse locations, invalid records, and city-level price outliers.
6. Exploring price patterns by location, area, property type, and furnishing status.
7. One-hot encoding categorical features and splitting the data into training and test sets.
8. Training and evaluating linear regression, decision tree, and random forest models.

## Saved model results

The notebook uses a 75/25 train-test split with `random_state=404`. Its saved outputs report the following test results:

| Model | Test R² | MAE (EGP) | MSE |
| --- | ---: | ---: | ---: |
| Linear Regression | 0.6064 | 1,476,524 | 4.211 × 10¹² |
| Decision Tree Regressor | 0.5549 | 1,338,917 | 4.763 × 10¹² |
| Random Forest Regressor | **0.7091** | **1,152,847** | **3.113 × 10¹²** |

The random forest produces the strongest saved test performance. Results may vary between runs because its `random_state` is not fixed in the notebook.

## Getting started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

Clone the repository and install the notebook dependencies:

```bash
git clone https://github.com/<your-username>/Egypt-houses-price-prediction.git
cd Egypt-houses-price-prediction
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn xgboost
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\activate
```

Then start Jupyter:

```bash
jupyter notebook egypt-houses-notebook.ipynb
```

Keep `Egypt_Houses_Price.csv` in the repository root so the notebook can load it using its existing relative path.

## Notes and limitations

- The dataset reflects scraped listing prices rather than confirmed transaction prices.
- The repository does not include a trained model artifact or a prediction API; training happens inside the notebook.
- Some cleaning rules and outlier thresholds are domain-informed and manually selected.
- Prices are not adjusted for listing date, inflation, or broader market changes.
- Location and categorical values that are absent from the training data are not explicitly handled for future predictions.

## Possible improvements

- Move preprocessing and training into reusable Python modules.
- Add a dependency lock file and automated tests.
- Use a reproducible preprocessing pipeline and cross-validation.
- Tune model hyperparameters and compare additional boosting models.
- Save the final pipeline and expose it through a small prediction application.

