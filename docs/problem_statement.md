# Predicting Shifts at Risk of a Near-Miss Safety Incident

**Stream:** ProcessSafety  |  **Task type:** Classification


## Background

Kelvinstone Petrochemicals tracks near-miss safety events across its production shifts and wants to intervene before an incident occurs. The EHS (Environment, Health & Safety) team needs a model predicting whether a shift will have a `near_miss_incident` (Yes/No), using shift roster data, sensor alarm logs, and PPE compliance logs.

## Your Deliverable

Build a classification model predicting `near_miss_incident` (Yes/No) for each shift using the shift roster data, sensor alarm logs, and PPE compliance logs.

## Files Provided

- `shift_roster_master.csv`
- `sensor_alarm_logs.csv`
- `ppe_compliance_logs.csv`
- `near_miss_incident_labeled.csv`
- `near_miss_incident_to_predict.csv`

All tables that share the `shift_id` column can be joined on it. Not every
file is already clean or already in the shape you need -- inspect each one
before you start modeling.

Predictions are required for every `shift_id` listed in the
`*_to_predict.csv` file (these entities have no label in the training data).

## Suggested Steps

1. Inspect `shift_roster_master`, `sensor_alarm_logs`, `ppe_compliance_logs`; find shared key `shift_id`.
2. Aggregate per-shift statistics from the repeated-measurement tables (mean/sum/count).
3. Merge aggregated features with `shift_roster_master` on `shift_id`.
4. Handle missing values (supervisor_experience_years, compliance_pct) and outliers.
5. Encode categorical columns (unit, alarm_type where relevant).
6. Min-max normalize numeric features before modeling.
7. Train a classifier for `near_miss_incident`; predict for ids in `_to_predict.csv`.
8. Report accuracy, precision/recall, and confusion matrix on a validation split.

## Notes

- At minimum, apply min-max normalization to your numeric features before
  modeling; you're welcome to also explore standardization and compare.
- Document your merge keys, cleaning decisions, and any assumptions in your
  submission.
