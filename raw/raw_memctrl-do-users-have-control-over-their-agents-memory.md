# MemCtrl: Do users have control over their agent's memory?

**Authors:** Anonymous

**Date:** December 26, 2023 (v1)

**Summary:**
As AI agents become more integrated into daily life and handle increasing amounts of personal information, the ability for users to control what these agents remember is crucial. This paper challenges the assumption that AI memory should always prioritize retention and personalization. The authors observe users actively requesting that specific information be forgotten or disregarded in their interactions with AI (termed Memory Control Instructions).

To address this, they introduce MemCtrl, a benchmark designed to evaluate memory control capabilities across three scenarios:
*   **Incognito:** Preventing new information from being stored.
*   **Forget:** Removing previously stored information.
*   **Withhold:** Temporarily disregarding stored information.

The study evaluates six state-of-the-art memory systems and two production chatbots (ChatGPT and Claude). The findings reveal a significant gap: no system reliably implements all three types of memory control instructions. A trade-off is consistently observed between high utility and low control. Even advanced chatbots like ChatGPT and Claude failed to respect restricted information in a substantial percentage of controlled cases (39.4%–64.7% on average).

The research analyzes the failure modes at various levels and proposes two design guidelines to promote more faithful memory control in AI systems.