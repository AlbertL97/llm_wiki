Authors: Justin Zhao, Noah A. Smith, Zachary C. Lipton
Date: 2026-12-11

Title: From Predicting to Deciding: A Causal Agentic Framework for Conversational Intervention Analysis in Retail

Description:
Large language model (LLM) agents are increasingly used as natural-language interfaces to business data, but the analytics they call are usually predictive rather than interventional. Business questions such as "which lever should I pull, and by how much?" cannot be answered reliably from historical correlations: a promotion timed around a holiday can look more effective than it really was.

We present a framework that couples causal inference with a conversational agent, so a non-technical user can ask such questions in plain language and receive an answer grounded in estimated cause and effect.

An inference layer estimates how an intervention's effect varies across contexts and turns this into a confidence-qualified recommendation, while an agentic layer interprets the question, calls the right analysis, and audits its answers.

On a large public retail dataset, two markdown levers each show a significant average effect, but neither survives further testing: one fails a fixed-effects check, and the other is not corroborated by an independent backdoor estimator. The estimated effect is therefore specification-dependent, compounding individual-level heterogeneity.

The framework's checks behave largely as intended, separating a genuine effect from a spurious one only where the evidence supports it.

Two further results extend beyond this system.
First, an evaluation methodology pairing causal refutation with golden-set, ablation, and adversarial testing, reported with null results and bugs intact.
Second, LLM-as-judge groundedness scores did not move when two real tool-level bugs were present, showing that a common automated evaluation practice can miss the correctness failures that matter most.

This applied contribution offers a reproducible template for moving from descriptive dashboards toward responsible conversational decision support.

Key Findings:
- Proposes a framework combining causal inference with conversational agents for decision support.
- Addresses limitations of predictive analytics in answering intervention-focused business questions.
- Demonstrates that LLM agents can provide answers grounded in estimated cause and effect.
- Highlights issues in evaluating LLM outputs, including the failure of automated metrics to detect critical bugs.
- Advocates for moving towards responsible conversational decision support systems.
