[Türkçe](README.md)

# Online Shoppers Purchase Intention Prediction

A Python binary classification project that predicts whether an e-commerce website visitor will complete a purchase (`Revenue`: `0` no purchase, `1` purchase) based on session behavior.

## Files

- `online_shoppers_projesi.ipynb`: Complete notebook containing data preparation, modeling, evaluation metrics, and plots
- `online_shoppers_intention.csv`: Dataset used in the project

## Dataset

Based on the [Online Shoppers Purchasing Intention Dataset](https://www.kaggle.com/datasets/imakash3011/online-shoppers-purchasing-intention-dataset) (UCI, Sakar & Kastro, 2018).

- Raw size: 12,330 rows, 18 columns
- After removing 125 exact duplicates: 12,205 rows, 0 missing values
- Positive class (`Revenue = 1`) accounts for ~15.6% of sessions

## Workflow

Built in Python using `pandas`, `numpy`, `scikit-learn`, `xgboost`, and `matplotlib`:

- Duplicate removal and binary encoding (`Revenue`, `Weekend` mapped to 0/1)
- Preprocessing via `Pipeline` and `ColumnTransformer` (`StandardScaler` for numerical features, `OneHotEncoder` for categorical features)
- Hyperparameter tuning and validation with `StratifiedKFold` and `GridSearchCV`
- Model comparison on the same test split: Majority Baseline, Logistic Regression, Random Forest, and XGBoost
- Error analysis with confusion matrix, ROC / Precision-Recall curves, and permutation feature importance

## Test Set Results

Because purchases are the minority class, evaluation focused on F1-score, Recall, ROC-AUC, and Average Precision (PR-AUC) rather than Accuracy alone:

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Majority Baseline | 0.8435 | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 0.1565 |
| Logistic Regression | 0.6440 | 0.2760 | 0.7853 | 0.4084 | 0.7583 | 0.3339 |
| Random Forest | 0.7120 | 0.3078 | 0.6728 | 0.4224 | 0.7836 | 0.3621 |
| XGBoost | 0.6907 | 0.3014 | 0.7408 | 0.4285 | 0.7899 | 0.3770 |

- **Random Forest** was selected based on training cross-validation F1, while **XGBoost** achieved the highest test F1 (0.4285) and ROC-AUC (0.7899).
- Permutation importance showed `ExitRates`, `Month`, `ProductRelated_Duration`, `VisitorType`, and `BounceRates` as the strongest predictors.

## How to Run

1. Keep `online_shoppers_projesi.ipynb` and `online_shoppers_intention.csv` in the same directory.
2. Install dependencies if needed:
   ```bash
   pip install pandas numpy scikit-learn xgboost matplotlib
   ```
3. Open the notebook in Jupyter or VS Code and run all cells in order.
