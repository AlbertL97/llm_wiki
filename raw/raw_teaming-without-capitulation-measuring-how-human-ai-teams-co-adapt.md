# Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt

**Authors:** No authors listed in the provided snippet.
**Date:** 2026-12-18 (based on the URL v1 timestamp).

## Summary:

A meta-analysis of 106 experiments revealed that while human-AI teams generally outperform humans alone, they underperform the better of the two individual members. This underperformance is attributed to challenges in co-adaptation within human-AI teams.

The paper proposes a new mathematical framework for human-machine teaming. This framework models teaming as two partners who adapt to each other through mental models. The core insight is that the team's joint update can be decomposed into a pull towards equilibrium and a 'curl' component. This curl arises when partners' mental models disagree, even if their goals are aligned. Misaligned goals also contribute to curl when their task models lead to interacting actions.

When disagreement is substantial, the curl can cause the team to oscillate or spiral outwards from equilibrium. The research identifies settling, model repair, and continued responsiveness as distinct properties of a team. A correction is derived that a robot can apply independently, allowing the team to settle at larger step sizes under specific conditions without altering individual partner models.

Two teams are constructed to illustrate this: one where both partners adapt, and another where the human partner's adaptation is fixed. Both teams are designed to settle at the same final position, highlighting different adaptation dynamics.

This work motivates the evaluation of team adaptation alongside task performance. A "model-dependent teaming index" is proposed, and the authors call for experiments to validate their model against observed human and agent adaptation.

## Connections to Existing Concepts:

The findings have potential connections to:
*   Over-reliance: Difficulty in co-adaptation might stem from humans relying too heavily on AI, or vice-versa, without proper mutual adjustment.
*   Algorithm aversion: The observed underperformance of human-AI teams might be exacerbated by or related to algorithm aversion, where humans abandon an AI after observing errors.
*   Trust: The effectiveness of mental model alignment and co-adaptation directly impacts the trust dynamics within human-AI teams.
*   Human-AI Interaction: The core of the paper is about the dynamics of interaction and adaptation in these teams.
