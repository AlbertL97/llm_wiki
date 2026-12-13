# Gender-Aware Explainable AI for Parkinson's Disease Detection from Speech: A Speaker-Level Re-evaluation with Bias Mitigation

**Authors:** Not specified in the provided text.

**Date:** 2026-12-13 (based on URL version v1 and assumed publication context)

## Summary

Speech changes are an early indicator of Parkinson's disease (PD), and acoustic features from sustained vowels are commonly used for detection. An earlier study, which was awarded best paper, reported high accuracy (0.885) for XGBoost in detecting PD from speech using the UCI dataset. However, this evaluation method, which split recordings rather than individual speakers, led to inflated performance because most test recordings were from speakers already present in the training set (85.5%).

This paper re-evaluates the earlier study at the speaker level and extends it by testing ten different model families. Across over 100 random splits, the original pipeline achieved an average accuracy of 0.885 when splitting recordings but dropped to 0.829 when splitting speakers. This performance inflation was observed across all ten model families tested.

In a nested speaker-level cross-validation, XGBoost and LightGBM performed best, achieving an AUC of 0.877 (95% CI 0.833-0.916).

Crucially, the re-evaluation revealed significant gender bias: 
* Healthy men were more frequently misclassified as having PD compared to healthy women (XGBoost specificity of 0.657 for men vs. 0.827 for women).
* PD was more often missed in women.

This bias is likely due to the strong correlation between speech features and sex, as features predicted sex with an AUC of 0.962. Healthy men also received higher PD scores than healthy women.

To address this bias, eleven gender-aware and mitigation strategies were tested. Sex-conditional feature standardization was found to be effective, reducing the equalized-odds difference from 0.170 to 0.075 without compromising AUC or balanced accuracy. However, the statistical certainty of this reduction is limited by the small sample size of healthy men (n=23). Post-processing methods that equalize error rates further reduced bias but slightly lowered the sensitivity for men.

Explainability was assessed using out-of-fold SHAP attributions, which relied stably on energy-dynamics, MFCC, and TQWT features.

The authors have released the code, data folds, and predictions to ensure reproducibility.
