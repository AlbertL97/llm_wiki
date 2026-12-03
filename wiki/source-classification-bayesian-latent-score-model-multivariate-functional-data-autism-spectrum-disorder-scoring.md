# Classification through a Bayesian Latent Score Model for Multivariate Functional Data with Application to Autism Spectrum Disorder Scoring

This paper introduces a novel hierarchical Bayesian functional modeling framework designed for the classification of multivariate functional data, with a specific application to identifying Autism Spectrum Disorder (ASD) from facial-expression trajectories in Human-Robot Interaction (HRI) experiments. The model effectively addresses the complexities of temporal dependencies and limited sample sizes common in biomedical data by representing facial action unit (AU) intensity trajectories via a low-dimensional latent structure. This structure disentangles population-level patterns from individual subject traits and accounts for AU- and emotion-specific dependencies. Utilizing a Variational Bayes algorithm for parameter estimation and an embedded logistic regression layer on the latent trait space, the framework generates interpretable subject-level ASD probability estimates for classification and risk stratification. Simulation studies and an HRI dataset application demonstrate the framework's superior performance and robustness in capturing subtle facial expression variations linked to ASD.

## Key Findings

*   **Bayesian Functional Model:** Developed a hierarchical Bayesian functional model for classifying multivariate functional data, particularly suited for HRI data.
*   **Latent Trait Extraction:** Utilizes a low-dimensional latent structure to model facial expression dynamics (AU intensities) and separate population from individual characteristics.
*   **Computational Approach:** Employs Variational Bayes for efficient parameter estimation and an embedded logistic regression for classification.
*   **Interpretability:** Provides interpretable subject-level probability estimates for ASD.
*   **Performance:** Outperforms standard classifiers in simulations and effectively captures ASD-related facial expression variability in HRI data.
*   **Robustness:** Shows resilience to misspecification of the latent dimension.

## Sources

*   Classification through a Bayesian Latent Score Model for Multivariate Functional Data with Application to Autism Spectrum Disorder Scoring (http://arxiv.org/abs/2612.04271v1)

## Last updated

2026-12-03

## Related pages

*   [[human-robot-interaction]]
*   [[medical-ai]]
*   [[mental-health]]
*   [[human-ai-interaction]]
*   [[measurement-tools]]