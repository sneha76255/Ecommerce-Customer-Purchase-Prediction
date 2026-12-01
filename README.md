# E-Commerce Customer Purchase Prediction

## Project Overview
This project focuses on predicting whether an e-commerce customer will purchase a product during a website session using Machine Learning.

The project is based on ShopSmart, an e-commerce company, and uses Logistic Regression, a supervised machine learning classification algorithm.

## Project Objectives
- Understand customer purchasing behaviour.
- Perform Exploratory Data Analysis (EDA).
- Handle missing values and outliers.
- Apply categorical encoding and feature scaling.
- Develop a Logistic Regression classification model.
- Evaluate model performance.
- Predict customer purchase decisions.

## Dataset
- Dataset: E-Commerce Customer Purchase Prediction
- Total Records: 10,000
- Learning Type: Supervised Learning
- ML Category: Binary Classification
- Target Variable: Purchase

Target values:
- 0 = No Purchase
- 1 = Purchase

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Excel

## Machine Learning Algorithm
**Logistic Regression**

The model predicts whether a customer is likely to purchase a product based on customer information and website browsing activities.

## Model Evaluation

| Metric | Score |
|---|---:|
| Accuracy | 70.25% |
| Precision | 72.54% |
| Recall | 87.04% |
| F1-Score | 79.13% |
| ROC-AUC | 74.00% |

Evaluation is based on a stratified 20% hold-out test set.

## Project Files
- Ecommerce_Purchase_Prediction_Analysis.xlsx
- Ecommerce_Purchase_Prediction.ipynb
- Ecommerce_Purchase_Prediction.py
- Logistic_Regression_Purchase_Model.joblib
- Ecommerce_Cleaned_Analysis_Data.csv
- Test_Set_Predictions.csv
- Ecommerce_Purchase_Prediction_Report.pdf
- Ecommerce_Purchase_Prediction_DataSet.csv
- requirements.txt

## How to Run the Project

1. Clone or download this repository.
2. Install the required dependencies:

   `pip install -r requirements.txt`

3. Keep the original dataset in the same folder as the notebook or Python script.
4. Open and run `Ecommerce_Purchase_Prediction.ipynb` in Jupyter Notebook.

Alternatively, run:

`python Ecommerce_Purchase_Prediction.py`

## Business Benefits
- Identify potential customers.
- Understand customer purchasing patterns.
- Improve marketing strategies.
- Support better customer targeting.
- Improve data-driven business decisions.

## Conclusion
This project demonstrates how Machine Learning can help e-commerce businesses understand customer behaviour and predict purchasing decisions using Logistic Regression.

## Limitations
The reported evaluation scores represent a hold-out test estimate and do not guarantee future prediction performance.
