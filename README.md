# credit-card-fraud-detection
Machine learning project featuring EDA, class imbalance handling with SMOTE, and fraud detection using Random Forest.
# Project Overview
This project aims to detect fradulent transactions using machine learning techniques. As the dataset was highly imbalanced, multiple approaches were evaluated to improve fraud detection.
# Problem Identification
Credit card fraud is a significant challenge for financial institutions, resulting in financial losses and security concerns for customers. Since fraudulent transactions represent only a very small fraction of all transactions, detecting them accurately is a challenging machine learning problem.
# Objective
The objective of this project is to build a fraud detection system capable of identifying fraudulent credit card transactions while dealing with severe class imbalance in the dataset.
# Dataset
The project uses the Credit Card Fraud Detection dataset, which contains anonymized transaction features and labels indicating whether a transaction is fraudulent or legitimate.
# Workflow
1. Dataset loading
2. Exploratory data analysis
3. Data preprocessing
4. Training test set split
5. Feature scaling
6. Logistic Regression
7. Random Forest
8. Random Forest weight balanced
9. Handling data imbalance using SMOTE (Synthetic Minority Oversampling Technique)
10. Model Evaluation
 # Models Evaluated
1. Logistic Regression
2. Random Forest
3. Random Forest with Class Weight Balancing
4. Random Forest with SMOTE
# Evaluation Metrics
1. Precision
2. Recall
3. F1-Score
4. Confusion Matrix
# Comparison Table
For logistic regression-
fraud recall = 0.67  fraud precision = 0.89  fraud F1 score = 0.76
For Random forest-
fraud recall = 0.78  fraud precision = 0.94  Fraud F1 score = 0.85
For RF + SMOTE-
fraud recall = 0.85  fraud precision = 0.89  Fraud F1 score = 0.87
For RF + Balanced-
fraud recall = 0.79  fraud precision = 0.97  fraud F1 score = 0.86
So, the winner is RF + SMOTE with f1 score of 0.87
# Key Findings
1. The dataset was highly imbalanced.
2. SMOTE helped improve fraud detection performance.
3. Random Forest combined with SMOTE achieved the best results.
4. Feature importance analysis identified the most influential variables in fraud prediction.
# Technologies Used
1.Python
2. Pandas
3. NumPy
4. Scikit-learn
5. Imbalanced-learn (SMOTE)
6. Jupyter Notebook
# Future Improvements
Hyperparameter Tuning
XGBoost Implementation
Deep Learning Approaches
