# Beating Exhaustive Search for Degree-Bounded Abductive Reasoning

**Authors:** Thomas J. Hayes, Martin K. H. Schut

**Date:** 2026-12-16 (based on arXiv submission date and potential IJCAI 2025 reference implying future work)

## Summary

This research tackles the challenge of generating explanations for AI decisions, a critical aspect of Explainable AI (XAI). Modern AI systems are often seen as "opaque boxes," making it difficult to understand the reasoning behind their outputs. The paper focuses on abductive reasoning, a type of non-monotone reasoning used for generating explanations. Abduction is computationally expensive, typically requiring exhaustive search that is exponential in the number of variables.

The authors present a novel approach to improve the efficiency of abductive reasoning. Instead of restricting the types of clauses in the knowledge base (as done in some previous work), they restrict the structure of the knowledge base by bounding the maximum degree of variables (the number of times a variable appears in clauses). 

Key findings and contributions include:

*   **Complexity Analysis:** A sharp characterization of how a constant degree bound affects the computational complexity of abduction. The study identifies threshold values where the problem transitions from tractable to NP-complete or even $\Sigma^P_2$-complete.
*   **Algorithmic Improvement:** A new algorithm that, for any constant degree bound, solves abduction in $c^n$ time, where $c < 2$. This offers a significant improvement over general exhaustive search.
*   **Specific Case Improvement:** Further improvements are shown for specific knowledge bases. For instance, when the maximum degree is 2, the abduction problem can be solved in $1.3247^n$ time.

This work contributes to making AI systems more transparent and understandable by developing more efficient methods for generating explanations, which is foundational for trust and effective human-AI collaboration.