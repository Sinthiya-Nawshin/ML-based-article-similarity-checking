# End-to-End Scientific Article Plagiarism & AI-Detection Agent

**Repository:** [Sinthiya-Nawshin/ML-based-article-similarity-checking](https://github.com/Sinthiya-Nawshin/ML-based-article-similarity-checking)  
**Dataset Reference:** [`data/samples.json`](https://github.com/Sinthiya-Nawshin/ML-based-article-similarity-checking/blob/main/data/samples.json)

## System Conceptualization
This module conceptualizes the hybrid article similarity and authenticity pipeline as a single **AI Agent** that evaluates a suspicious excerpt (`x_suspicious`) alongside an optional candidate source (`x_source`) to classify the text into one of four forensic categories (`y_class_id` 0–3):

1. **Data Understanding:** Inspects `x_suspicious` and checks whether `x_source` is present or `null`. Extracts domain terminology, syntactic phrasing, and stylometric cues.
2. **Inference (Dual-Branch Evaluation):**
   - **AI-Text Authorship Signal:** Determines whether `x_suspicious` exhibits human academic writing patterns or LLM-generated stylometry (e.g., formulaic transitions, buzzword density, exaggerated claims).
   - **Smith-Waterman Alignment Signal:** Measures local sequence and semantic overlap between `x_suspicious` and `x_source` (`Low` if `x_source` is `null` or unrelated; `High` if sequence/concept alignment is strong).
3. **Reasoning (Decision Fusion):** Combines both signals into a `fusion_rationale` to resolve the exact class:
   - `0` (`clean`): Human authorship + Low alignment
   - `1` (`classic_plagiarism`): Human authorship + High alignment
   - `2` (`llm_paraphrased`): LLM authorship + High alignment
   - `3` (`llm_generated`): LLM authorship + Low alignment / `x_source: null`
4. **Output Generation ($y$):** Returns structured JSON containing `y_label`, `y_class_id`, and `fusion_rationale`.
