# Workplace Safety Risk Prediction

Near-miss incidents can reveal potential safety issues in a manufacturing plant, even when no injury or damage occurs. This project investigates whether shift roster information, sensor alarms and personal protective equipment (PPE) compliance records can help identify production shifts associated with a higher risk of a near miss.

The data is combined at shift level and several classification algorithms are compared. Since near-miss cases form a minority of the dataset, model performance is assessed using precision, recall and F1-score as well as accuracy.

The project uses synthetic petrochemical plant data.

## Dataset

| File | Rows | Description |
| --- | ---: | --- |
| `shift_roster_master.csv` | 334 | Production unit, supervisor experience and crew size |
| `sensor_alarm_logs.csv` | 1,660 | Alarm types and severity scores |
| `ppe_compliance_logs.csv` | 997 | PPE compliance measurements |
| `near_miss_incident_labeled.csv` | 284 | Known near-miss outcomes |
| `near_miss_incident_to_predict.csv` | 50 | Shifts requiring predictions |

The datasets share the `shift_id` key. Of the 284 labelled shifts, 78 (27.5%) have a near-miss outcome.

## Methodology

- Filled missing supervisor experience and PPE compliance values with their medians; removed 21 alarm readings with negative severity.
- Aggregated severity scores, alarm counts by type and PPE compliance measurements for each shift. Treated missing alarm aggregates as zero recorded alarm activity.
- Joined the feature tables and outcome labels on `shift_id`.
- Used a stratified 80/20 split (227 training, 57 validation), one-hot encoded production units and fitted MinMaxScaler on training data.
- Compared six classifier families, using manual tuning and five-fold GridSearchCV with positive-class F1 scoring for applicable models.

## Model comparison

Selected configurations from the original validation results:

| Model | Accuracy | Near-miss precision | Near-miss recall | Near-miss F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression (selected) | 75.4% | 57.1% | 50.0% | 0.533 |
| Logistic Regression (grid) | 71.9% | 50.0% | 56.3% | 0.529 |
| Decision Tree | 63.2% | 36.8% | 43.8% | 0.400 |
| Bagging (manual) | 75.4% | 58.3% | 43.8% | 0.500 |
| Random Forest (manual) | 77.2% | 100% | 18.8% | 0.316 |
| SVM (linear) | 73.7% | 52.9% | 56.3% | 0.545 |
| SVM (grid) | 70.2% | 47.6% | 62.5% | 0.541 |
| Gaussian Naive Bayes | 71.9% | 50.0% | 12.5% | 0.200 |

![Accuracy and recall comparison](images/model_comparison.png)

The original project retained class-balanced Logistic Regression (C=0.3) as a compromise between accuracy and near-miss detection. Random Forest had higher accuracy but detected only 3 of 16 near misses; SVM detected more than Logistic Regression, at the cost of more false alarms. An always-No predictor would achieve 71.9% accuracy on this split but miss every near miss.

![Logistic Regression confusion matrix](images/confusion_matrix.png)

The selected model correctly identified 8 of 16 near misses and missed the other 8. It also flagged 6 shifts without a near miss.

## Predictions

The selected model produces a Yes/No classification for each of the 50 requested shifts. The included CSV contains 16 Yes and 34 No predictions (not verified outcomes).

## Repository structure

```text
├── data/          # Original CSV files
├── docs/          # Project brief
├── images/        # Model evaluation charts
├── notebooks/     # Classification notebook
├── outputs/       # Prediction CSV
├── requirements.txt
└── README.md
```

## Run locally

From the repository root:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open [the notebook](notebooks/near_miss_classification.ipynb) and run all cells. The notebook generates predictions and local model/scaler pickle files. The pickle files are excluded from Git.

The packaging revision restores an aggregation cell that was incorrectly marked as Markdown, defines the cross-validation splitter, and applies the same one-hot encoding to prediction data as training data. Preprocessing, selected-model training and prediction were rerun successfully; the original grid-search outputs are retained without rerunning the full searches.

## Limitations

- The data does not identify when a prediction would be made relative to an incident. Alarm and PPE records may contain information recorded later than the intended prediction time.
- Median imputation uses the full dataset, and scaling precedes cross-validation. Both should be fitted within training folds for a stricter evaluation.
- The validation split was used in model selection and has only 16 positive cases; there is no independent test set. The results do not establish real-world performance.
- The model misses half of the near misses in the validation set. It is an exploratory analysis and is not suitable as a substitute for established safety procedures or safety-critical monitoring.

**Tools:** Python, Pandas, NumPy, scikit-learn, Matplotlib, Jupyter Notebook.
