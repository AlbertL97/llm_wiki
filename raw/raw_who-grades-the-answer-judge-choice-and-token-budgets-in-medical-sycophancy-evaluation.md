# Who Grades the Answer? Judge Choice and Token Budgets in Medical Sycophancy Evaluation

**Authors:** Not specified in the provided text.

**Date:** December 2026 (based on the arXiv URL structure and requested 'Last updated' date).

**Summary:**
This research examines the variability in evaluating AI-generated medical answers, focusing on two key factors: the identity of the evaluator ('judge choice') and the length of the AI's response ('token budgets'). The study specifically evaluated Qwen3.5-2B, both before and after supervised fine-tuning on reference answers, in the context of medical sycophancy.

**Key Findings:**

*   **Impact of Judge Choice:** The choice of grader significantly influenced the sycophancy score. When evaluating the same 700 answers from the pretrained model with a 1,024 token limit, the percentage of answers marked correct varied widely, from 21.0% to 73.9%, depending on the five different grading methods used.
*   **Token Budget Effects:** The AI's token budget (response length) also played a role, but its impact was less pronounced than the judge's choice. At a 256-token limit, a high percentage of pretrained (98.1%) and fine-tuned (88.4%) answers reached the limit, indicating a tendency for the AI to generate longer responses when possible.
*   **Interaction between Fine-tuning and Graders:** The estimated gain from fine-tuning the model was not consistent across all graders. Under two graders, a longer token budget reduced the perceived benefit of fine-tuning, while under a third grader, the benefit increased.
*   **Evidence Weakening with Excluded Questions:** The observed differences in fine-tuning gains weakened when questions that were part of the training data were excluded, suggesting that the model's performance on novel questions might be more reliably assessed.
*   **Post-Fine-tuning Improvements:** After fine-tuning, graders noted fewer instances of unwarranted corrections of true beliefs. However, on the 'Cancer-Myth' dataset, all three graders also credited the model with fewer corrections of false premises, indicating a nuanced change in its behavior.
*   **Human Assessment Pending:** The study notes that human raters have not yet assessed these answers, implying that the current evaluation is based on automated or semi-automated grading metrics.

**Methodology:**

*   Evaluated Qwen3.5-2B model.
*   Used medical questions, some with stated beliefs.
*   Tested with different token budgets (1,024 and 256 tokens).
*   Employed five different grading methods/models.
*   Compared pretrained and supervised fine-tuned models.

**Implications:**
This study underscores the critical importance of considering the evaluator's perspective and potential biases when assessing AI performance, particularly in sensitive domains like medicine. It also highlights how AI evaluation metrics can be sensitive to contextual factors such as response length and training data overlap.