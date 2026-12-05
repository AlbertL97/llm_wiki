## Plato: A Conversational Multimodal Chatbot for Real-World Meal Logging and Nutrition Analysis

**Authors:** Not specified in the provided text.
**Date:** 2026-12-05 (based on URL)

**Summary:**
This paper introduces Plato, an innovative conversational multimodal chatbot aimed at revolutionizing real-world meal logging and nutrition analysis. Traditional methods for tracking dietary intake, such as surveys or recalls, can be burdensome, while image-based logs, though popular for their low user burden, often miss crucial nutritional details not visible in photos (e.g., added sweeteners, blended ingredients, customizations).

Plato addresses this fundamental limitation by employing a conversational approach. It leverages follow-up questions to clarify ambiguities in meal images, such as the specific type of cheese, additions like sweeteners, or hidden ingredients like condiments. This interactive, multimodal strategy significantly enhances the accuracy of dietary logs.

The system outputs item names and codes, quantities, energy, and macronutrients, along with confidence scores for each prediction. An evaluation on a large dataset of 12,115 meal images and 2,102 unique items demonstrated Plato's effectiveness:

*   **Improved Item Recognition:** Follow-up questions increased the F1 score for item recognition from 0.86 to 0.98.
*   **Enhanced Nutrient Estimation:** The mean absolute error for energy estimation decreased from 132 to 121 kcal.
*   **Accurate Food Code Mapping:** The distance for mapping items to food codes was reduced from 3.32 to 1.99.

The authors conclude that conversational meal logging, as exemplified by Plato, can facilitate scalable yet low-burden dietary tracking, potentially advancing the field of nutritional epidemiology.