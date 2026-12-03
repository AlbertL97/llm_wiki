# DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control

## Introduction
Autonomous multi-agent debate systems offer a promising approach for leveraging collective intelligence. However, their effectiveness is significantly hampered by the challenge of determining when to appropriately terminate a debate. Existing methods, such as fixed-round, judge-based, or consensus-based approaches, often fail to account for problem difficulty, introduce bias, or mistakenly equate agreement with meaningful convergence. A critical issue identified is "interactive hallucination," where phenomena like sycophancy and conformity can suppress valuable dissent, pushing isolated agents towards an erroneous majority and resulting in a "false consensus."

## Proposed Solution: Dissent Paradigm
To address these limitations, this paper introduces **Dissent**, an evidence-grounded adaptive debate paradigm. The core objective of Dissent is to preserve and encourage informative dissent until the point where further interaction provides no new information.

### Key Features and Mechanisms:
*   **Evidence Grounding:** Debates are anchored in explicit evidence and traceable citation chains, ensuring that arguments are supported by factual basis.
*   **Independent Judgment:** The paradigm actively steers isolated agents to maintain independent judgment, counteracting conformity pressures.
*   **Adaptive Termination:** The debate process continues until "evidence saturation" is reached, meaning no novel information can be extracted from further interaction.

## Findings and Contributions
*   **Outperformance:** Experimental results across three distinct tasks demonstrate that the Dissent paradigm significantly outperforms conventional debate termination methods.
*   **Mitigation of False Consensus:** The analyses confirm that Dissent effectively mitigates the propagation of premature false consensus.
*   **Reduction of Hallucination:** The proposed method helps to reduce interactive hallucination, including sycophancy and conformity.
*   **Improved Debate Dynamics:** By addressing these issues, Dissent leads to more robust and informative multi-round debate dynamics.

## Sources
*   DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control (http://arxiv.org/abs/2612.03780v1)

## Last updated
2026-12-03

## Related pages
*   [[human-ai-interaction]]
*   [[agentic-social-networks]]
*   [[persuasion-and-influence]]
*   [[trust]]