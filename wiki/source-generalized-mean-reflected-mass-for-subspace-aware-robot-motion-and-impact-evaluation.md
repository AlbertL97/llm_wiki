# Source Summary: Generalized Mean Reflected Mass for Subspace-Aware Robot Motion and Impact Evaluation

## Abstract

This paper introduces Generalized Mean Reflected Mass (GMRM), a novel metric designed to improve the assessment of collision severity in physical human-robot interaction. Traditional Mean Reflected Mass (MRM) can be problematic in scenarios where robot motion is constrained or has limited degrees of freedom, leading to inaccurate averages and divergent results. GMRM addresses this by adapting to the specific subspace relevant to the task or expected contact directions, thereby providing a more stable and meaningful evaluation. The research demonstrates GMRM's effectiveness through theoretical analysis and hardware experiments on robotic manipulators, showing its potential for enhancing motion optimization and control in human-robot collaboration.

## Key Findings

*   **Problem:** Standard MRM struggles with rank-deficient or constrained robotic systems, leading to unbounded and misleading collision severity estimates.
*   **Solution:** GMRM is proposed as a dimension-adaptive metric that focuses on the reachable or task-specified subspace.
*   **Benefits:**
    *   Provides finite and accurate reflected mass values in constrained environments.
    *   Matches MRM in full-rank 3D scenarios.
    *   Enables closed-form solutions for lower-dimensional subspaces.
*   **Validation:** Experiments on SCARA and Franka Panda robots confirmed GMRM's ability to yield finite values where MRM diverges and support reflected-mass-based motion optimization.
*   **Implication:** Emphasizes the importance of aligning impact evaluation metrics with the actual directions of potential contact.

## Relevance to Human-AI/Robot Interaction

This research is directly applicable to [[human-robot-interaction]] and [[human-ai-interaction]] by improving the safety and predictability of physical robot actions. A more accurate understanding and control of potential impact forces can significantly enhance user comfort and reduce risks, fostering greater [[trust]] in robotic systems. The development of robust [[measurement-tools]] for interaction dynamics is crucial for the design of safer and more effective human-robot collaborations.

## Sources

*   Generalized Mean Reflected Mass for Subspace-Aware Robot Motion and Impact Evaluation (Raw file available: `generalized-mean-reflected-mass-for-subspace-aware-robot-motion-and-impact-evaluation.md`)

## Last updated

2026-12-20

## Related pages

*   [[human-robot-interaction]]
*   [[human-ai-interaction]]
*   [[trust]]
*   [[measurement-tools]]