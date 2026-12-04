# Ford Used Car Price Prediction

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Regression-orange.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)

A machine learning regression project that predicts used Ford vehicle resale prices and benchmarks **One-Hot Encoding** vs. **Label Encoding** on high-cardinality automotive features.

## Overview

Using the Ford UK used car dataset (`ford.csv`), this project explores how vehicle age, mileage, engine size, fuel type, transmission, tax, and MPG influence resale price, and demonstrates why encoding strategy significantly impacts linear model accuracy.

## Dataset Features

| Feature | Description |
| :--- | :--- |
| `model` | Ford vehicle model (e.g., Fiesta, Focus, Kuga, EcoSport) |
| `year` | Year of registration |
| `transmission` | Gearbox type (`Manual`, `Automatic`, `Semi-Auto`) |
| `mileage` | Distance driven (miles) |
| `fuelType` | Fuel type (`Petrol`, `Diesel`, `Hybrid`, etc.) |
| `tax` | Annual road tax |
| `mpg` | Fuel economy (miles per gallon) |
| `engineSize` | Engine displacement (liters) |
| `price` | Resale price *(target)* |

## Methodology

1. **Exploratory Data Analysis (EDA):** Visualized price relationships across `year`, `mileage`, `engineSize`, `transmission`, `fuelType`, `model`, `tax`, and `mpg` using boxplots, scatterplots, and a correlation heatmap.
2. **Encoding Experimentation:**
   - **Approach A (One-Hot Encoding):** `pd.get_dummies(..., drop_first=True)` on `model`, `transmission`, and `fuelType`, followed by `StandardScaler` on numerical features.
   - **Approach B (Label Encoding):** `LabelEncoder` on categorical columns followed by `StandardScaler`.
3. **Modeling & Evaluation:** Trained `LinearRegression` models on an 80/20 train-test split (`random_state=42`) and evaluated with $R^2$ and Adjusted $R^2$.

## Results

| Encoding Strategy | $R^2$ Score | Adjusted $R^2$ |
| :--- | :---: | :---: |
| **One-Hot Encoding + Linear Regression** | **0.8464** | **0.8450** |
| Label Encoding + Linear Regression | 0.7366 | — |

One-Hot Encoding improved explained variance by **+10.98 percentage points** over Label Encoding by avoiding artificial ordinal assumptions across car models and fuel types.

## Tech Stack

- **Language:** Python
- **Data & Math:** NumPy, Pandas
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook "Project - 3 - Ford Car.ipynb"
```

> **Note:** Place `ford.csv` in the project root directory before running the notebook.

## Author

**Swagat Kumar Jena**  
Email: [jena.swagatkumar2004@gmail.com](mailto:jena.swagatkumar2004@gmail.com)
