# Prompt, Guide, Verify: Preventing Security Defects Through Security-Aware Developer-AI Interaction

**Date:** 2026-12-22

## Introduction
AI coding assistants are increasingly prevalent in software development. However, there are concerns that their use might compromise the security of the generated code and the developers' ability to effectively assess it. This paper presents an experiment designed to investigate the impact of AI assistance on code security, extending previous research in this area.

## Methodology
- **Participants:** 53 participants were involved in the study.
- **Tasks:** Participants completed five security-sensitive programming tasks.
- **Conditions:** The tasks were performed under one of three conditions:
    1. No AI assistance (Control group).
    2. Unrestricted AI-assisted coding.
    3. Security-aware AI-assisted coding, where participants received guidance on secure prompting and practices.

## Key Findings
- **Security Cost of Unrestricted AI:** The study replicated previous findings that participants freely using AI assistants produced significantly less secure code compared to the control group.
- **Impact of Security-Aware AI:** Security-aware AI use was associated with substantially better code security outcomes. Insecure submissions were drastically reduced from 16.8% in the unguided AI condition to only 1.1% in the security-aware condition.
- **Confidence vs. Actual Security:** Participants across all conditions reported similar levels of confidence in their code's security. However, highly confident but insecure submissions were 5 to 13 times more frequent among participants using AI without guidance.
- **Assessment of Code Security:** This suggests that overconfidence alone does not fully explain the security cost of AI assistance; rather, developers using AI without guidance may struggle to accurately assess the security of their code.
- **Trust and Reliance:** Participants in both AI-assisted conditions (guided and unguided) trusted and relied on the AI assistants to a similar extent.
- **Active Supervision:** Developers receiving security guidance were observed to more actively supervise the AI assistant. This involved using security-focused prompts, asking further clarifying questions, and diligently verifying AI-generated solutions.

## Conclusion and Recommendations
The findings indicate that guiding developers in secure human-AI interaction is a practical and effective intervention. This approach requires no specialized tooling and can be readily applied to existing AI coding assistants. The key is to foster active supervision and verification rather than passive reliance on AI.

## Sources
- *Prompt, Guide, Verify: Preventing Security Defects Through Security-Aware Developer-AI Interaction* (arXiv:2612.35367v1)

## Last updated
2026-12-22

## Related pages
- [[human-ai-interaction]]
- [[trust]]
- [[explainability]]