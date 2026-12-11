# From Predicting to Deciding: A Causal Agentic Framework for Conversational Intervention Analysis in Retail

## Authors

* Justin Zhao
* Noah A. Smith
* Zachary C. Lipton

## Date

* 2026-12-11

## Summary

This paper introduces a novel framework that integrates causal inference techniques with conversational Large Language Model (LLM) agents. The goal is to enable non-technical users to pose complex business intervention questions in natural language and receive answers grounded in estimated cause and effect, moving beyond purely predictive analytics. The framework includes an inference layer for effect estimation and an agentic layer for question interpretation and analysis auditing. The authors demonstrate the framework's utility on a retail dataset, highlighting the importance of rigorous checks for identifying genuine causal effects and the limitations of current automated LLM evaluation methods.

## Key Findings

*   **Causal Decision Support:** Developed a framework that couples causal inference with conversational agents to answer intervention-focused questions (e.g., "which lever should I pull?").
*   **Moving Beyond Correlation:** Addresses the limitations of relying on historical correlations, which can be misleading for causal analysis.
*   **Framework Components:** The system comprises an inference layer for estimating intervention effects across contexts and an agentic layer for question processing and answer auditing.
*   **Empirical Validation:** Applied to a retail dataset, the framework's checks were able to distinguish genuine effects from spurious ones, demonstrating specification-dependency of estimated effects.
*   **Evaluation Challenges:** Introduced an evaluation methodology combining causal refutation, golden-set, ablation, and adversarial testing. Critically, LLM-as-judge groundedness scores failed to detect significant tool-level bugs, highlighting a gap in current automated evaluation practices.
*   **Responsible AI:** Offers a template for developing responsible conversational decision support systems that go beyond descriptive dashboards.

## Sources

*   [From Predicting to Deciding: A Causal Agentic Framework for Conversational Intervention Analysis in Retail](http://arxiv.org/abs/2612.15411v1)

## Last updated

2026-12-11

## Related pages

*   [[human-ai-interaction]]
*   [[trust]]
*   [[explainability]]
*   [[measurement-tools]]
*   [[chatbots]]