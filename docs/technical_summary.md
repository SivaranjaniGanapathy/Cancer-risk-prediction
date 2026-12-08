# Technical summary

## Experimental protocol

First 1,200 dataset rows; stratified 80/20 split with random state 42. StandardScaler fitted on training data; SMOTE applied to training only. Nine classifiers evaluated on the untouched holdout. Five-fold stratified CV was performed on already resampled training data, so its estimates may be optimistic.

## Saved cross-validation results

| Model | Mean accuracy | Standard deviation |
| --- | ---: | ---: |
| Logistic Regression | 0.8837 | 0.0133 |
| k-NN | 0.9216 | 0.0145 |
| SVM | 0.9152 | 0.0207 |
| Decision Tree | 0.9224 | 0.0271 |
| Random Forest | 0.9612 | 0.0084 |
| Gradient Boosting | 0.9749 | 0.0119 |
| XGBoost | 0.9709 | 0.0134 |
| LightGBM | 0.9669 | 0.0146 |
| CatBoost | 0.9846 | 0.0070 |

## Comparison with published study

The reference study and project both report 98.75% CatBoost holdout accuracy. The reference reports precision 1.0000, recall 0.9647 and F1 0.9820; the project reports 0.9881, 0.9765 and 0.9822 respectively. Equal accuracy does not establish clinical validity or superiority. The project adds training-only scaling, SMOTE, explicit feature importance and heuristic risk tiers.

## Reproducibility notes

Original notebook preserved. The CSV and model artifacts were not supplied. The notebook uses relative paths and writes three pickle files. Its confusion-matrix monkey patch may require removal if it causes recursion in a fresh runtime. LightGBM uses different settings for CV and final fitting. Standard SMOTE can interpolate encoded categorical features. The CancerHistory widget label differs from the report's personal-history description; verify the dataset definition. Use only trusted pickle files. No external validation or calibration was performed in the supplied implementation.

See the README for source attribution and the educational-use limitation.
