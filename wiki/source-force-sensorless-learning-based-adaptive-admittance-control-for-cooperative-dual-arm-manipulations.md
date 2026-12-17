# Force Sensorless Learning-Based Adaptive Admittance Control for Cooperative Dual-Arm Manipulations

## Summary

This paper introduces a novel approach to physical human-robot interaction (pHRI) for cooperative dual-arm manipulation that eliminates the need for expensive and noisy force/torque sensors. The core innovation lies in a learning-based framework that estimates interaction forces using neural networks and adapts the robot's compliance online via reinforcement learning. This allows for more robust, cost-effective, and adaptable cooperative manipulation tasks.

## Key Findings

*   **Sensorless Force Estimation**: A three-layer neural network is trained to estimate interaction forces by compensating for errors in a momentum-based observer, removing the reliance on physical force/torque sensors.
*   **Adaptive Admittance Control**: A Cartesian admittance controller utilizes the estimated forces, with its stiffness dynamically adjusted online by a Proximal Policy Optimization (PPO) reinforcement learning policy.
*   **Reinforcement Learning for Compliance**: The PPO policy is trained in a simulated dual-arm cooperative transportation environment and then transferred to physical robots.
*   **Experimental Validation**: The feasibility of integrating sensorless force estimation with learning-based compliance adaptation is demonstrated through both simulation and real-time experiments on physical UFactory xArm7 manipulators.
*   **Benefits**: The framework offers a more cost-effective and adaptive solution for cooperative manipulation, potentially leading to safer and more natural human-robot collaboration.

## Sources

*   [Force Sensorless Learning-Based Adaptive Admittance Control for Cooperative Dual-Arm Manipulations](http://arxiv.org/abs/2612.27036v1)

## Last updated

2026-12-17

## Related pages

*   [[human-robot-interaction]]
*   [[trust]]
*   [[measurement-tools]]
*   [[human-ai-interaction]]
