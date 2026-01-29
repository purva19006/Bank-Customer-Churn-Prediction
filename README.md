# Customer Churn Prediction

This project aims to predict customer churn for a subscription-based service using historical customer data. By analyzing features like usage behavior and customer demographics, we can build a model to identify customers who are likely to churn.

## Dataset

The dataset used for this project is the [Bank Customer Churn Prediction](https://www.kaggle.com/datasets/shantanudhakadd/bank-customer-churn-prediction) dataset from Kaggle. It contains information about bank customers, including their age, gender, country, credit score, and whether they have churned.

## Models

The following machine learning models are used to predict churn:

*   **Logistic Regression**: A linear model for binary classification.
*   **Random Forest**: An ensemble learning method that uses multiple decision trees.
*   **Gradient Boosting**: An ensemble learning method that builds models in a stage-wise fashion.

## Getting Started

To get started with this project, follow these steps:

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/purva19006/Bank-Customer-Churn-Prediction
    ```
2.  **Install the dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the Jupyter Notebook**:
    ```bash
    jupyter notebook "customer_churn_prediction.ipynb"
    ```

## Results

The performance of the models is evaluated using metrics such as accuracy, precision, recall, and F1-score. The results are summarized in the notebook.

