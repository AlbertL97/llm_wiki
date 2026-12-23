# Source Summary: Linker-IRIS: Imagined References for Interaction Synthesis

## Overview

Linker-IRIS is a novel two-layer architecture designed to enhance the capabilities of robots in dexterous manipulation tasks. It addresses the challenges of controlling high-dimensional gesture spaces by separating the task planning from low-level contact control. A key innovation is the use of an image-generation model to produce "anthropomorphic task keyframes," which visually represent desired hand postures and contact points. These keyframes allow higher-level foundation models to reason about tasks at a more abstract level, rather than directly controlling individual finger joints.

## Key Findings

*   **Architecture:** Linker-IRIS employs a two-layer system that decouples planning from contact control, making it more efficient for complex manipulation.
*   **Task Keyframe Generation:** Utilizes an image-generation model to create anthropomorphic visual representations (keyframes) of desired hand poses and functional contact locations for specific tasks.
*   **Improved Reasoning:** These keyframes enable foundation models to operate at the granularity of gestures and contact points, bypassing the need for direct, high-dimensional finger joint control.
*   **Efficiency Gains:** The system demonstrably reduces token costs and planning time, particularly when reusing scene geometry.
*   **Embodiment Flexibility:** The architecture is designed to be embodiment-pluggable, supporting various robotic hands (dexterous hands, parallel-jaw grippers) and camera setups (RGB-D, multi-view RGB).
*   **Scene Understanding:** Incorporates 3D scene reconstruction and the search for physically valid contact states based on kinematics, reachability, collision, and stability.
*   **Action Mapping:** Successfully maps selected keyframes to embodiment-specific arm-hand action sequences.

## Sources

*   [Linker-IRIS: Imagined References for Interaction Synthesis](http://arxiv.org/abs/2612.37123v1)

## Last updated

2026-12-23

## Related pages

*   [[human-robot-interaction]]
*   [[anthropomorphism]]
*   [[metacognitive-agent-architectures]]
*   [[human-ai-interaction]]