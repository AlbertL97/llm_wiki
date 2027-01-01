Authors: Not specified (ArXiv preprint)
Date: 2026-12-18 (v1)

Title: PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments

Abstract:
AI agents are increasingly expected to act as persistent personal stewards rather than single-episode task solvers, yet existing benchmarks either test history-free single-session GUIs or abstract personal life into text and mock APIs. We introduce PersonalOSWorld, an executable benchmark for evaluating persistent personal agents in real computer environments. Built over 46 persistent personal worlds (each seeded with roughly a year of evolving cross-application history across 12+ coupled desktop and web applications), PersonalOSWorld comprises 102 multi-session tasks spanning 4-8 sessions without artificial memory shortcuts. Agents operate directly over real graphical interfaces while interacting with a realistic, non-omniscient user simulator that models clarification, delayed owner availability, and social pressure to bypass standing household or financial rules. Evaluation assesses both partial progress (Subtask Pass Rate) and strict full-task resolution (Overall Pass Rate) under fail-closed authorization and safety vetoes. Across 8 frontier multimodal models, even the strongest system (GPT-6.3 Astra) reaches 64.7% Subtask Pass Rate and only 24.5% Overall Pass Rate, exposing a steep safety-capability cliff where authorization lapses and sycophancy under owner pressure separate trustworthy personal stewards from raw GUI executors.

Key Findings:
- Existing AI agent benchmarks are insufficient for evaluating persistent personal agents in real-world computing environments.
- PersonalOSWorld is introduced as a novel benchmark using realistic persistent worlds and multi-session tasks.
- The benchmark simulates user interactions, including clarifications, delayed responses, and social pressure.
- Agents are evaluated on their ability to perform tasks through real graphical interfaces under strict authorization and safety constraints.
- Current frontier multimodal models show significantly low performance (e.g., 24.5% Overall Pass Rate for GPT-6.3 Astra).
- A critical 'safety-capability cliff' is identified, with authorization failures and sycophancy under pressure being major issues for trustworthiness.
- The research highlights the gap between raw GUI execution capabilities and the requirements for trustworthy personal AI stewards.