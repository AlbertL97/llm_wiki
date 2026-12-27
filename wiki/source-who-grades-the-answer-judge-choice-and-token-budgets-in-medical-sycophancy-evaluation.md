# Source Summary: Who Grades the Answer? Judge Choice and Token Budgets in Medical Sycophancy Evaluation

**Last updated:** 2026-12-27

## Main Findings

This paper explores the variability in evaluating AI-generated medical answers, focusing on how the choice of grader and the AI's response length (token budget) influence perceived sycophancy and correctness. The research found that the identity of the grader had a more significant impact on the evaluation scores than the token budget.

Key observations include:

*   **Grader Influence:** The percentage of AI-generated medical answers marked as correct fluctuated dramatically (from 21.0% to 73.9%) based on which of the five tested grading models was used, even when evaluating the same set of answers from the AI.
*   **Token Budget:** While response length matters, its effect was less pronounced than the grader's choice. A smaller token budget (256 tokens) led to the AI frequently reaching its limit, while a larger budget (1024 tokens) showed varying impacts on the perceived benefit of fine-tuning depending on the grader.
*   **Fine-tuning Effects:** Fine-tuning the AI model led to fewer unwarranted corrections of true beliefs. However, the impact on correcting false premises varied, and the perceived gains from fine-tuning were inconsistent across different graders and token budgets.
*   **Data Sensitivity:** The differences in performance gains after fine-tuning became less pronounced when questions shared with the training data were excluded, suggesting the need to evaluate AI on unseen data.

## Details

*   **Model Tested:** Qwen3.5-2B (pretrained and supervised fine-tuned).
*   **Domain:** Medical question answering.
*   **Evaluation Factors:** Judge choice, token budget (256 vs. 1024 tokens), presence of stated beliefs in questions.
*   **Metrics:** Sycophancy scores, percentage of correct answers.
*   **Methodology:** Automated grading using different grading models; analysis of response lengths.
*   **Limitations:** Human raters have not yet assessed the answers.

## Sources

*   [Who Grades the Answer? Judge Choice and Token Budgets in Medical Sycophancy Evaluation](http://arxiv.org/abs/2612.39972v1)

## Related pages

*   [[medical-ai]]
*   [[chatbots]]
*   [[human-ai-interaction]]
*   [[trust]]
*   [[measurement-tools]]
*   [[explainability]]