# About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents

**Authors:** Not specified in the provided text.

**Date:** Not specified in the provided text (arXiv ID suggests a potential publication date).

**Summary:**

Interactions with conversational agents (CAs) built on large language models (LLMs) often involve references to individuals who are not directly participating in the conversation, termed 'conversational third parties' (CTPs). This paper introduces DRIP, a novel taxonomy designed to systematically study these CTP references. DRIP categorizes CTP-related messages along four dimensions:

*   **Domain:** The social context of the request (e.g., legal, financial).
*   **Referent:** The type of CTP discussed (e.g., a named individual, a fictional character).
*   **Identifiability:** How easily the CTP can be identified (e.g., directly identifiable, ambiguous).
*   **Purpose:** The action requested concerning the CTP (e.g., editing information, transforming material).

The authors developed a pipeline to screen messages for CTPs and annotate them according to DRIP. When applied to the WildChat-4.8M dataset, the pipeline found that 65% of screened messages (200,829 out of 308,962) contained CTP references, resulting in over 370,000 annotations for directly identifiable CTPs.

The research demonstrates that the co-variation of DRIP subcategories is significant; for instance, the manner and reason for discussing CTPs often depend on the specific referent type. This interplay suggests that certain combinations of DRIP dimensions pose a higher risk of privacy violations and other harms.

By examining real-world messages from specific DRIP cross-sections, the paper illustrates how targeted harm assessments can be conducted. The authors argue that a comprehensive evaluation and governance of CAs must extend beyond the immediate user to include the privacy of absent individuals mentioned in interactions. DRIP provides a standardized vocabulary to identify high-risk CTP references and guide the implementation of appropriate safeguards.