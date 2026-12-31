# ⚡ Electric Vehicle Price Prediction in India

**Machine Learning Project | Ridge Regression**  
Exploring how electric vehicle specifications relate to their prices in the Indian EV market.

---

## 📌 Project Overview

This project builds a machine learning model to estimate the **price of an electric vehicle (EV)** using selected vehicle specifications. The notebook explores the dataset, prepares the features, trains a Ridge Regression model, and evaluates its predictions.

The main goal is to understand whether an EV's **driving range, power, and battery capacity** can help predict its price.

## 🎯 Objectives

- Explore the Indian electric vehicle dataset.
- Understand the distribution of EV brands and vehicle specifications.
- Prepare input features and handle missing values.
- Train a Ridge Regression model.
- Evaluate model performance using MAE, RMSE, and R² score.
- Compare actual prices with predicted prices.
- Test different Ridge regularization strengths (`alpha`).

## 📂 Project Files

| File | Description |
|---|---|
| `ML_task3.ipynb` | Jupyter Notebook containing the complete machine learning workflow. |
| `ev_car_India_dataset (1) - ev_car_India_dataset (1).csv` | Dataset containing EV brands, models, prices, range, power, and battery capacity. |

## 📊 Dataset Description

The dataset contains **26 records and 6 columns**.

| Column | Description |
|---|---|
| `Brand` | Manufacturer or brand of the electric vehicle. |
| `Model` | Electric vehicle model name. |
| `Price` | Vehicle price (unit as represented in the source dataset). |
| `Range` | Driving range of the vehicle. |
| `Power` | Power specification of the vehicle. |
| `Battery` | Battery capacity specification. |

### Features used by the model

- **Input features (X):** `Range`, `Power`, `Battery`
- **Target variable (y):** `Price`

The `Brand` and `Model` columns are explored as dataset information but are not included in the model's input features in this notebook.

## 🛠️ Technologies & Libraries

- Python
- Pandas — data loading and manipulation
- NumPy — numerical operations
- Scikit-learn — data splitting, scaling, model training, and evaluation
- Jupyter Notebook — development environment

## 🔄 Machine Learning Workflow

1. **Import libraries** — load Pandas, NumPy, and the required Scikit-learn modules.
2. **Load the dataset** — read the EV dataset using Pandas.
3. **Explore the data** — inspect the first rows, statistical summary, and brand distribution.
4. **Select features and target** — use `Range`, `Power`, and `Battery` to predict `Price`.
5. **Handle missing values** — fill missing feature values and target values with their respective medians.
6. **Split the dataset** — create training and testing sets using an 80:20 split and `random_state=42`.
7. **Scale the features** — apply `StandardScaler`, fitting it on the training data and transforming the test data.
8. **Train the model** — fit a Ridge Regression model with `alpha=1.0`.
9. **Make predictions** — generate predictions for both training and testing data.
10. **Evaluate the model** — calculate MAE, RMSE, and R² score.
11. **Compare predictions** — display actual and predicted prices for the test set.
12. **Tune alpha** — compare MAE for alpha values of `0.01`, `1`, `10`, `100`, and `1000`.

## 🤖 Model: Ridge Regression

Ridge Regression is a linear regression technique that adds a regularization penalty to reduce the impact of large model coefficients.

In this project, the model uses:

- `alpha = 1.0` as the initial regularization value.
- Standardized input features.
- `Range`, `Power`, and `Battery` as predictors.

## 📈 Model Evaluation

The notebook reports the following results for the model with `alpha=1.0`:

| Metric | Training Set | Testing Set |
|---|---:|---:|
| MAE | 6.73 | 12.93 |
| RMSE | 8.00 | 13.84 |
| R² Score | 0.849 | 0.635 |

### What do these metrics mean?

- **MAE (Mean Absolute Error):** the average absolute difference between actual and predicted prices. Lower is better.
- **RMSE (Root Mean Squared Error):** measures prediction error while penalizing larger errors more strongly. Lower is better.
- **R² Score:** indicates how much variation in the target is explained by the model. A value closer to 1 generally indicates a better fit.

The testing R² score is approximately **0.635**. The testing errors are higher than the training errors, so the model's performance should be interpreted cautiously.

### Alpha comparison

The notebook tests these values:

| Alpha | Testing MAE |
|---:|---:|
| 0.01 | 12.28 |
| 1 | 12.93 |
| 10 | 13.10 |
| 100 | 16.31 |
| 1000 | 20.66 |

Among the tested values, **alpha = 0.01** gives the lowest testing MAE in this run. The main evaluation table above is for the initially trained model with `alpha=1.0`.

## ▶️ How to Run the Project

1. Clone or download this project.
2. Keep the notebook and CSV dataset in the same folder.
3. Install the required libraries:

   ```bash
   pip install pandas numpy scikit-learn jupyter
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `ML_task3.ipynb` and run the cells in order.

> **Note:** The notebook reads the CSV using its filename. If you rename or move the dataset, update the path in the `pd.read_csv()` cell accordingly.

## ⚠️ Limitations & Future Improvements

- The dataset contains only **26 records**, which is very small for building a reliable price-prediction model.
- The test set is also small, so evaluation scores may change considerably with a different split.
- The current model uses only three numerical features. Additional relevant features may improve predictions.
- The model can produce unrealistic predictions, including negative prices, because the current Ridge Regression setup does not constrain predictions to positive values.
- Further work could include cross-validation, a larger and more representative dataset, additional feature engineering, and comparison with other regression algorithms.

## ✅ Conclusion

This project demonstrates a basic end-to-end machine learning workflow for EV price prediction using Ridge Regression. It covers data exploration, missing-value handling, feature scaling, model training, evaluation, and alpha comparison.

The results provide a starting point for understanding the relationship between EV specifications and price. More data and further validation are needed before using the model for real-world price estimates.

---

**⚡ Learn • Build • Predict • Improve ⚡**
