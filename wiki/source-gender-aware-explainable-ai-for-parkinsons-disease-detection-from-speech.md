# Gender-Aware Explainable AI for Parkinson's Disease Detection from Speech: A Speaker-Level Re-evaluation with Bias Mitigation

**Last updated:** 2026-12-13

## Overview

This paper critically re-examines an earlier study on using AI to detect Parkinson's disease (PD) from speech, which had received a best paper award. The core finding is that the original evaluation methodology was flawed by splitting recordings instead of speakers, leading to inflated performance metrics and masking significant gender bias. The study then proposes and evaluates methods to mitigate this bias and improve the fairness and explainability of PD detection models.

## Key Findings

*   **Flawed Evaluation Methodology:** The original study's accuracy of 0.885 was achieved by splitting recordings, not speakers, resulting in 85.5% of test recordings coming from speakers also present in the training data. This leads to an overestimation of model performance.
*   **Speaker-Level Performance Drop:** When re-evaluated at the speaker level, the average accuracy dropped to 0.829 across ten model families, including the original XGBoost model.
*   **Significant Gender Bias:** A critical bias was identified: healthy men were more likely to be misclassified as having PD (lower specificity), and PD was more often missed in women. This bias is linked to speech features strongly predicting sex (AUC 0.962).
*   **Performance Discrepancies:** Healthy men received higher PD scores than healthy women, contributing to the observed misclassification rates.
*   **Bias Mitigation Effectiveness:** Among eleven tested strategies, **sex-conditional feature standardization** proved effective. It reduced the equalized-odds difference from 0.170 to 0.075 without impacting overall AUC or balanced accuracy. However, this reduction's statistical certainty is limited by a small sample of healthy men.
*   **Explainability:** Out-of-fold SHAP attributions identified energy-dynamics, MFCC, and TQWT features as stably important for predictions.
*   **Reproducibility:** The authors have shared code, folds, and predictions to facilitate further research and validation.

## Sources

*   [Gender-Aware Explainable AI for Parkinson's Disease Detection from Speech: A Speaker-Level Re-evaluation with Bias Mitigation](http://arxiv.org/abs/2612.16370v1)

## Related pages

*   [[explainability]]
*   [[medical-ai]]
*   [[human-ai-interaction]]
*   [[measurement-tools]]
*   [[mental-health]]
