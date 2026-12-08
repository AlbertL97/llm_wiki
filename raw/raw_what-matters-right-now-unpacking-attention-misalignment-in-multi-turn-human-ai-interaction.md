Authors: Rohan Patnaik, Rahul Bilolikar, Jonathan K. Kummer, Pranav Kumar, Emily Bartle, Rahul Sharma, Daniel Fried, Mohit Bansal, Abhinav Rastogi, Aditi Raghunathan
Date: 2026-12-05

Title: What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction

Abstract:
AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters. This attention misalignment creates substantial communication friction and collaborative cost. To study this problem, we formulate the User Attention Prediction task and construct a 40,375-turn real-world benchmark, testing whether models can anticipate user focus against the explicit focus in each follow-up reply. This focus falls before the end of the reply in nearly half of all turns, concentrating interaction friction while new post-focus content sees under 1% proactive uptake. Controlled multi-turn experiments further show that limiting per-turn reception degrades task success and can collapse collaboration, whereas front-loading precisely predicted focus without altering reply text cuts dialogue turns and restores completion. Yet current methods struggle to predict user focus accurately. All evaluated LLMs score below 46% in top-1 hit rate on such mid-response turns, where accuracy does not reliably scale with general capability. User profiling, long-term memory, and personal agent frameworks likewise yield limited gains. Supervised fine-tuning captures partial signal, yet introduces position shortcuts and catastrophic forgetting. Together, these findings show that anticipating what matters to users right now remains a key challenge for attention-aligned interactive AI.

Key Findings:
- Attention misalignment in multi-turn human-AI interaction, where AI responses contain information beyond the user's immediate focus, leads to significant communication friction and collaboration costs.
- The User Attention Prediction task and a large real-world benchmark (40,375 turns) were developed to study this problem.
- In nearly half of all turns, the user's actual focus occurs before the end of the AI's reply, indicating a need for models to predict this focus.
- Content presented after the user's focus receives very low proactive uptake (under 1%).
- Experiments show that limiting the information users receive per turn degrades task success and collaboration.
- Conversely, front-loading precisely predicted focus (without altering the reply text) reduces dialogue turns and restores task completion.
- Current Large Language Models (LLMs) perform poorly in predicting user focus, with top-1 hit rates below 46% on mid-response turns.
- General model capability does not reliably correlate with improved user focus prediction accuracy.
- Techniques like user profiling, long-term memory, and personal agent frameworks offer limited improvements.
- Supervised fine-tuning can capture some signal but is prone to positional shortcuts and catastrophic forgetting.
- Accurately anticipating user focus is identified as a critical challenge for developing attention-aligned interactive AI.