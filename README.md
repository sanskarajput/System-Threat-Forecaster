# System Threat Forecaster

Can antivirus settings, operating system details and hardware characteristics help predict whether a machine reported malware? This project compares five classifiers on antivirus telemetry from 100,000 machines in the [System Threat Forecaster dataset](https://www.kaggle.com/competitions/System-Threat-Forecaster/data).

**AdaBoost achieved 59.96% validation accuracy**, up from 51.81% for logistic regression. LightGBM finished just nine correct predictions behind AdaBoost across 15,000 validation machines.

[Explore the analysis and model comparisons in the Jupyter notebook](notebook.ipynb)

## What the models predict

Each record describes a single machine. The target indicates whether its antivirus software reported malware. A value of `1` means a detection was recorded. A value of `0` means no detection was recorded, which does not guarantee the machine was malware-free.

## Technologies used

| Technology | Role in the project |
| --- | --- |
| Python and Jupyter Notebook | Combine executable analysis, visualizations and model results in one notebook |
| pandas and NumPy | Load telemetry, summarize features, build contingency tables and transform version strings |
| Matplotlib and Seaborn | Visualize category frequencies and associations with malware detection |
| SciPy | Run chi-square tests of independence |
| scikit-learn | Build preprocessing pipelines, train baseline models and AdaBoost, tune hyperparameters and evaluate predictions |
| LightGBM and XGBoost | Train and compare two gradient-boosted tree classifiers |

## Methodology

### 1. Data exploration and statistical analysis

The notebook randomly splits 100,000 labeled machines into 85,000 for training and 15,000 for validation. It uses a fixed random seed of 42 so the split can be reproduced.

The analysis profiles missing values, distinct values and the frequency of the most common value in each column. It separates constant features from those where a single value accounts for at least 90% of observations. This distinction helps identify settings that vary across very few machines.

For selected categorical features, including processor architecture and real-time protection state, the notebook compares category counts across the two target classes. A **chi-square test** checks for evidence of an association with malware detection. **Cramer's V** measures the strength of that association. The analysis also reports the percentage of cells with expected counts below five to flag sparse tables where the test may be less reliable.

### 2. Feature engineering and preprocessing

A scikit-learn `Pipeline` uses `ColumnTransformer` to apply different transformations to different groups of features.

| Step | Implementation |
| --- | --- |
| Column selection | Drop 37 fields, including `MachineID`, location identifiers, antivirus version strings and update dates. |
| Missing values | Fill 15 fields with their most frequent value. Use the mean for system volume capacity and the median for physical RAM. |
| OS version extraction | Extract the major version from `OSVersion` and map it to a numeric code. |
| Ordinal encoding | Assign fixed category orders to platform type, processor architecture and OS subrelease. |
| One-hot encoding | Convert 14 categorical fields, including disk type, OS edition and update preferences, into binary indicators. Ignore unseen categories during prediction. |
| Standardization | Center and scale six measurements covering storage, memory, screen size and resolution. |
| Feature selection | Apply `VarianceThreshold` after transformation to remove features with variance at or below 0.02. |

### 3. Model training and selection

Logistic regression provides a linear baseline. A decision tree tests whether splitting on combinations of features improves predictions. AdaBoost, LightGBM and XGBoost extend the comparison to ensembles that build trees sequentially.

The notebook uses `GridSearchCV` to evaluate 38 hyperparameter combinations across five classifiers.

| Classifier | Parameters explored | Combinations |
| --- | --- | ---: |
| Logistic regression | Maximum solver iterations | 4 |
| Decision tree | Maximum tree depth | 4 |
| AdaBoost | Number of estimators and learning rate | 9 |
| LightGBM | Maximum tree depth, number of estimators and learning rate | 18 |
| XGBoost | Number of estimators | 3 |

Each combination runs through five-fold cross-validation. In each round, the pipeline learns imputation values, one-hot categories, scaling statistics and variance filters from four folds, then scores predictions on the fifth. This keeps the held-out fold out of those calculations.

### 4. Evaluation

For each classifier, the search selects the combination with the highest mean accuracy and refits the pipeline on all 85,000 training machines. The notebook then compares the five fitted models on the same 15,000 validation machines. Confusion matrices and class-level precision, recall and F1 scores show which errors contribute to overall accuracy.

## Model performance

Accuracy measures the percentage of machines classified correctly. The table shows the results recorded in the notebook.

| Classifier | Mean cross-validation accuracy | Validation accuracy |
| --- | ---: | ---: |
| AdaBoost | 59.83% | **59.96%** |
| LightGBM | **60.21%** | 59.90% |
| XGBoost | 59.97% | 59.47% |
| Decision tree | 58.92% | 59.13% |
| Logistic regression | 51.78% | 51.81% |

The notebook selected LightGBM for its leading cross-validation accuracy. On the validation set, it correctly identified 4,873 of 7,637 machines with recorded detections, giving **63.8% recall** for the positive class. It also flagged 3,251 machines with no recorded detection.

## Limitations

The ordinal encoding assumes a fixed risk ordering for platforms, processors and OS releases. The random split also measures performance on machines drawn from the same dataset. A time-based evaluation would help assess whether the model generalizes to newer software releases and antivirus signatures.
