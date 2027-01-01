Authors: Richard H. L. Gui, Michael F. Giangrande, Shamanthi Weeraratne, Eric John, Xiaojuan Ma
Date: December 2026
Title: Error XAI: Residual-Based Explanations for Reliable Human-AI Decision Making under Distribution Shifts

Summary:
This research addresses the critical issue of miscalibrated reliance in human-AI decision-making, especially when AI performance degrades due to distribution shifts. Conventional Explainable AI (XAI) methods focus on explaining predictions, which can inadvertently reinforce incorrect AI advice and hinder calibrated use. The authors propose that explanations should instead highlight AI's potential failure points.

Key Arguments:
- Distribution shifts create shared uncertainty for both humans and AI, making increased trust or understanding insufficient for reliable joint performance.
- Exposing AI errors is crucial for enabling users to calibrate their reliance.

Contribution: Error XAI
- A residual-based explanation approach.
- Surfaces systematic prediction errors associated with distribution shifts.
- Aims to support reliance calibration and adjustment of AI predictions.

Empirical Findings:
- A study with 158 participants (between-subjects) demonstrated that Error XAI improved overall human-AI team performance under distribution shifts.
- Error XAI supported more accurate reliance estimates by providing task-specific knowledge of AI error patterns and correction guidance.
- Error information was associated with lower over-reliance in several conditions.
- Jointly presenting Error XAI and explanations of AI predictions reduced under-reliance.

Conclusion:
Exposing AI errors linked to distribution shifts can empower users to recognize model failures, adjust AI predictions, and calibrate their reliance on AI systems during deployment.

Code and data are available on GitHub: https://github.com/RichardHGL/ErrorXAI_IUI2027
URL: http://arxiv.org/abs/2612.50889v1