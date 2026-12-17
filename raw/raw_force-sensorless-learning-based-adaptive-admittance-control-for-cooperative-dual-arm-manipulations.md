Authors: Not specified (arXiv paper)
Date: 2026-12-17 (Assumed from URL format)

Summary:
This paper addresses the challenges in physical human-robot interaction (pHRI) for cooperative dual-arm manipulation, where reliable force feedback and adaptive compliance are crucial. Traditional methods often rely on costly and noisy force/torque sensors, and fixed admittance parameters struggle with varying payloads and interaction forces.

The proposed solution is a learning-based adaptive admittance framework that operates without direct force/torque measurements. Key components include:

1.  **Sensorless Force Estimation**: A three-layer neural network (NN) is trained using real robot data to compensate for errors in a momentum-based force observer. This allows for estimation of interaction forces without physical sensors.
2.  **Adaptive Admittance Control**: The estimated forces are fed into a Cartesian admittance controller. The controller's stiffness is adjusted online using a Proximal Policy Optimization (PPO) reinforcement learning (RL) policy.
3.  **Learning and Transfer**: The PPO policy is trained in a randomized MuJoCo dual-arm cooperative transportation environment and subsequently transferred to physical UFactory xArm7 manipulators.

**Key Findings**:

*   Development of a sensorless force estimation method for dual-arm manipulation using NNs.
*   Implementation of an RL-based adaptive admittance controller that adjusts stiffness online.
*   Demonstration of feasibility through simulations and real-time experiments on physical robots.
*   The framework enhances cooperative manipulation by providing adaptive compliance without expensive hardware.

**Relevance to Concepts**:

*   **Human-Robot Interaction**: Directly addresses physical interaction in a cooperative dual-arm setting.
*   **Trust**: Adaptive compliance and predictable force interaction can influence user trust.
*   **Measurement Tools**: Explores alternatives to traditional force sensors.
*   **AI Companions / Human-AI Interaction**: While not explicitly social, the advancements in physical interaction capabilities are foundational for more sophisticated human-robot collaboration and companionship.
