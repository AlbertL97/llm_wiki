# Generalized Mean Reflected Mass for Subspace-Aware Robot Motion and Impact Evaluation

**Authors:** Not specified in the provided text.
**Date:** 2026-12-20 (as per the user's request for 'Last updated')

## Abstract

Reflected mass is widely used to assess collision severity in physical human-robot interaction. Mean reflected mass (MRM) summarizes this quantity by averaging over the full three-dimensional translational space. In rank-deficient or constrained settings, however, unreachable or task-irrelevant directions can dominate this average, and unbounded reflected mass causes MRM to diverge. We propose generalized mean reflected mass (GMRM), a dimension-adaptive metric that averages reflected mass over the reachable or task-specified subspace; it recovers MRM in full-rank three-dimensional task spaces and admits closed-form expressions for one- and two-dimensional subspaces. At the all-zero configuration of a SCARA manipulator, where the translational Jacobian has rank 2, GMRM was finite at 1.04 kg, whereas MRM diverged; on a Franka Panda, GMRM optimization reduced reflected mass within the selected subspace while increasing it outside. Hardware experiments further showed that GMRM can support reflected-mass-based motion optimization and control. The results illustrate the importance of aligning the evaluation subspace with expected contact directions.

## Key Findings

*   **Problem Identification:** Standard Mean Reflected Mass (MRM) can diverge and be dominated by irrelevant directions in constrained or rank-deficient robotic systems, hindering accurate collision severity assessment in human-robot interaction.
*   **Proposed Solution:** Generalized Mean Reflected Mass (GMRM) is introduced as a dimension-adaptive metric that averages reflected mass over a task-specified subspace.
*   **Advantages of GMRM:**
    *   Recovers MRM in full-rank 3D spaces.
    *   Provides finite, meaningful values in rank-deficient scenarios (e.g., SCARA manipulator at zero configuration).
    *   Allows for closed-form expressions in 1D and 2D subspaces.
*   **Empirical Validation:**
    *   GMRM was finite (1.04 kg) for a SCARA manipulator where MRM diverged.
    *   GMRM optimization showed trade-offs on a Franka Panda, reducing reflected mass in-subspace while increasing it out-of-subspace.
    *   Hardware experiments demonstrated GMRM's utility in motion optimization and control based on reflected mass.
*   **Conclusion:** Aligning the evaluation subspace with expected contact directions is crucial for effective reflected-mass-based metrics and robot control.

## Significance for Human-AI/Robot Interaction

This work is highly relevant to physical human-robot interaction (pHRI) by proposing a more robust and accurate method for evaluating potential impact forces during robot motion. By accounting for the relevant degrees of freedom in interaction, GMRM can lead to safer and more predictable robot behavior, which is essential for building trust and ensuring the well-being of humans interacting with robots. This directly relates to safety protocols and the physical aspects of human-robot teaming.