# Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts

**Authors:** Not specified in the provided text.

**Date:** December 2026 (v1)

**Summary:**
This research addresses the challenge of efficiently guarding large language model (LLM) chatbots against harmful and jailbreak prompts. Existing solutions, such as lightweight classifiers, are fast but susceptible to distribution shifts, while LLM-based guards are more robust but slow and costly.

The paper introduces a two-stage cascade system designed to balance speed, cost, and robustness.

## Key Findings:

*   **Cascade Architecture:** The system employs a two-stage cascade. An encoder model (UltraBERT-150M) initially scores every prompt locally. Prompts with low confidence scores are then deferred to a more powerful, remote LLM-based decision model (JEV).
*   **Efficiency Gains:** This cascade significantly reduces mean latency per prompt (from 256.7 ms to 38.7 ms, a 6.6-fold reduction) and cost by minimizing calls to the expensive LLM.
*   **Accuracy Improvement:** The cascade system achieves improved detection of unsafe and jailbreak prompts compared to the encoder model alone. With a 10% validation budget, the cascade reached an F1 score of 84.8, significantly above the encoder's 79.8 and matching or exceeding the LLM-based model alone (81.0).
*   **Confidence Signal Importance:** The study highlights that the gains in accuracy are primarily due to the effective use of the confidence signal from the encoder, rather than random deferral to the LLM.
*   **Robustness to Attacks:** The system demonstrates improved detection rates for jailbreak prompts, with detection rising to 83.2-85.9% when using the cascade, compared to the encoder alone detecting only 61.3% on a benchmark dataset.
*   **Routing Strategy:** Routing decisions are based on validation quantiles, which are shown to be invariant to calibration, ensuring reliable deferral.
*   **Limitations:** While effective, the system still has limitations, particularly with adversarial-suffix attacks where confident encoder errors can be missed.

**Significance:** This work provides a practical and efficient method for enhancing the safety and reliability of LLM chatbots, which is crucial for their widespread adoption in various applications.