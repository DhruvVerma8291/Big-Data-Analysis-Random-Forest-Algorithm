# Custom Random Forest Implementation (From Scratch)

## 📌 Overview
This project implements a **Random Forest classifier from scratch using Python**, without relying on scikit-learn’s tree or forest models. It demonstrates the core concepts behind decision trees, ensemble learning, and majority voting.

## 🧠 Key Concepts Implemented
- Decision Tree using Gini Impurity
- Information Gain–based feature splitting
- Recursive tree construction
- Bootstrap sampling (bagging)
- Ensemble prediction using majority voting

## 📊 Dataset
- **Wine Dataset** from `sklearn.datasets`
- Multi-class classification problem
- Uses multiple numerical features

## ⚙️ Implementation Details
- `DecisionTree` class builds trees recursively
- `RandomForest` class trains multiple trees on bootstrapped samples
- Predictions are aggregated using majority voting
- Model performance is evaluated using accuracy
- Effect of `max_depth` on accuracy is visualized

## 📈 Experiments
- Comparison of Random Forest models with different tree depths
- Plot of validation accuracy vs `max_depth`
- Identification of the best depth for the dataset

## 🚀 Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- scikit-learn (for dataset & evaluation only)

## 📌 Author
Dhruv Verma
