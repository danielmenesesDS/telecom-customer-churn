# Telecom Customer Churn Prediction

Customer analytics and machine learning project to analyze customer behavior, estimate churn risk, identify associated drivers, and develop retention recommendations.

## Project Structure

```text
telecom-customer-churn/
├── data/
│   └── raw/
│       ├── Client.csv
│       └── Record.csv
├── notebooks/
│   └── Telecom_Customer_Churn_Prediction.ipynb
├── output/
├── reports/
│   └── figures/
├── .gitignore
├── README.md
└── requirements.txt
```

## Dataset

The project uses two customer-level source tables: `Client.csv` and `Record.csv`. They are joined using `Customer_ID`. The target variable is `churn`, where 1 indicates churn and 0 indicates a customer who stayed.

## How to Run

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```
2. Open `notebooks/Telecom_Customer_Churn_Prediction.ipynb` in Jupyter or Google Colab.
3. Run the notebook cells in order. Run it from the project root so the relative paths to `data/raw/` resolve correctly.

## Workflow

- Business understanding and data inspection.
- Data integration and exploratory analysis.
- Feature preparation and preprocessing.
- Churn classification and model evaluation.
- Model interpretation and retention recommendations.
- Interactive customer churn risk simulation.

## Technologies

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook, and ipywidgets.

## Notes

Predicted churn probabilities are model estimates, not guarantees. Feature associations and importance scores do not establish causality. Any operational risk thresholds should be calibrated using validation data and business costs.
