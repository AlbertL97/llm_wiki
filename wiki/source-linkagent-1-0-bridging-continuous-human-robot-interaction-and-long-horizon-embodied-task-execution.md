# LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution

## Introduction

Robots deployed in real-world services must effectively manage continuous interactions with multiple users, handle evolving task requirements, and execute long-horizon tasks involving environmental feedback. Challenges arise from speaker switching, interruptions leading to misattributed requirements, lost topics, and the complexities of task dependency tracking, mid-task adaptation, and goal verification in long-horizon execution.

## LinkAgent 1.0 Framework

LinkAgent 1.0 is proposed as an embodied multi-agent framework to bridge the gap between continuous human-robot interaction and long-horizon embodied task execution. It operates through two core agents:

*   **Omni Agent:** Tracks associations between users, topics, and tasks to:
    *   Attribute multi-user requirements accurately.
    *   Resume interrupted conversational threads.
    *   Route subsequent user inputs to appropriate active tasks.
*   **Task Agent:** Manages the long-horizon execution as a hierarchical task graph, enabling:
    *   Dynamic replanning of actions based on visual observations, task memory, and goal verification.
    *   Feedback of execution status to inform subsequent dialogue.

## Performance and Evaluation

The paper presents quantitative results across various benchmarks:

*   **Voice Interaction:** LinkAgent 1.0 achieved 79.12% on FDB v3 (vs. 74.02% for Gemini Live) and 85.00% timing recall on RealTalk-CN (vs. 51.80% for Qwen3.8 Omni Flash Realtime).
*   **Voice-Based Service Tasks:** Achieved an average success rate of 58.11% on $τ^2$-Bench Voice and VitaBench, surpassing the integrated baseline Qwen-Audio-Agent (52.14%).
*   **Long-Horizon Embodied Tasks:** Demonstrated success rates of 31.67% on Navigate-and-Report and 36.11% on Fetch-and-Deliver in TARSphere-Bench, outperforming previous baselines like Codex, OpenClaw, and PhyAgentOS.

## Real-World Deployment

The framework's practical viability was validated through deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios, showcasing its capability to coordinate continuous interaction with long-horizon execution in real-time.

## Conclusion

LinkAgent 1.0 presents a significant advancement in creating more capable and interactive robots by effectively integrating natural language interaction with complex embodied task execution.

## Sources

*   [LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution](http://arxiv.org/abs/2612.22771v1)

## Last updated

2026-12-15

## Related pages

*   [[human-robot-interaction]]
*   [[chatbots]]
*   [[human-ai-interaction]]