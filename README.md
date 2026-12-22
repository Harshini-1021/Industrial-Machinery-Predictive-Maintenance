# Industrial Machinery Predictive Maintenance

Predicts the Remaining Useful Life (RUL, in hours) of industrial machines from sensor and operating data.

## Dataset
[Industrial Machinery - Failure, Health Score & RUL](https://www.kaggle.com/datasets/ramesh6996/industrial-machinery-failure-health-score-and-rul): 50,000 records, 22 columns

## Approach
- Data cleaning and exploratory analysis
- One-hot encoding, 80/20 train-test split
- Random Forest Regressor (100 trees)

## Results
| Metric | Value |
|---|---|
| R² | 0.886 |
| MAE | 90.46 hours |

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn
