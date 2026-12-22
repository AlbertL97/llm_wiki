# DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

## Introduction

This paper proposes DexWLA, a novel two-level architecture designed to enhance agentic dexterous manipulation by integrating general-purpose Vision-Language Models (VLMs) with specialized embodied foundation models. This approach aims to overcome the computational overhead and open-loop control limitations often encountered when directly applying VLMs to physical tasks, particularly in complex dexterous manipulation scenarios.

## Key Contributions and Capabilities

*   **Two-Level Architecture:** DexWLA employs a system with a VLM for semantic reasoning and an embodied foundation model for reactive physical control.
*   **DexWLA Model:** The embodied foundation model, termed DexWLA (Dexterous World-Language-Action), is designed with three core capabilities:
    *   **Multi-granularity Instruction Following:** Ability to understand and act upon diverse linguistic and visual prompts at varying levels of detail.
    *   **Heterogeneous Data Integration:** Capable of integrating and learning from a wide range of data modalities, including egocentric videos and tactile recordings.
    *   **Omni-World Modeling:** Leverages privileged information about physical dynamics across different modalities for more robust control.
*   **Agentic Harness:** A system developed to connect DexWLA with VLMs, facilitating real-time human-robot interaction and enabling closed-loop recovery through multimodal prompts and a critic mechanism.

## Performance and Scaling

*   **Scaling Laws:** The research demonstrates that scaling pre-training data (up to 32k hours of egocentric video) leads to improved performance, with DexWLA showing more favorable scaling laws on dexterous hand tasks than on simpler parallel-jaw gripper tasks.
*   **Simulation Achievements:** DexWLA has achieved state-of-the-art results in various simulation environments, including MoMaInf Kitchen10 (using a 22-DoF Sharpa W01 hand), Bench2Dex, DexJoCo, and RoboCasa-GR1.
*   **Real-World Validation:** On the physical Sharpa North platform, DexWLA operates at 25 Hz, achieves a 65% zero-shot success rate on 10 diverse tasks, and shows significant improvements (up to 35%) over baseline methods on 6 contact-rich tasks after fine-tuning.
*   **Human-Robot Interaction:** The system exhibits rapid responsiveness to human interaction, reacting to user interruptions in an average of 146.6 ms.
*   **Task Competency:** In a challenging puzzle game involving external disturbances, DexWLA successfully completed 92.1% of puzzles, substantially outperforming a Code as Policy baseline which managed only 55.6%.

## Conclusion

DexWLA represents a significant advancement in agentic dexterous manipulation, offering a scalable and effective approach that bridges semantic understanding with precise physical control, enabling more sophisticated and interactive robotic capabilities.

## Sources

*   DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation (http://arxiv.org/abs/2612.35449v1)

## Last updated

2026-12-22

## Related pages

*   [[human-robot-interaction]]
*   [[human-ai-interaction]]
