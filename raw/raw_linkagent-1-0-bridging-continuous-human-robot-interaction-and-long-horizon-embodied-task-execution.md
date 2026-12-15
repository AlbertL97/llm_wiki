# LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution

**Authors:** Not specified in the provided text.
**Date:** Not specified in the provided text (based on URL structure, likely a recent preprint).

**Summary:**

As robots are increasingly deployed in real-world service roles, they face challenges in managing evolving requirements from multiple users across interleaved topics and executing long-horizon tasks based on environmental feedback. Common issues include misattribution of requirements due to speaker switching and interruptions, and loss of unfinished topics. Long-horizon execution further demands tracking task dependencies, adapting to mid-task changes, and verifying goal completion.

To address these challenges, the paper proposes **LinkAgent 1.0**, an embodied multi-agent framework that aims to close the loop between user interaction and physical execution.

**Key Components and Functionalities of LinkAgent 1.0:**

*   **Omni Agent:** This agent is responsible for tracking associations across users, topics, and tasks. Its functions include:
    *   Attributing multi-user requirements.
    *   Resuming interrupted topics.
    *   Routing follow-up inputs to active tasks.
*   **Task Agent:** This agent manages long-horizon execution through a hierarchical task graph. Its capabilities include:
    *   Dynamically replanning actions based on visual observations, task memory, and goal verification.
    *   Returning execution feedback to guide subsequent dialogue.

**Performance Evaluation:**

*   **Voice Interaction:**
    *   Scores 79.12% on FDB v3, outperforming Gemini Live (74.02%).
    *   Achieves 85.00% timing recall on RealTalk-CN, significantly better than Qwen3.8 Omni Flash Realtime (51.80%).
*   **Voice-Based Service Tasks:**
    *   Averages 58.11% success on $τ^2$-Bench Voice and VitaBench, exceeding the strongest integrated baseline, Qwen-Audio-Agent (52.14%).
*   **Long-Horizon Embodied Tasks (TARSphere-Bench):**
    *   Achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver.
    *   Outperforms Codex and OpenClaw, and exceeds the performance of PhyAgentOS (28.89% and 28.33% respectively).

**Real-Robot Deployment:**

*   The framework's feasibility was demonstrated through deployments on the AgiBot A3 Ultra humanoid robot in practical hotel reception and guided tour scenarios.

**Overall Contribution:**

LinkAgent 1.0 offers a novel approach to integrating continuous human-robot dialogue with complex, long-term physical task execution, demonstrating significant performance improvements and practical applicability.