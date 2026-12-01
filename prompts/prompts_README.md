# End-to-End Scientific Article Similarity AI Agent

**Repository:** [Sinthiya-Nawshin/ML-based-article-similarity-checking](https://github.com/Sinthiya-Nawshin/ML-based-article-similarity-checking)

## System Conceptualization
This module conceptualizes the hybrid scientific article similarity checking system (combining **SBERT semantic embeddings**, **Part-of-Speech structural features**, and **Smith-Waterman local sequence alignment**) as a unified, single **AI Agent**.

* **Input ($X$):** A pair of scientific article excerpts or abstracts (`Text A`, `Text B`).
* **Internal Agent Pipeline:**
  1. **Data Understanding:** Extracts core domain entities, research problem, and methodology terms.
  2. **Inference (Multi-Signal Evaluation):**
     - *Semantic Signal (SBERT):* Evaluates dense conceptual and topical overlap.
     - *Structural Signal (POS):* Evaluates syntactic and rhetorical pattern alignment.
     - *Local Alignment Signal (Smith-Waterman):* Identifies contiguous n-gram and sequence matches.
  3. **Reasoning:** Synthesizes all three signals to distinguish between *paraphrased reuse*, *shared domain/methodological overlap*, and *unrelated research*.
* **Output ($y$):** A structured similarity assessment containing individual signal scores (`0.00–1.00`), a final hybrid similarity score, a classification label, and an analytical justification.

## Files in `/prompts/`
* [`prompt_1_zero_shot.md`](https://github.com/Sinthiya-Nawshin/ML-based-article-similarity-checking/blob/main/prompts/prompt_1_zero_shot.md) — Zero-shot prompt evaluating a single new observation $X$.
* [`prompt_2_few_shot.md`](https://github.com/Sinthiya-Nawshin/ML-based-article-similarity-checking/blob/main/prompts/prompt_2_few_shot.md) — Few-shot prompt incorporating calibrated `(X, y)` pairs from Lab 1.2.
