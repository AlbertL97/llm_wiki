# About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents

## Introduction
This paper addresses the privacy concerns arising from Large Language Model (LLM)-based conversational agents (CAs) referencing individuals not directly involved in the interaction. These individuals are termed 'conversational third parties' (CTPs).

## DRIP Taxonomy
To facilitate the study of CTP references, the authors introduce DRIP, a taxonomy with four key dimensions:
*   **Domain:** The social context of the interaction (e.g., legal, financial).
*   **Referent:** The type of CTP being discussed (e.g., named other, fictional character).
*   **Identifiability:** The ease with which the CTP can be identified (e.g., directly identifiable).
*   **Purpose:** The intended action regarding the CTP (e.g., edit, transform).

## Methodology and Findings
*   A pipeline was developed to screen messages for CTPs and annotate them using the DRIP taxonomy.
*   Application to the WildChat-4.8M dataset revealed that 65% of screened messages involved CTPs.
*   Over 370,000 annotations for directly identifiable CTPs were made.
*   DRIP subcategories were found to co-vary, indicating that the context of CTP discussion (e.g., referent type) influences the nature and potential risks of the reference.

## Implications and Conclusion
*   Certain combinations of DRIP dimensions highlight heightened risks of privacy violations and other harms.
*   The paper demonstrates how targeted harm assessments can be conducted using the DRIP framework.
*   Effective evaluation and governance of CAs require considering the privacy of absent individuals mentioned in conversations.
*   DRIP offers a shared vocabulary to identify high-risk CTP references and direct safeguards.

## Sources
*   About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents (arXiv:2612.37647v1)

## Last updated
2026-12-23

## Related pages
*   [[human-ai-interaction]]
*   [[trust]]
*   [[chatbots]]