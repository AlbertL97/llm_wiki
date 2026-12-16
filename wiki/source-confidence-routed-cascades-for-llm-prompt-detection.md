# Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts

**Last updated:** 2026-12-16

## Main Findings

This paper introduces a novel two-stage cascade system for efficiently detecting unsafe and jailbreak prompts in large language model (LLM) chatbots. The system leverages a lightweight encoder model (UltraBERT-150M) to quickly assess most prompts and defers only those with low confidence scores to a more robust, but slower and costlier, LLM-based model (JEV). This approach significantly reduces latency and operational costs while maintaining or even improving detection accuracy.

Key contributions and findings include:

*   **Efficient Guardrail Design:** A cascade architecture that balances speed, cost, and robustness is proposed, addressing the limitations of standalone lightweight classifiers or LLM-based guards.
*   **Performance Improvements:** The cascade system achieved a notable increase in F1 score (up to 84.8) compared to the encoder alone (79.8) and matched or exceeded the performance of the LLM-based model alone (81.0) when utilizing a 10% deferral budget.
*   **Latency and Cost Reduction:** The cascade system resulted in a substantial reduction in mean prompt latency, decreasing it by 6.6 times.
*   **Effectiveness Against Jailbreaks:** The system demonstrated a significant improvement in detecting jailbreak prompts, increasing detection rates substantially, especially when prompts were deferred based on low encoder confidence.
*   **Confidence-Based Routing:** The effectiveness of the confidence signal from the encoder in guiding deferral decisions was highlighted as the primary driver of performance gains, rather than random delegation.
*   **Robustness Considerations:** The study also noted areas for improvement, such as confident errors made by the encoder on specific types of adversarial attacks.

## Sources

*   [Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts](http://arxiv.org/abs/2612.24715v1)

## Related pages

*   [[chatbots]]
*   [[human-ai-interaction]]
*   [[trust]]
*   [[explainability]]