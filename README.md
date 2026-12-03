FraudShield-ML

Credit Card Fraud Detection using Machine Learning

 Overview

FraudShield-ML is a machine learning project developed to identify fraudulent credit card transactions using Logistic Regression.

The project analyses transaction data, handles class imbalance through random undersampling, and classifies transactions as legitimate or fraudulent.

 Problem Statement

Credit card fraud is a major concern in digital financial transactions. Detecting fraudulent activities is challenging because legitimate transactions significantly outnumber fraudulent transactions.

This project uses machine learning to identify suspicious transactions and distinguish fraudulent activities from normal transactions.

 Technologies Used

- Python – Programming language
- Pandas – Data loading and manipulation
- NumPy – Numerical operations
- Scikit-learn – Machine learning and model evaluation
- Google Colab – Development environment

Dataset

The project uses a credit card transaction dataset containing two classes:

- Class 0: Legitimate transactions
- Class 1: Fraudulent transactions

The dataset is highly imbalanced, with legitimate transactions significantly outnumbering fraudulent transactions.

To address this, random undersampling is performed by selecting 492 legitimate transactions to match the 492 fraudulent transactions.

This creates a balanced dataset of 984 transactions for model training and evaluation.

 Project Workflow

1. Data Loading: Load the credit card transaction dataset using Pandas.
2. Data Exploration: Examine dataset information, missing values and statistical measures.
3. Class Analysis: Separate legitimate and fraudulent transactions.
4. Handling Class Imbalance: Apply random undersampling to balance the transaction classes.
5. Feature Selection: Separate input features and target variable.
6. Train-Test Split: Divide the balanced dataset into 80% training data and 20% testing data.
7. Model Training: Train a Logistic Regression classifier using Scikit-learn.
8. Model Evaluation: Evaluate the model using training and testing accuracy.

Machine Learning Algorithm

Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for binary classification.

In this project, it predicts whether a credit card transaction is:

- Legitimate
- Fraudulent

Model Evaluation

The model performance is evaluated using:

- Training Accuracy
- Testing Accuracy

The actual evaluation results are available in the Jupyter Notebook.

Project Structure

FraudShield-ML/
│
├── data/
│   └── creditcard.csv.zip
│
├── Credit_Card_Fraud_Detection.ipynb
│
├── README.md
│
└── .gitignore

Future Improvements

- Experiment with additional classification algorithms such as Random Forest.
- Explore advanced techniques for handling imbalanced datasets.
- Evaluate model performance using Precision, Recall, F1-score and Confusion Matrix.
- Develop an interactive interface for fraud detection.
- Improve model performance through feature scaling and hyperparameter tuning.

Project Information

- Project Name: FraudShield-ML
- Domain: Machine Learning
- Algorithm: Logistic Regression
- Language: Python
- Platform: Google Colab

---

Developed as a Machine Learning project.
