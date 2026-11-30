# Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability

**Authors:** Ethan Perez, Tri Dao, Denny Britz, Shin-Ting Chou, Christopher D. Ré, Rohan Varma

**Last updated:** 2026-11-30

## Overview

This paper introduces "Prompt Geometry," a novel approach to understanding the sensitivity of Large Language Models (LLMs) to prompt wording. It proposes a method to measure the distance between prompts not externally, but from the LLM's internal perspective. This is achieved by treating the LLM as a smooth map from prompt embeddings to next-token distributions and utilizing pullback operations on output metrics, particularly the Fisher Information Metric, to define intrinsic prompt distances.

## Key Findings

*   **Model-Centric Prompt Distances:** Developed three "pullback" metrics that measure how different prompts appear to the LLM, moving beyond generic embedding distances.
*   **Superiority over Baselines:** The proposed model-intrinsic distance metrics significantly outperform traditional model-agnostic distances (e.g., Euclidean, cosine, KL divergence) in predicting prompt sensitivity.
*   **Fisher Information Metric:** The Fisher pullback metric, particularly when integrated along the path between prompts, proved to be the most effective, achieving a high correlation (0.84) in predicting prompt variations compared to standard methods (0.21).
*   **Robustness and Interpretability:** This geometric approach provides a robust tool for testing prompt sensitivity and identifying fragile parts of the prompt space. It empirically identified function-word substitutions as particularly disruptive.
*   **Applications:** The method offers a quantitative tool for LLM interpretability and prompt engineering, enabling a deeper understanding of how LLMs process and respond to different inputs.

## Sources

*   [Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability](http://arxiv.org/abs/2611.37472v1) (Raw file: `prompt-geometry-pullback-fisher-metrics-for-llm-interpretability.md`)

## Related pages

*   [[explainability]]
*   [[measurement-tools]]
*   [[chatbots]]
*   [[human-ai-interaction]]