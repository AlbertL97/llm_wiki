## Classification through a Bayesian Latent Score Model for Multivariate Functional Data with Application to Autism Spectrum Disorder Scoring

**Authors:** [Not specified in the provided description]
**Date:** 2026-12-03 (based on URL structure)

**Description:**
Automated classification of autism spectrum disorder (ASD) from facial-expression trajectories is a challenging task due to complex temporal dependence structures and limited sample sizes in biomedical studies. This paper proposes a hierarchical Bayesian functional modeling framework for the classification of multivariate functional data specifically arising from human-robot interaction (HRI) experiments.

The core of the proposed model involves representing facial action unit (AU) intensity trajectories through a low-dimensional latent structure. This structure aims to separate population-level functional patterns from subject-specific latent traits, while also accounting for AU- and emotion-specific dependencies.

To tackle computational complexities, the authors employ a Variational Bayes algorithm for parameter estimation. Classification itself is integrated through an embedded logistic regression layer that operates on the latent trait space. This approach yields interpretable subject-level ASD probability estimates, which can be utilized for direct classification or for ASD risk stratification.

To enhance identifiability and numerical stability of the latent loading functions, the framework incorporates soft orthonormalization priors.

**Key Findings & Contributions:**

*   **Novel Framework:** Introduces a hierarchical Bayesian functional modeling framework for classification of multivariate functional data, particularly relevant for HRI applications.
*   **Latent Structure:** Employs a low-dimensional latent structure to model facial-expression trajectories, separating population and subject-specific patterns.
*   **Computational Efficiency:** Utilizes Variational Bayes for efficient parameter estimation.
*   **Interpretable Output:** Generates interpretable subject-level ASD probability estimates.
*   **Performance:** Simulation studies show superior performance compared to standard logistic regression classifiers.
*   **Robustness:** The model demonstrates robustness to misspecification of the latent dimension.
*   **Empirical Application:** Successfully applied to an HRI dataset, capturing complex facial-expression variability associated with ASD.

**Conclusion:**
The proposed framework offers a flexible and interpretable Bayesian approach for classifying multivariate functional biomedical data, with direct implications for understanding and potentially diagnosing conditions like ASD through interaction data.