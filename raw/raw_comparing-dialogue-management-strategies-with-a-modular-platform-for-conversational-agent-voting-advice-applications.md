# Comparing Dialogue Management Strategies with a Modular Platform for Conversational Agent Voting Advice Applications

## Authors
* [Not specified in provided text, assumed to be the authors of the arXiv paper]

## Date
* [Not specified in provided text, assumed to be the date of the arXiv paper submission]

## Abstract
Voting Advice Applications (VAAs) rely on questionnaires to recommend parties or candidates to voters. However, voters perceive some of the VAA statements as too complex to answer meaningfully. In this paper, we present a platform that integrates a conversational agent into a VAA to support users in asking questions, reflecting on their preferences, and giving better-informed responses. The LLM-based chatbot contains specialized modules for guardrails, query routing, factual retrieval, and per-turn stance classification. It supports two dialogue management strategies: a reactive assistant and a proactive interviewer. We evaluate the modules on dedicated datasets and compare the two strategies in a user study with 75 participants. Users of the assistant mainly ask factual questions, whereas users of the interviewer mainly answer the chatbot's yes/no questions and state their own opinion more often. At the same time, participants tend to rate the interviewer as revealing a political stance of its own and as steering them toward an answer more than the assistant, with no conclusive differences in usability ratings, political interest, or vote certainty. The open-source platform is intended to support the community in investigating how different dialogue management strategies in conversational VAAs affect users' political knowledge and engagement.

## Keywords
* Voting Advice Applications
* Conversational Agents
* Stance Classification
* Dialogue Management
* Retrieval-Augmented Generation

## Key Findings
* **Platform for Conversational VAAs:** The paper introduces a modular platform that integrates a conversational agent into Voting Advice Applications (VAAs) to enhance user experience and information gathering.
* **Dialogue Management Strategies:** Two strategies were compared: a reactive assistant and a proactive interviewer.
* **User Interaction Differences:**
    * Users interacting with the reactive assistant tended to ask more factual questions.
    * Users interacting with the proactive interviewer tended to answer yes/no questions and express their opinions more frequently.
* **Perceived Bias and Influence:**
    * The proactive interviewer was more often perceived by participants as revealing its own political stance.
    * The proactive interviewer was also perceived as steering users toward an answer more than the reactive assistant.
* **Usability and Engagement:** There were no conclusive differences found in usability ratings, political interest, or vote certainty between the two strategies.
* **Platform Goal:** The open-source platform aims to facilitate research into how different dialogue management strategies in conversational VAAs impact users' political knowledge and engagement.

## Evaluation
* A user study with 75 participants was conducted to compare the two dialogue management strategies.
* Modules of the LLM-based chatbot (guardrails, query routing, factual retrieval, per-turn stance classification) were evaluated on dedicated datasets.