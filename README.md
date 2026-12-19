# Customer Churn Analysis and Prediction

## Project Overview

This project explores customer churn data from a telecommunications company to understand why customers may leave a service and identify patterns associated with churn.

The project includes data cleaning, exploratory data analysis (EDA), and machine learning using Logistic Regression. Two models were tested to compare their performance, including a balanced model to improve the identification of customers who churn.

## Objectives

- Understand customer churn patterns through exploratory data analysis.
- Identify customer characteristics associated with churn.
- Build a machine learning model to predict customer churn.
- Compare model performance using different evaluation metrics.
- Suggest possible business actions to improve customer retention.

## Dataset

The dataset used in this project is the **Iranian Customer Churn Dataset**, obtained from the UCI Machine Learning Repository.

- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset)
- **Original records:** 3,150
- **Features:** 13
- **Target variable:** `Churn`
- **License:** CC BY 4.0

The dataset contains information about customer usage, complaints, subscription details, call activity, and other customer characteristics.

The target variable indicates whether a customer stayed or churned:
- `0` – Stayed
- `1` – Churned

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- VS Code

## Project Workflow

### 1. Data Loading and Inspection

- Loaded the customer churn dataset using Pandas.
- Checked the dataset shape, column names, data types, and statistical summary.
- Checked for missing values and duplicate records.
- Examined the distribution of the target variable.

### 2. Data Cleaning

- Removed 300 duplicate records.
- Standardized column names by converting them to lowercase and replacing spaces with underscores.
- Checked for missing values and remaining duplicates.

After cleaning, the dataset contained **2,850 records and 14 columns**.

### 3. Exploratory Data Analysis

Explored customer churn patterns using different visualizations and grouped statistics.

The analysis focused on:
- Distribution of customers who stayed and churned.
- Churn rate among customers with and without complaints.
- Average calling and SMS usage by churn status.

### 4. Model Development

Used Logistic Regression to predict customer churn.

The dataset was divided into training and testing sets using an 80:20 split. Stratified sampling was used to maintain the churn distribution in both sets.

StandardScaler was applied to scale the features before training the model.

Two models were tested:

- **Original Logistic Regression:** Used the default class weighting.
- **Balanced Logistic Regression:** Used `class_weight="balanced"` to give more importance to the minority churn class.

### 5. Model Evaluation

The models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

#### Model Comparison

| Metric | Original Model | Balanced Model |
|---|---:|---:|
| Accuracy | 90.35% | 84.21% |
| Churn Precision | 83% | 50% |
| Churn Recall | 48% | 89% |
| Churn F1-score | 0.61 | 0.64 |

The balanced model achieved higher recall for the churn class, meaning it identified more customers who actually churned.

Its confusion matrix was:

| | Predicted Stayed | Predicted Churned |
|---|---:|---:|
| Actual Stayed | 401 | 80 |
| Actual Churned | 10 | 79 |

The balanced model correctly identified 79 out of 89 churned customers, while missing 10.

### 6. Feature Importance

The coefficients of the balanced Logistic Regression model were examined to understand which features had stronger associations with churn predictions.

The features with the largest absolute coefficients included:

- Frequency of use
- Frequency of SMS
- Customer complaints
- Call failures
- Charge amount
- Seconds of use

Higher calling and SMS frequency had negative coefficients, while complaints and call failures had positive coefficients.

These results show associations learned by the model and do not establish cause and effect.

## Key Findings

1. Around **15.65%** of customers in the cleaned dataset had churned.
2. Customers who reported complaints had a churn rate of **82.61%**, compared to **9.77%** among customers without complaints.
3. Customers who churned had lower average calling and SMS usage than customers who stayed.
4. Customer complaints and service usage patterns may be useful indicators when identifying customers at risk of leaving.

## Business Recommendations

- Address customer complaints promptly to improve customer satisfaction.
- Monitor customers whose calling and SMS activity is declining.
- Investigate service issues affecting customers who experience frequent call failures.
- Consider targeted retention offers for customers identified as being at risk of churning.

## Conclusion

This project provided an opportunity to explore customer churn data and apply machine learning to a practical business problem.

The balanced Logistic Regression model achieved **84.21% accuracy and 89% recall** for the churn class. Although it produced more false positives than the original model, it was better at identifying customers who were likely to leave.

The findings highlight how customer complaints and usage patterns can help businesses understand churn and make more informed customer retention decisions.

## Limitations

- The dataset contains information from a single telecommunications company, so the findings may not apply to every business.
- The dataset has more customers who stayed than customers who churned.
- The model still produces incorrect predictions, so its results should not be treated as certain.
- The analysis identifies associations, not the causes of customer churn.

## Project Structure

```text
customer-churn-analysis/
│
├── data/
│   └── Customer Churn.csv
│
├── customer_churn_analysis.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/customer-churn-analysis.git
```

2. Navigate to the project folder:

```bash
cd customer-churn-analysis
```

3. Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

4. Install the required libraries:

```bash
pip install -r requirements.txt
```

5. Open `customer_churn_analysis.ipynb` in VS Code or Jupyter Notebook.

6. Run the notebook cells to reproduce the analysis and model evaluation.

