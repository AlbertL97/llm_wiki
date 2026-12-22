# DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

**Authors:** Not specified in the provided text.
**Date:** December 2026 (v1)

## Abstract
Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for agentic dexterous manipulation, with a general-purpose VLM for semantic reasoning and an embodied foundation model for reactive physical control, and instantiate the latter as a Dexterous World-Language-Action (DexWLA) model.

## Core Capabilities of DexWLA

DexWLA is designed around three core capabilities:

*   **Multi-granularity instruction following:** Handles diverse linguistic and visual prompts.
*   **Heterogeneous data integration:** Incorporates data from egocentric videos to teleoperated tactile recordings.
*   **Omni-world modeling:** Utilizes privileged information about physical dynamics across modalities.

## Agentic Harness and Interaction

An agentic harness connects DexWLA with the VLM through multimodal prompts and a critic, enabling real-time human-robot interaction and closed-loop recovery.

## Scaling and Performance

*   **Scaling Laws:** Scaling egocentric video pre-training to 32k hours shows more favorable scaling laws for DexWLA on dexterous hand tasks compared to parallel-jaw gripper tasks (2.4x larger success rate gains under matched downstream supervision).
*   **Simulation Results:** Achieves state-of-the-art results on MoMaInf Kitchen10 (22-DoF Sharpa W01 hand), Bench2Dex, DexJoCo, and RoboCasa-GR1.
*   **Real-World Performance:** On the Sharpa North platform, DexWLA runs at 25 Hz, achieves 65% zero-shot success rate on 10 diverse tasks, and outperforms baselines by up to 35% on 6 contact-rich tasks after fine-tuning.
*   **Human Interaction:** Reacts to user interruptions in 146.6 ms on average.
*   **Task Completion:** In a puzzle game with external disturbances, DexWLA completes 92.1% of puzzles, significantly outperforming a Code as Policy baseline (55.6%).
