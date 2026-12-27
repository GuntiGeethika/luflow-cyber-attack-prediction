# Cyber Attack Prediction on LUFlow with Explainable Machine Learning

This repository contains the code for the paper **"Comparative Analysis of Classifiers for Cyber Attack Prediction on LUflow Dataset with Explainability"** (IEEE I2CT 2024): [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/10544158) | [DOI](https://doi.org/10.1109/I2CT61223.2024.10544158)

The project compares eight machine learning classifiers that label network flows as **benign**, **malicious** or **outlier**, then uses LIME and SHAP to explain the Random Forest model. Random Forest and Decision Tree performed best, both with 91% accuracy on the combined-year data.

## Dataset

- **Name:** LUFlow Network Intrusion Detection Data Set
- **Source:** [Kaggle](https://www.kaggle.com/datasets/mryanm/luflow-network-intrusion-detection-data-set)
- **Years used:** 2020, 2021 and 2022
- **Classes:** benign, malicious and outlier (a flow that could not be confirmed as malicious but does not match normal traffic)

The dataset is not included in this repository; please download it from Kaggle. The combined data used in the notebook has 1,143,750 rows, with 15 features and a `label` column.

The paper uses the data in two experiments:

- **Individual years:** binary classification (benign or malicious) with 5-fold cross-validation.
- **Combined years:** three-class classification (benign, malicious or outlier) with a 70:30 split. **This is the experiment in the notebook.**

## Method (combined data)

1. **Clean:** remove rows with missing ports, then remove duplicates.
2. **Rebalance:** undersample benign and malicious flows, and oversample outliers.

   | Class | Before | After |
   |---|---:|---:|
   | Benign | 483,214 | 392,567 |
   | Malicious | 404,909 | 355,826 |
   | Outlier | 152,623 | 221,543 |

3. **Select features:** keep `bytes_out`, `dest_port`, `num_pkts_in`, `src_port`, `total_entropy` and `duration`. The paper chose features using a correlation matrix and SelectKBest; that analysis is not in the notebook.
4. **Train and evaluate:** use a stratified 70:30 split and report accuracy, precision, recall, F1 and confusion matrices. ROC curves use a separate 80:20 split.
5. **Explain:** use LIME for individual predictions and SHAP for overall feature importance.

## Results

### Combined years, three classes

Results on the 290,981-flow test set:

| Model | Accuracy | Macro F1 | Malicious F1 | Outlier F1 |
|---|---:|---:|---:|---:|
| Random Forest | 0.91 | 0.90 | 0.88 | 0.81 |
| Decision Tree | 0.91 | 0.90 | 0.88 | 0.81 |
| XGBoost | 0.89 | 0.87 | 0.83 | 0.78 |
| LightGBM | 0.88 | 0.87 | 0.83 | 0.78 |
| CatBoost | 0.88 | 0.87 | 0.83 | 0.78 |
| Gradient Boosting | 0.85 | 0.83 | 0.79 | 0.69 |
| AdaBoost | 0.75 | 0.71 | 0.65 | 0.50 |
| Logistic Regression | 0.68 | 0.52 | 0.69 | 0.02 |

Every model except Logistic Regression scores a benign F1 of 1.00 after rounding. Most errors are between malicious and outlier flows. Random Forest also has the highest ROC AUC: 1.00 for benign, 0.98 for malicious and 0.97 for outlier.

### Individual years, two classes

These mean 5-fold accuracies are calculated from the paper's tables. The code for this experiment is not in the notebook.

| Model | 2020 | 2021 | 2022 |
|---|---:|---:|---:|
| Random Forest | 0.9995 | 0.9997 | 0.9991 |
| Decision Tree | 0.9994 | 0.9996 | 0.9988 |
| Gradient Boosting | 0.9993 | 0.9997 | 0.9991 |
| XGBoost | 0.9992 | 0.9996 | 0.9972 |
| LightGBM | 0.9994 | 0.9996 | 0.9988 |
| CatBoost | 0.9993 | 0.9997 | 0.9985 |
| AdaBoost | 0.9983 | 0.9993 | 0.9975 |
| Logistic Regression | 0.8236 | 0.8857 | 0.8564 |

### Explainability

- **SHAP:** `dest_port` contributes strongly to the benign class. The other five features also contribute to the predictions.
- **LIME:** for the flow shown in the paper, the model predicts benign with probability 1.00. `src_port`, `dest_port` and `bytes_out` contribute most.

## Running the notebook

The notebook was written with Python 3.11.

1. Install the dependencies:

   ```bash
   pip install notebook pandas numpy scikit-learn imbalanced-learn xgboost lightgbm catboost shap lime matplotlib seaborn
   ```

2. Download LUFlow from Kaggle, combine data from 2020, 2021 and 2022 into one file named `combined_data.csv`, and put it in the same folder as the notebook. The original combined file is not available, so results may differ slightly. The file needs these columns:

   ```text
   avg_ipt, bytes_in, bytes_out, dest_ip, dest_port, entropy, num_pkts_out, num_pkts_in,
   proto, src_ip, src_port, time_end, time_start, total_entropy, label, duration
   ```

3. Open the notebook and run the cells in order:

   ```bash
   jupyter notebook Code.ipynb
   ```

Run `import numpy as np` first, because one cell uses `np` before the notebook imports it. Training on the full data is slow, and SHAP on the full test set can take very long; pass a small sample of `X_test` to SHAP for a quicker run.

## Limitations

- Outliers are oversampled before the train/test split, so copies of the same flow can appear in both sets. This can make the scores, especially for outliers, look better than they would on unseen data. Resampling only the training set would avoid this.
- Resampling has no fixed random seed, so results may vary slightly between runs.
- Logistic Regression was trained on unscaled features and did not converge.
- Source and destination ports are used as numeric features, so the models may not transfer well to other networks.

## Citation

```bibtex
@inproceedings{gunti2024luflow,
  author    = {Gunti, Geethika and Sree, Kuruva Divya and Gupta, Deepa},
  title     = {Comparative Analysis of Classifiers for Cyber Attack Prediction on LUflow Dataset with Explainability},
  booktitle = {2024 IEEE 9th International Conference for Convergence in Technology (I2CT)},
  address   = {Pune, India},
  year      = {2024},
  doi       = {10.1109/I2CT61223.2024.10544158}
}
```

## Authors

Geethika Gunti, Kuruva Divya Sree and Deepa Gupta, Amrita Vishwa Vidyapeetham
