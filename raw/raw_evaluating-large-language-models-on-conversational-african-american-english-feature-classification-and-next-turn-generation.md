## Evaluating Large Language Models on conversational African American English: Feature classification and next-turn generation

**Authors:** [Not specified in the provided text]
**Date:** 2026-11-29 (based on arXiv version date)

### Summary:

Large Language Models (LLMs) often struggle with non-Mainstream American English (MAE) varieties, including African American English (AAE). Existing evaluations frequently use artificial data, which doesn't reflect real-world conversational use. This research evaluates LLMs on authentic, conversational AAE from the Corpus of Regional African American Language (CORAAL).

**Key Findings:**

*   **Evaluation Tasks:** The study performs two tasks on 100 six-turn AAE conversational segments: 1) classifying five AAE morphosyntactic features against gold standards, and 2) assessing the pragmatic quality and AAE feature usage in generated next turns.
*   **Models Tested:** Gemini 2.5 Flash (with and without reasoning) and GPT-4.1 mini.
*   **Feature Classification:** Reasoning-enabled Gemini was the strongest feature detector, achieving a macro F1 of 0.91, outperforming other LLMs and a BERT-based baseline.
*   **Next-Turn Generation:** Despite strong detection capabilities, all tested LLMs underproduced AAE in their generated continuations compared to human speakers. They also generated relatively uniform outputs (low diversity, measured by Self-BLEU).
*   **Reasoning-Enabled Gemini's Generation:** This model produced the least AAE and the least diverse output among the tested LLMs.
*   **Conclusion:** A model's ability to detect AAE does not automatically translate to its spontaneous and appropriate use in generation. Addressing this requires improvements in how pretraining and alignment data incorporate dialectal variation.

### Implications:

This research has significant implications for the fair and equitable deployment of AI, particularly chatbots, across diverse linguistic communities. Ensuring LLMs can appropriately interact with and generate various dialects of English is crucial for building trust and avoiding misrepresentation.