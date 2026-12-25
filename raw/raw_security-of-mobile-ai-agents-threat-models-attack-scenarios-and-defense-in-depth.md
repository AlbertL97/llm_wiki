Authors: Zachary Schwartz, Andrew Tran, Alex Marien, Daniel E. Weitzner, J. Paul Reilly
Date: 2026-12-18

Title: Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth

Summary:
This paper investigates the security landscape of mobile AI agents, which are becoming increasingly integrated into mainstream smartphones. These agents have privileged access to sensitive user data and device functionalities, including screen reading, notification inspection, clipboard access, and the ability to inject touch and text inputs across applications. Unlike standalone chatbots, these agents are directly wired to sensitive operating system actuators.

The research identifies numerous systemic security flaws that create practical attack paths. These include exposed local components, unauthenticated inter-process communication (IPC), plaintext shadow logs, UI race windows (GUI-TOCTOU), and insufficient multi-tenant cloud isolation. A significant threat is 'Remote AI Execution' (RAIE), where an attacker hijacks the natural-language control loop, enabling the AI agent to perform privileged cross-app actions on behalf of the attacker, bypassing the need for traditional code exploits.

The authors propose a reference architecture with defined trust boundaries and security objectives. They analyze seven attack scenarios derived from their evaluations, prior research, and architectural analysis. To counter these threats, they distill seven engineering defenses, emphasizing principles such as least-privilege authorization, randomized provenance delimiters, hardware isolation, and anonymous cloud metering.

The findings are highly relevant to the psychology of human-AI interaction, particularly concerning user trust. The deep integration and potential for misuse of these AI agents directly impact how users perceive their safety, reliability, and the overall trustworthiness of AI technologies on personal devices. Understanding these security vulnerabilities is essential for building user confidence and ensuring responsible AI deployment.