Authors: Ethan Perez, Tri Dao, Denny Britz, Shin-Ting Chou, Christopher D. Ré, Rohan Varma
Date: 2026-11-30
Title: Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability

Summary:
Large language models (LLMs) exhibit a high sensitivity to the precise wording of prompts, yet common methods for comparing prompts, such as Euclidean and cosine distances between input embeddings, fail to account for the LLM's internal processing. This paper proposes treating a frozen decoder-only language model as a smooth map transforming user message embeddings into next-token distributions. By employing tensors obtained through pullback operations on output metrics, the research develops a way to measure prompt dissimilarity as perceived by the model itself.

Key Contributions and Findings:

*   **Model-Intrinsic Prompt Distance:** Introduces three new pullback metrics (derived from Euclidean, angular, and Fisher information metrics on probability vectors) to quantify distances between prompts from the LLM's viewpoint.
*   **Distance Calculation Methods:** Explores three constructions for turning these metrics into distances between two prompts: evaluation at the base prompt, averaging over both prompts, and integration along the path connecting them.
*   **Empirical Validation:** Tested on an artificial bank-chatbot dataset with 10,200 prompts per model (derived from 200 customer messages and 50 single-token rewordings each) using Qwen3-0.6B and GPT-2-small models.
*   **Performance Superiority:** All proposed pullback metrics significantly outperform model-agnostic baselines (like symmetric Kullback--Leibler divergence between next-token distributions).
*   **Fisher Pullback Effectiveness:** The Fisher pullback metric demonstrates the strongest performance in most comparisons, substantially improving the mean within-family Spearman correlation from 0.21 (Euclidean distance) to 0.84 (path-integrated Fisher distance) on the Qwen3-0.6B model.
*   **Robustness Analysis:** The path-integrated Fisher distance is shown to be superior to Euclidean distance across all message families, particularly for adversarial and known-fragile messages. It also identifies function-word substitutions as the most disruptive single-token edits based purely on geometric properties.
*   **Applications:** The induced geometry provides a model-intrinsic metric for prompt robustness testing and a quantitative tool for LLM interpretability.