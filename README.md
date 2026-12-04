<div align="center">

# 🚗 Ford Used Car Price Prediction

**Resale price modeling & benchmarking One-Hot Encoding vs. Label Encoding on automotive data**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Linear%20Regression-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Feature%20Prep-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-EDA-4C72B0?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org/)

[View Notebook](Project%20-%203%20-%20Ford%20Car.ipynb) · [Repository](https://github.com/SwagatJena08/ford-car-price-prediction)

</div>

---

## 📊 Benchmark Results

| Pipeline | $R^2$ Score | Adjusted $R^2$ | Impact |
| :--- | :---: | :---: | :--- |
| **One-Hot Encoding + StandardScaler + Linear Regression** | **`0.8464`** | **`0.8450`** | **+10.98% $R^2$ lift** |
| Label Encoding + StandardScaler + Linear Regression | `0.7366` | — | Baseline |

---

## 🔄 Experiment Architecture

```mermaid
flowchart LR
    A["Ford Dataset<br/>(ford.csv)"] --> B["Multi-Feature EDA<br/>Year, Mileage, EngineSize,<br/>Model, Transmission, MPG"]
    B --> C1["Branch A: One-Hot Encoding<br/>+ StandardScaler"]
    B --> C2["Branch B: Label Encoding<br/>+ StandardScaler"]
    C1 --> D1["Linear Regression<br/>R² = 0.8464 | Adj R² = 0.8450"]
    C2 --> D2["Linear Regression<br/>R² = 0.7366"]
```

---

## 💡 Key Insights & Engineering Takeaways

- **Why Encoding Choice Matters:** Nominal automotive features (`model`, `transmission`, `fuelType`) have no natural numeric order. `LabelEncoder` imposes an artificial ordinal ranking that misleads linear models (`0.7366` $R^2$), whereas **One-Hot Encoding** (`drop_first=True`) unlocks **`0.8464` $R^2$** (**`0.8450` Adjusted $R^2$**).
- **Adjusted $R^2$ Verification:** Because One-Hot Encoding expands the feature space across 20+ Ford models, **Adjusted $R^2$** (`0.8450`) was explicitly computed to confirm the accuracy gain is real rather than an artifact of extra columns.
- **Price Drivers:** Visual EDA across `year`, `mileage`, `engineSize`, `tax`, and `mpg` highlights clear depreciation curves by mileage/age and strong pricing tiers across engine displacement and transmission types.

---

<details>
<summary><b>📋 Dataset Schema (Click to expand)</b></summary>

| Feature | Description |
| :--- | :--- |
| `model` | Ford vehicle model (e.g., Fiesta, Focus, Kuga, EcoSport) |
| `year` | Year of registration |
| `transmission` | Gearbox type (`Manual`, `Automatic`, `Semi-Auto`) |
| `mileage` | Total distance driven (miles) |
| `fuelType` | Fuel type (`Petrol`, `Diesel`, `Hybrid`, etc.) |
| `tax` | Annual road tax |
| `mpg` | Fuel economy (miles per gallon) |
| `engineSize` | Engine displacement (liters) |
| `price` | Resale price *(Target)* |

</details>

---

## 📁 Project Structure

```text
ford-car-price-prediction/
├── Project - 3 - Ford Car.ipynb   # EDA, encoding benchmark, and regression modeling
├── requirements.txt               # Python dependencies
├── .gitignore                     # Ignore checkpoints and virtual environments
└── README.md                      # Project documentation
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/SwagatJena08/ford-car-price-prediction.git
cd ford-car-price-prediction
pip install -r requirements.txt
jupyter notebook "Project - 3 - Ford Car.ipynb"
```

> **Note:** Place `ford.csv` in the repository root before running the notebook.

---

## 🔗 More ML Projects by Swagat

- [🏥 Medical Insurance Cost Prediction](https://github.com/SwagatJena08/insurance-cost-prediction)
- [❤️ Heart Disease EDA & Feature Engineering](https://github.com/SwagatJena08/heart-disease-eda-feature-engineering)

---

<div align="center">

**Swagat Kumar Jena**  
📧 [jena.swagatkumar2004@gmail.com](mailto:jena.swagatkumar2004@gmail.com) · 🐙 [GitHub](https://github.com/SwagatJena08)

</div>
