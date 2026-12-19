# Telecom Customer Churn Prediction & Retention Analytics

**Customer Analytics | Machine Learning | Predictive Modeling | Business Intelligence**

## 1. Project Overview

Customer churn is a significant challenge for telecommunications companies, as customer attrition directly affects recurring revenue, customer lifetime value, and long-term business performance.

This project develops a data-driven framework to analyze customer behavior, estimate churn probability, identify patterns associated with customer attrition, and evaluate potential customer retention strategies.

The analytical workflow integrates customer data from multiple sources and applies exploratory data analysis, feature engineering, machine learning classification, model evaluation, and business-oriented financial simulation.

Additionally, an interactive customer churn simulator is implemented to demonstrate how predictive models can support customer risk assessment and decision-making.

The project connects predictive analytics with a practical business objective: **identifying customers at higher risk of leaving and supporting more targeted retention efforts.**

## 2. Business Problem

Telecommunications companies need to identify customers who are more likely to discontinue their services before customer attrition occurs.

Without predictive insights, retention campaigns may rely on broad customer segments, resulting in inefficient resource allocation and unnecessary intervention costs.

This project addresses the following business questions:

- Which customer characteristics and service usage patterns are associated with churn?
- Can machine learning models identify customers with a higher probability of leaving?
- Which predictive model provides the strongest performance?
- How can customer risk scores support targeted retention campaigns?
- What is the potential financial impact of prioritizing high-risk customers?

## 3. Project Objectives

- Analyze customer demographics, account characteristics, revenue, and service usage.
- Integrate customer-level information from multiple datasets.
- Identify behavioral patterns associated with customer attrition.
- Develop and compare machine learning classification models.
- Evaluate model performance using complementary classification metrics.
- Interpret predictive results and identify influential customer characteristics.
- Simulate the potential financial impact of a targeted retention campaign.
- Build an interactive tool for exploring customer churn risk.

## 4. Dataset Description

The project uses two source datasets:

| Dataset | Description |
|---|---|
| `Client.csv` | Customer-level information, including customer characteristics and churn status. |
| `Record.csv` | Additional customer-related records containing service usage and behavioral information. |

The datasets are integrated using the `Customer_ID` identifier.

**Target variable: `churn`**

- `1`: Customer churned.
- `0`: Customer remained active.

The resulting dataset is used to formulate a binary classification problem.

## 5. Analytical Methodology

### 5.1 Data Understanding and Integration

The initial stage focuses on understanding the available information and preparing the customer-level analytical dataset.

Activities include:

- Dataset structure and variable inspection.
- Data type and descriptive statistics analysis.
- Missing value assessment.
- Duplicate identification.
- Integration of customer and service records.
- Target variable inspection.

### 5.2 Exploratory Data Analysis

Exploratory analysis is conducted to understand customer behavior and investigate potential churn patterns.

The analysis considers:

- Churn distribution.
- Customer tenure.
- Service usage and consumption patterns.
- Monthly revenue.
- Equipment-related characteristics.
- Customer behavior indicators.
- Relationships between explanatory variables and churn.

Statistical summaries and visualizations are used to identify relevant patterns and guide subsequent feature preparation.

### 5.3 Feature Engineering and Preprocessing

Additional customer indicators are constructed to represent behavioral and service-related characteristics.

Examples include:

- `months_per_handset`: Relative equipment age in relation to customer tenure.
- `overuse_ratio`: A usage-related indicator designed to capture customer consumption patterns.

The resulting features are prepared for machine learning using the preprocessing steps defined in the notebook.

### 5.4 Predictive Modeling

Four classification approaches are compared:

1. Logistic Regression.
2. Random Forest.
3. Optimized XGBoost.
4. LightGBM.

Logistic Regression provides a linear baseline, while the ensemble-based models capture more complex relationships in the customer data.

XGBoost is also optimized through hyperparameter tuning using GridSearchCV and evaluated using a three-fold cross-validation procedure.

### 5.5 Model Evaluation

The models are compared using the following metrics:

- **Accuracy:** Overall proportion of correctly classified customers.
- **ROC-AUC:** Ability to distinguish between customers who churn and those who remain.
- **PR-AUC:** Relationship between precision and recall across classification thresholds.

Additional classification reports, confusion matrices, and ROC and Precision-Recall curves are used to examine predictive behavior.

## 6. Model Performance and Results

Four machine learning models were evaluated using the same held-out test dataset.

### Comparative Model Performance

| Model | Accuracy | ROC-AUC | PR-AUC |
|---|---:|---:|---:|
| Logistic Regression | 0.5858 | 0.6206 | 0.5944 |
| Random Forest | 0.6194 | 0.6736 | 0.6586 |
| Optimized XGBoost | **0.6393** | 0.6934 | 0.6794 |
| LightGBM | 0.6371 | **0.6947** | **0.6825** |

### Key Findings

- **LightGBM** achieved the highest ROC-AUC (0.6947) and PR-AUC (0.6825), providing the strongest overall ranking performance among the four evaluated models.
- **Optimized XGBoost** achieved the highest Accuracy (63.93%).
- Random Forest demonstrated competitive predictive performance.
- Logistic Regression provided a baseline for comparison, with lower results across the reported metrics.

The difference between LightGBM and Optimized XGBoost is relatively small. Therefore, the results should be interpreted as a comparative benchmark rather than evidence of definitive model superiority.

