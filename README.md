# Cancer Risk Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-ML-3776AB?logo=python&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-Classification-16803C)
![Models](https://img.shields.io/badge/Models-9-475569)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A comparative machine learning study of binary cancer diagnosis labels using structured lifestyle and genetic risk factors, with class balancing, feature importance analysis and an interactive notebook prototype.

[Analysis notebook](notebooks/cancer_risk_prediction.ipynb) · [Technical summary](docs/technical_summary.md)

## Project at a glance

| Dataset | Modelling | Evaluation |
| --- | --- | --- |
| 1,200 of 1,500 records | Nine classifiers | 98.75% CatBoost test accuracy |
| Eight input features | StandardScaler and SMOTE | 98.22% F1-score |
| 960 training / 240 test | Five-fold stratified CV | Feature importance and confusion matrices |

## Project objective

Explore how supervised classification algorithms perform on structured lifestyle and genetic risk variables. This academic Phase-I project reproduces and extends a published experimental workflow. It predicts dataset diagnosis labels, not an individual's future cancer incidence, and is not a clinically validated screening or diagnostic tool.

## Dataset

Source: R. El Kharoua (2024), [Cancer Prediction Dataset](https://doi.org/10.34740/KAGGLE/DSV/8651738). The notebook uses the first 1,200 rows of `The_Cancer_data_1500_V2.csv`: 774 negative and 426 positive diagnosis labels. The CSV is not bundled; obtain it from the source under its applicable terms and place it in the notebook working directory. The dataset provenance and licence have not been independently verified here.

| Feature | Description |
| --- | --- |
| Age | Age |
| Gender | Encoded gender |
| BMI | Body mass index |
| Smoking | Encoded smoking status |
| GeneticRisk | Encoded genetic risk level |
| PhysicalActivity | Physical activity |
| AlcoholIntake | Alcohol intake |
| CancerHistory | Encoded cancer history |
| Diagnosis | Binary target (0 or 1) |

## Machine learning workflow

```mermaid
flowchart TD
 A[Dataset] --> B[Quality checks and EDA]
 B --> C[Stratified 80/20 split]
 C --> D[Training data: fit scaler and apply SMOTE]
 C --> E[Test data: transform with training scaler]
 D --> F[Train nine classifiers and cross-validation]
 F --> G[Holdout evaluation]
 E --> G
 G --> H[CatBoost feature importance]
 H --> I[Save model and notebook predictor]
```

Training class counts change from 619/341 to 619/619 after SMOTE. The holdout is not resampled. Cross-validation in the original notebook occurs after scaling and SMOTE; this can inflate CV scores and should be improved by fitting preprocessing within each fold.

## Results

Saved notebook results on the 240-record holdout (not independently rerun).

| Model | Accuracy | Precision | Recall | F1-score |
| --- | ---: | ---: | ---: | ---: |
| CatBoost | **98.75%** | 98.81% | 97.65% | **98.22%** |
| XGBoost | 98.33% | 97.65% | 97.65% | 97.65% |
| LightGBM | 97.92% | 98.78% | 95.29% | 97.01% |
| Gradient Boosting | 97.50% | 95.40% | 97.65% | 96.51% |
| Random Forest | 95.83% | 96.30% | 91.76% | 93.98% |
| Decision Tree | 94.58% | 91.86% | 92.94% | 92.40% |
| k-NN | 93.33% | 87.91% | 94.12% | 90.91% |
| SVM | 90.00% | 82.11% | 91.76% | 86.67% |
| Logistic Regression | 85.42% | 75.00% | 88.24% | 81.08% |

![CatBoost confusion matrix](images/catboost_confusion_matrix.png)

CatBoost classified 237 of 240 records correctly (154 true negatives, 83 true positives, one false positive and two false negatives).

## Feature importance

CancerHistory, GeneticRisk and Gender have the highest CatBoost importance scores. These describe model associations rather than causal medical risk factors.

![Feature importance](images/feature_importance.png)

<details>
<summary>Additional evaluation and exploratory visualizations</summary>

![All confusion matrices](images/all_confusion_matrices.png)
![Correlation matrix](images/correlation_matrix.png)
![Continuous distributions](images/continuous_distributions.png)
![Boxplots](images/boxplots.png)
![Categorical distributions](images/categorical_distributions.png)

</details>

## Interactive prototype

The notebook uses ipywidgets to accept eight inputs and display a predicted label, model score, confidence and low/moderate/high tier. The tiers are heuristic and scores are not calibrated clinical probabilities. The original interface labels CancerHistory as Family History; the source definition should be verified before interpreting this input. No public deployment is included.

## Repository structure

```text
cancer-risk-prediction/
├── notebooks/cancer_risk_prediction.ipynb
├── images/
├── docs/technical_summary.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Limitations and future work

- Single small dataset; no external clinical validation or verified real-world generalizability.
- Move scaling and resampling inside CV folds; consider categorical-aware resampling and consistent model settings across evaluations.
- Verify dataset provenance and feature definitions; evaluate calibration and subgroup performance.
- The original notebook and saved outputs are preserved; dependencies are unpinned and execution has not been retested. Model pickle files are generated by the notebook, not bundled.

## Acknowledgements and references

Collaborative B.Tech. Project Phase-I, SASTRA Deemed to be University (2026–27), by Sivaranjani G and Shakti Sivakumar, under the guidance of Dr. Sumathi M.

- Ahmed, M. A., AbdelMoety, A., & Soliman, A. M. A. (2025). Predicting cancer risk using machine learning on lifestyle and genetic data. *Scientific Reports*, 15, 30458. https://doi.org/10.1038/s41598-025-15656-8
- El Kharoua, R. (2024). Cancer Prediction Dataset. https://doi.org/10.34740/KAGGLE/DSV/8651738

For educational and research demonstration only; not for medical decision-making.
