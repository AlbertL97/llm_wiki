# A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt

**Authors:** Not specified in the provided text.
**Date:** 2026-12-05 (based on URL structure and assumed publication context)

**Abstract:** Generative AI chatbot services increasingly answer user prompts by retrieving and synthesising web content, intensifying tensions over the bots that scour the open web. In the absence of other low-barrier technical solutions, the Robots Exclusion Protocol (robots.txt) remains the primary way for web publishers to grant or deny bots access to their content. This voluntary consent system is in crisis, yet prior evidence is largely observational, and to our knowledge no controlled audit of GenAI chatbot services' compliance exists. Moreover, providers now run separate pipelines for training data collection, search indexing, and prompt-time retrieval, so honouring a consent signal in one pipeline need not carry over to another.

**Key Findings:**

*   **Problem:** Generative AI chatbots rely heavily on web content, creating a need for clear consent mechanisms for web scraping, with robots.txt being the primary tool.
*   **Asymmetry in Consent:** Chatbot services have separate pipelines for data collection, indexing, and retrieval, meaning consent respected in one might not be in others.
*   **Methodology:** A controlled honeypot audit was conducted over 120 days using six chatbot services, 24 synthetic researcher profiles, and four consent-signal settings.
*   **Compliance Varies:** Four out of six providers largely honored consent signals when initially published.
*   **Lifting Restrictions:** Several providers resumed retrieval of content within days when a restriction was lifted.
*   **Withdrawal Issues:** When consent was withdrawn, retrieval of already indexed content changed very little, a gap identified in prior research.
*   **Root Cause:** The agents reading robots.txt directives are often different from the agents fetching content for prompts, making consent withdrawal ineffective.
*   **Implications:** This asymmetry raises concerns for fairness and AI governance, placing the burden of consent on content producers with less technical leverage.
*   **Contribution:** The paper provides a reusable honeypot method for auditing inference-time compliance of AI systems.