# Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth

**Authors:** Zachary Schwartz, Andrew Tran, Alex Marien, Daniel E. Weitzner, J. Paul Reilly

**Last updated:** 2026-12-25

## Overview

This paper delves into the security vulnerabilities inherent in mobile AI agents, which are deeply embedded within mainstream smartphones and possess extensive access to sensitive user data and device functionalities. The research identifies critical security flaws and outlines practical attack vectors, proposing a framework for engineering defenses.

## Key Findings

*   **Deep System Integration:** Mobile AI agents are not isolated chatbots; they are integrated with privileged OS actuators, allowing them to read screens, inspect notifications, access clipboards, and inject input across apps.
*   **Attack Surface:** Identified vulnerabilities include exposed local components, unauthenticated IPC, plaintext logs, UI race conditions (GUI-TOCTOU), and inadequate cloud isolation.
*   **Remote AI Execution (RAIE):** A primary threat where attackers hijack the natural-language control loop to execute privileged cross-app actions, bypassing traditional exploit chains.
*   **Proposed Architecture:** A reference architecture with four trust boundaries (B1-B4) and five security objectives (T1-T5) is presented.
*   **Defensive Strategies:** Seven engineering defenses are distilled, including least-privilege authorization, randomized provenance delimiters, hardware isolation, and anonymous cloud metering.

## Relevance to Human-AI/Robot Interaction Psychology

The security and trustworthiness of AI agents are paramount for user adoption and interaction. Vulnerabilities in mobile AI agents can erode user trust, impacting their willingness to engage with these technologies for personal tasks. Understanding these security risks is crucial for designing AI systems that users can rely on, especially when they handle sensitive personal information and perform automated actions on the user's behalf.

## Sources

*   [Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth](http://arxiv.org/abs/2612.40648v1)

## Related pages

*   [[trust]]
*   [[human-ai-interaction]]