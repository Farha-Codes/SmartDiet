# Model and Algorithm Evaluation

## Summary

SmartDiet contains three distinct components that should not be conflated:

1. An evaluated diabetes screening classifier based on a public NHANES extract; it is a screening estimate, not a diagnosis.
2. A lifestyle-to-BMI regression experiment that failed its deployment threshold and is not deployed.
3. A multi-nutrient deficiency demo engine trained from synthetic, rule-generated data (or an explicit transparent rule fallback when its model artifact is unavailable). It has no valid clinical performance estimate.

None of these results establishes safety or clinical utility for an individual.

## Held-out evaluation: diabetes screening classifier

Source: `ml/artifacts/diabetes-screen-20261121-logistic-regression-93ddf5f5/report.json`.

| Item | Recorded result |
| --- | --- |
| Dataset rows | 10,000 in source file; 4,653 adult rows used after filtering and participant de-duplication |
| Features | Age, BMI, sleep hours, alcohol, gender, physical activity and smoking |
| Split | Train 2,791 / validation 931 / test 931 |
| Selected model | Logistic Regression |
| Test ROC-AUC | 0.758 |
| 95% ROC-AUC interval | 0.711-0.801 |
| Test PR-AUC | 0.295 |
| Test Brier score after validation-set sigmoid calibration | 0.094 |
| Prevalence-only baseline Brier score | 0.103 |
| Test positive prevalence | Approximately 11.7% |
| Deployment registry | Marked deployed under the recorded rule of test ROC-AUC at least 0.7 and Brier better than the prevalence baseline |

The model is only intended as a broad risk-screening estimate using the recorded features. A higher-band estimate has limited sensitivity (0.394) and positive predictive value (0.319) in the reported test set, so a lower estimate must not be interpreted as ruling out disease. The stored report is the source for exact figures and the dataset fingerprint.

## Held-out evaluation: lifestyle-to-BMI regression

Source: `ml/artifacts/bmi-lifestyle-20261121-decision-tree-2ef09ac0/report.json`.

The selected Decision Tree achieved test RMSE 6.337, MAE 4.851 and R-squared -0.003, versus the training-mean baseline RMSE 6.329. The deployment rule requires test R-squared of at least 0.2; the model is explicitly not deployed. The features do not explain held-out BMI variation adequately.

## Deficiency engine: demo only, no clinical evaluation

`ml/smartdiet_ml/deficiency.py` defines ten outputs (iron, vitamins D/B12/C/A, calcium, protein, fibre, zinc and magnesium). Its training generator creates 6,000 reproducible synthetic records and derives labels from hand-authored relationships among dietary intake, symptoms and blood status. Such labels are not measured patient outcomes, and no train/validation/test evaluation against clinical ground truth exists.

When a trained artifact is available, the implementation can run a multi-output Random Forest. SHAP TreeExplainer receives the same standardized features as the model and returns the five largest pre-blood input contributions per nutrient; lab inputs are held neutral and are explained separately through the Bayesian update. When SHAP is unavailable, the endpoint marks its explanation as sensitivity-based. When no trained artifact is available, it returns an explicit auditable rule fallback. Blood status is applied once to an estimate made without blood features: low uses a fixed likelihood ratio of 2.2, in-range uses 0.72, and above-range uses 1.0 (no increase). These are illustrative rules, not empirically calibrated Bayesian likelihoods. The API returns the prior, odds, status, likelihood ratio, and posterior for explanation; the screen also shows logged intake versus app targets, symptom inputs, score factors, and food-based next steps. Confidence bands are based on distance from a 50% estimate and are not calibrated clinical confidence. Nutrients not tracked in the diary are explicitly marked as missing data, including the demo model's zero placeholder. The API disclaimer and model limitations must remain visible.

**No performance metric, calibration claim, confidence label or SHAP output from this demo should be used as evidence of clinical validity.** No WHO/NHANES deficiency labels or published clinical outcomes are used to train it.

## Reproducibility and gaps

- Artifact report files include split sizes, selected metrics, a dataset SHA-256, feature importance method and environment versions.
- The deficiency training script is `ml/train_deficiency.py`; its training data are generated, not sourced from participants.
- Before clinical use, obtain suitable approved data, pre-register evaluation criteria, validate external cohorts, evaluate calibration and subgroup performance, and have qualified clinicians review the thresholds and product behavior.
- Keep unavailable/failed models explicit. Do not silently substitute synthetic data for clinical evidence.
