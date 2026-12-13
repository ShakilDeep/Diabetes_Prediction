# Diabetes Prediction

Predicts diabetes from eight diagnostic measurements such as glucose, BMI and age.

## How it works

- Data: `Data/diabetes.csv` (768 records)
- Features are standardised
- Model: support vector machine with a linear kernel

## Result

78% accuracy on a held-out 20% test split (154 records).

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "Diabetes_Prediction.ipynb"
```
