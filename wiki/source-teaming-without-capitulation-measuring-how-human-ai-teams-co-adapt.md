# Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt

## Introduction

Human-AI teaming aims to create systems that perform better than their individual members. However, empirical evidence suggests that human-AI teams often underperform compared to the best performing member. This paper investigates the challenges in co-adaptation within these teams and proposes a novel framework to measure and understand these dynamics.

## Problem Statement

A meta-analysis of 106 experiments found that human-AI teams, on average, outperform the human alone but underperform the better of the human and the AI. This indicates a fundamental challenge in how humans and AI systems learn to work together effectively.

## Proposed Framework

The authors introduce a mathematical framework for human-machine teaming where co-adaptation is central. The model views a team as two partners, each maintaining a mental model of the other. Adaptation occurs through updates to these mental models.

### Key Insight: The "Curl"

The core innovation is the decomposition of the team's joint update into:
*   A **pull toward equilibrium**: The tendency for the team to move towards a stable state.
*   A **curl**: A rotational component that emerges when the partners' mental models disagree. This disagreement can arise even with aligned goals, particularly when their models of the task lead to interacting actions.

### Dynamics of Co-Adaptation

*   **Misaligned Models:** Disagreement in mental models is a primary driver of the curl.
*   **Spiral Outward:** When disagreement is large enough, the curl can cause the team's state to oscillate around the equilibrium or even spiral outwards, leading to instability and poor performance.
*   **Distinct Properties:** The framework distinguishes between settling (reaching a stable state), model repair (correcting mental models), and continued responsiveness (maintaining adaptation).

## Proposed Solutions and Measurement

*   **Robot Correction:** A correction mechanism is proposed that the robot can apply unilaterally. This allows the team to settle at larger step sizes under specific conditions without altering individual partner models.
*   **Teaming Index:** A "model-dependent teaming index" is proposed to quantify how a team has adapted, alongside its task performance.

## Future Directions

The authors call for experiments to test whether their model accurately describes how people and agents adapt in teams. They also suggest that their framework could provide explanations for phenomena like over-reliance, sycophancy, and algorithm aversion, although these remain hypotheses.

## Sources

*   Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt (arXiv:2612.29398v1)

## Last updated

2026-12-18

## Related pages

*   [[human-ai-interaction]]
*   [[trust]]
*   [[human-robot-interaction]]
*   [[measurement-tools]]
*   [[meta-cognitive-agent-architectures]]
