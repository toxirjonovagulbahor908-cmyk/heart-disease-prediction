# Heart Disease Prediction

Binary classification of heart disease (Absence / Presence) from 13 patient features,
with a small browser demo.

Demo: add your Netlify link here after deploying.

## Data

Kaggle Playground Series, Heart Disease (`train.csv`): 630,000 rows, 13 features and the target.
No missing values and no duplicate rows. Classes: 55.2% Absence, 44.8% Presence.
The file is not included in this repo; download it from Kaggle and put it next to the notebook.

## What the notebook does

- 80/20 stratified split (504,000 train, 126,000 test)
- Dummy baseline: accuracy 0.552, recall 0.0
- 5-fold CV on the train set for four models (scaling inside a pipeline)
- Final model: Logistic Regression, checked once on the test set
- Confusion matrix, ROC and Precision-Recall curves
- Threshold chosen from CV predictions on the train set, not on the test set
- Coefficients plot

## Results

Cross-validation on the train set:

| Model | Accuracy | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0.885 | 0.859 | 0.870 | 0.9525 |
| Random Forest | 0.880 | 0.859 | 0.865 | 0.9467 |
| Decision Tree (depth 5) | 0.859 | 0.811 | 0.838 | 0.9297 |
| HistGradientBoosting | 0.887 | 0.866 | 0.873 | 0.9544 |

Logistic Regression was chosen: it is within 0.002 ROC-AUC of the best model and its
coefficients are easy to read and can run in the browser.

Test set (126,000 rows), Logistic Regression:

| Threshold | Accuracy | Precision | Recall |
|---|---|---|---|
| 0.50 | 0.887 | 0.883 | 0.860 |
| 0.35 | 0.880 | 0.838 | 0.908 |

ROC-AUC on the test set: 0.9535.

For a medical task missing a sick patient is worse than a false alarm, so the demo uses
threshold 0.35, the largest value with CV recall of at least 0.90.

## Demo

`index.html` loads `heart.json` (scaler values and coefficients) and computes the
probability in the browser. To run it locally:

```
python -m http.server
```

then open http://localhost:8000.

## Files

- `index.html`: demo page
- `heart.json`: model parameters exported from the notebook
- `notebooks/heart_disease.ipynb`: training and evaluation

This is a study project and not medical advice.
