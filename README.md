# Credit Card Fraud Detection using Machine Learning

A machine learning project to detect fraudulent credit card transactions using classification models.

## Models Used
- Logistic Regression
- Random Forest
- XGBoost

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Dataset
The dataset used is the **Credit Card Fraud Detection** dataset from Kaggle:

https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Place `creditcard.csv` inside the `data/` folder before running the notebook.

## Run

```bash
pip install -r requirements.txt
```

Then open:

```
notebooks/exploration.ipynb
```

and run all cells.

## Results
The project compares Logistic Regression, Random Forest, and XGBoost using Precision, Recall, F1-score, ROC-AUC, and Confusion Matrix to identify the best-performing fraud detection model.
