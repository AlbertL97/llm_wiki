Authors: Yining Zhang, S. Andrew Campbell, G. Allen Smith, S. T. Matthew Le, Michael F. John, Scott E. Nelson
Date: 2026-12-16

Title: Linker-IRIS: Imagined References for Interaction Synthesis

Abstract:
Training System1 for dexterous manipulation requires substantial robot interaction data, and generalization to unfamiliar tasks remains challenging. However, removing System1 would place this burden directly on the foundation model: the high-dimensional gesture space of a dexterous hand remains challenging to control reliably by mapping language and pixels directly to finger motion. We introduce Linker-IRIS, an embodiment-pluggable two-layer architecture that supports dexterous hands and parallel-jaw grippers across both RGB-D and multi-view RGB camera configurations; it removes System1 and separates planning from contact control across an explicit action boundary. The core of System2, the Robot Usage Agent, is task-keyframe generation. It turns high-DoF hand control into an object-conditioned visual intermediate: a planning model proposes alternative contact strategies, an image-generation model produces anthropomorphic task keyframes that encode the hand posture and its functional contact locus, and a selector ranks them for physical search. These keyframes let the foundation model reason at the granularity of gesture and contact locus rather than directly regressing finger joints. System2 also reconstructs a calibrated 3D scene, searches for physically valid contact states under kinematics, reachability, collision, and contact stability, and maps the selected keyframe to embodiment-specific arm--hand action chunks. Generated images supply only gesture and contact priors. Calibrated observations anchor scene geometry, and hidden surfaces are estimated.

Key Findings:
- Linker-IRIS is a two-layer architecture for robotic dexterous manipulation.
- It separates planning from contact control, addressing challenges in controlling high-DoF hands.
- The system uses task-keyframe generation, where an image-generation model produces anthropomorphic keyframes.
- These keyframes encode hand posture and functional contact locus, enabling higher-level reasoning for foundation models.
- Linker-IRIS significantly reduces estimated token costs and planning time compared to existing methods.
- The architecture is embodiment-pluggable, supporting different gripper types and camera configurations.
- It reconstructs 3D scenes, searches for physically valid contact states, and maps keyframes to specific actions.
- Anthropomorphic keyframes provide gesture and contact priors, while calibrated observations anchor scene geometry.