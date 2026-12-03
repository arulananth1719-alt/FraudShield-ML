# FraudShield-ML

Credit Card Fraud Detection Using Machine Learning

### Overview

FraudShield-ML is a machine learning project developed to detect fraudulent credit card transactions using Logistic Regression.

The project focuses on identifying suspicious transactions in a highly imbalanced dataset. It uses random undersampling to handle class imbalance, feature scaling to improve model training, and validation-based threshold selection to achieve high fraud detection recall.

### Problem Statement

Credit card fraud is a major challenge in digital financial transactions. Detecting fraudulent activities is difficult because legitimate transactions significantly outnumber fraudulent transactions.

This project uses machine learning to distinguish legitimate transactions from fraudulent ones while focusing on identifying as many fraudulent transactions as possible.

### Technologies Used

* Python – Programming language

* Pandas – Data loading and manipulation

* NumPy – Numerical operations

* Scikit-learn – Machine learning and model evaluation

* Matplotlib – Data visualization

* Seaborn – Confusion matrix visualization

* Google Colab – Development environment

### Dataset

The project uses the Credit Card Fraud Detection Dataset available on Kaggle.

Source: [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud?utm_source=chatgpt.com)

Dataset details:

* Total transactions: 284,807

* Legitimate transactions: 284,315

* Fraudulent transactions: 492

* Total features: 30

* Target variable: Class

The dataset contains anonymized transaction features along with transaction amount and time.

The dataset is not included in this repository due to its size. Download it from Kaggle before running the notebook.

### Project Workflow

* Data Loading: Load the credit card transaction dataset using Pandas.

* Data Exploration: Examine dataset information, missing values and statistical measures.

* Class Distribution Analysis: Identify the imbalance between legitimate and fraudulent transactions.

* Feature and Target Separation: Separate input features and the target variable.

* Data Splitting: Divide the dataset into training, validation and testing sets using stratified sampling.

* Handling Class Imbalance: Apply random undersampling only to the training data to create a balanced dataset.

* Feature Scaling: Apply StandardScaler to standardize the features.

* Model Training: Train a Logistic Regression classifier.

* Threshold Optimization: Select a classification threshold using validation data, targeting at least 90% fraud recall while maximizing precision.

* Model Evaluation: Evaluate the final model using multiple classification metrics and performance visualizations.

### Machine Learning Algorithm

### Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for binary classification.

In this project, it predicts whether a credit card transaction is:

* 0 – Legitimate Transaction

* 1 – Fraudulent Transaction

### Handling Class Imbalance

Since fraudulent transactions represent a very small proportion of the dataset, random undersampling is applied to the training data.

This balances the two transaction classes without modifying the validation and testing datasets.

### Classification Threshold Optimization

Instead of relying on the default classification threshold of 0.5, the project selects a threshold using validation data.

The selected threshold aims to achieve at least 90% recall while maximizing precision.

### Model Evaluation

The Logistic Regression model is evaluated using the following metrics:

* Accuracy

* Precision

* Recall

* F1-Score

* ROC-AUC

* PR-AUC

### Final Model Performance

| Evaluation Metric | Score  |
| ----------------- | ------ |
| Accuracy          | 98.88% |
| Precision         | 12.38% |
| Recall            | 90.82% |
| F1-Score          | 21.79% |
| ROC-AUC           | 99.13% |
| PR-AUC            | 76.27% |

### Confusion Matrix

|                   | Predicted Legitimate | Predicted Fraud |
| ----------------- | -------------------- | --------------- |
| Actual Legitimate | 56,234               | 630             |
| Actual Fraud      | 9                    | 89              |

The model successfully identifies approximately 91% of fraudulent transactions in the test dataset.

Although the model achieves high recall, its precision indicates that some legitimate transactions are incorrectly flagged as fraudulent. This highlights the trade-off between detecting fraud and minimizing false alarms.

### Performance Visualizations

The notebook includes:

* Confusion Matrix Heatmap

* ROC Curve

* Precision-Recall Curve

These visualizations provide additional insights into the classification performance of the model.

### Project Structure

The dataset is stored separately and is not included in the GitHub repository.

### Project Structure

FraudShield-ML/

Credit_Card_Fraud_Detection.ipynb

README.md

.gitignore

### Future Improvements

* Experiment with advanced classification algorithms such as Random Forest and XGBoost.

* Explore SMOTE and other imbalanced learning techniques.

* Improve precision while maintaining high fraud detection recall.

* Perform hyperparameter tuning.

* Develop an interactive fraud detection dashboard.

* Explore real-time credit card fraud detection.

### Project Information

* Project Name: FraudShield-ML

* Domain: Machine Learning

* Algorithm: Logistic Regression

* Language: Python

* Platform: Google Colab

* Project Type: Binary Classification

Developed as a Machine Learning project.
