# DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control

**Authors:** N/A (from description)
**Date:** 2026-12-03 (derived from URL)

**Description:**
Autonomous multi-agent debate offers a scalable way to harness the interplay between collective and individual intelligence, however, its effectiveness mainly relies on when to terminate. Existing fixed-round, judge-based, and consensus-based methods overlook problem difficulty, incur additional cost and bias, or mistake agreement for meaningful convergence. In particular, interactive hallucination such as sycophancy and conformity may suppress informative dissent and drive isolated agent toward an erroneous majority, producing false consensus. To address these challenges, we propose Dissent, an evidence-grounded adaptive debate paradigm that preserves useful dissent through process control until further interaction provides no new information. Specifically, Dissent grounds debate in explicit evidence and citation chains, steers isolated agents to preserve independent judgment, and terminates at evidence saturation. Experiments across three tasks show that Dissent outperforms conventional termination methods. Our analyses further demonstrate that our method mitigates premature false consensus and hallucination propagation during social interaction, thereby improving multi-round debate dynamics.

**Key Innovations & Findings:**
*   **Problem:** Traditional multi-agent debate termination methods (fixed-round, judge-based, consensus-based) are flawed, leading to overlooked problem difficulty, bias, and false consensus due to issues like sycophancy and conformity.
*   **Proposed Solution:** Dissent, an evidence-grounded adaptive debate paradigm.
*   **Mechanism:**
    *   Grounds debates in explicit evidence and citation chains.
    *   Steers isolated agents to preserve independent judgment.
    *   Terminates debate at evidence saturation (when further interaction yields no new information).
*   **Benefits:**
    *   Preserves useful dissent.
    *   Mitigates premature false consensus.
    *   Reduces hallucination propagation.
    *   Improves multi-round debate dynamics.
*   **Empirical Results:** Dissent outperforms conventional termination methods across three tasks.