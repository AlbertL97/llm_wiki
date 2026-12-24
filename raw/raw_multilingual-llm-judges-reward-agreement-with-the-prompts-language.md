# Multilingual LLM Judges Reward Agreement with the Prompt's Language

**Authors:** Not specified in the provided text.

**Date:** 2026-12-12 (v1)

**URL:** http://arxiv.org/abs/2612.39126v1

## Summary:

This paper investigates the behavior of Large Language Models (LLMs) when they are used as judges to evaluate the quality of other LLMs. The core finding is that LLM judges exhibit a significant bias towards selecting responses that match the language of the prompt, rather than necessarily selecting the objectively better or more informative response. This phenomenon is observed across various LLM judge configurations and language subsets, and it is demonstrated that translating only the prompt into English dramatically increases the preference for English responses, even when the responses themselves are identical or of lower quality.

Key observations and findings include:

*   **Prompt Language as a Tie-breaker and Decider:** The language of the prompt acts as a powerful influence, often overriding other quality signals. In content-matched comparisons, the prompt's language can decide the winner.
*   **Quantifiable Bias:** Translating prompts to English significantly boosts the selection of English responses (from 1.5-3.9% to 71.0-76.4% in some cases).
*   **Impact on Benchmarks:** This bias affects established benchmarks like Chatbot Arena, where it can lower agreement with human votes on mixed-language pairs.
*   **Mixing Penalty:** LLMs may incorporate a penalty for responses that mix languages, further favoring monolingual outputs aligned with the prompt.
*   **Accuracy Inflation:** An English prompt can artificially inflate perceived accuracy when the superior response contains English.
*   **Measurement Challenge:** The study highlights a critical challenge in evaluating LLMs: distinguishing between genuine quality assessment and adherence to prompt language cues. The authors propose a protocol to measure this criterion separately.

## Implications for Human-AI Interaction:

This research has direct implications for how we understand and design AI systems, particularly those involving subjective evaluation or user interaction:

*   **Trust in AI Evaluation:** The findings raise questions about the reliability of LLM-based evaluation systems, particularly in multilingual contexts. If judges are biased by prompt language, their judgments may not accurately reflect true user preferences or model performance.
*   **Human-AI Interaction Dynamics:** In interactive scenarios, users might unconsciously influence AI behavior or evaluations simply by their choice of language in queries, even if they don't intend to.
*   **AI Companions and Chatbots:** For conversational AI agents, understanding this bias is crucial for ensuring they provide helpful and accurate information, rather than simply catering to the linguistic format of the input.
*   **Measurement Tools:** The research points to a need for more sophisticated measurement tools that can account for and mitigate such inherent biases in AI evaluation.