### Advanced XGBoost Evaluation

The notebook also evaluates an advanced XGBoost model using a classification threshold selected to maximize validation-set accuracy.

The reported results include:

| Metric | Result |
|---|---:|
| Selected classification threshold | 0.49 |
| Accuracy | 0.6397 |
| ROC-AUC | 0.6936 |
| Precision (churn class) | 0.63 |
| Recall (churn class) | 0.65 |
| F1-score (churn class) | 0.64 |

These results provide additional insight into the trade-off between identifying potential churners and generating false positive predictions.

## 7. Customer Retention Strategy: Financial Simulation

Beyond predictive performance, the project explores how churn probabilities can support the prioritization of customer retention activities.

A financial scenario is developed by ranking customers according to their predicted churn probability and selecting the highest-risk 10% of the held-out test population.

### Targeted Retention Campaign

<| |>

| Indicator | Result |
|---|---:|
| Customers evaluated in test set | 30,000 |
| Customers selected (Top 10%) | 3,000 |
| Actual churners in selected segment | 2,349 |
| Churn concentration in selected segment | **78.3%** |
| Projected successfully retained customers | 704.7 |
| Campaign investment | $60,000 USD |
| Projected gross recovered value | $105,705 USD |
| Projected net benefit | **$45,705 USD** |
| Projected ROI | **76.2%** |

### Financial Assumptions

The simulation uses the following illustrative business assumptions:

| Parameter | Assumption |
|---|---:|
| Retention intervention cost | $20 USD per customer |
| Estimated customer lifetime value | $150 USD |
| Campaign success rate | 30% |
| Target population | Highest-risk 10% |

### Business Interpretation

The selected high-risk segment contained 2,349 customers who actually churned, representing 78.3% of the 3,000 customers targeted.

Under the assumed campaign success rate, approximately 705 customers would be successfully retained.

The resulting scenario estimates a net benefit of $45,705 USD and an ROI of 76.2%.

**These financial figures are scenario-based projections, not realized business results.** Actual campaign performance would depend on intervention effectiveness, customer response, retention costs, and the validity of the assumed customer lifetime value.

## 8. Interactive Customer Churn Risk Simulator

An interactive simulation interface is included as the final component of the project.

It allows users to modify selected customer characteristics and service usage indicators to explore how different customer profiles influence the estimated probability of churn.

### Simulator Preview

![Telecom Customer Churn Interactive Simulator](reports/figures/churn_simulator.png)

*Interactive interface for exploring customer profiles and estimated churn probability using the trained machine learning model.*

### Main Capabilities

- Interactive customer profile configuration.
- Adjustment of service usage and behavioral indicators.
- Churn probability estimation using the trained model.
- Dynamic prediction results.
- Illustrative risk classification.
- Exploration of different customer scenarios.

The simulator demonstrates how predictive modeling can be translated into an accessible analytical tool for customer risk assessment and retention planning.

*The interface uses baseline values for features that are not directly exposed through its controls.*

## 9. Business Applications

The analytical framework developed in this project can support telecommunications customer management activities, including:

- Early identification of customers with elevated churn risk.
- Prioritization of customer retention campaigns.
- Behavioral customer segmentation.
- Monitoring of service usage and customer engagement.
- Allocation of retention resources.
- Data-driven customer relationship management.
- Evaluation of potential retention campaign economics.

The combination of predictive modeling and financial scenario analysis provides a foundation for connecting customer analytics with business decision-making.

## 10. Technologies and Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Data manipulation | pandas, NumPy |
| Data visualization | Matplotlib, Seaborn |
| Machine learning | scikit-learn |
| Gradient boosting | XGBoost, LightGBM |
| Interactive simulation | ipywidgets |
| Development environment | Jupyter Notebook, Google Colab |
| Version control | Git, GitHub |

## 11. Repository Structure

```text
telecom-customer-churn/
│
├── data/
│   └── raw/
│       ├── Client.csv
│       └── Record.csv
│
├── notebooks/
│   └── Telecom_Customer_Churn_Prediction.ipynb
│
├── output/
│
├── reports/
│   └── figures/
│       └── churn_simulator.png
│
├── .gitignore
├── README.md
└── requirements.txt
```

## 12. How to Run

### 1. Clone the repository

```bash
git clone https://github.com/danielmenesesDS/telecom-customer-churn.git
cd telecom-customer-churn
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the notebook

Open the following file in Jupyter Notebook or Google Colab:

```text
notebooks/Telecom_Customer_Churn_Prediction.ipynb
```

### 4. Execute the workflow

Run the notebook cells in sequence.

Ensure that the source datasets are available in `data/raw/` and that the required dependencies are installed.

The interactive simulator requires the model training and preprocessing cells to be executed before running its interface.

## 13. Limitations and Considerations

- Predicted churn probabilities are model estimates and do not guarantee future customer behavior.
- Feature importance and statistical associations do not establish causal relationships.
- The simulator exposes selected variables while retaining baseline values for other model features.
- The financial simulation relies on illustrative assumptions and should not be interpreted as a guaranteed return.
- Operational risk thresholds should be calibrated using validation data, campaign costs, and business objectives.
- Additional cross-validation and model stability analysis would be useful before considering operational deployment.

## 14. Author

**Daniel Fernando Meneses Correa**

Engineering Physics Student | Data Analytics | Machine Learning | Customer Analytics

[GitHub Profile](https://github.com/danielmenesesDS)
