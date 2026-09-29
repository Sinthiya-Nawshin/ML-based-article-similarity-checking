# Machine Learning-Based Scientific Article Similarity and AI-Text Detection

This directory contains the evaluation dataset for the hybrid scientific article similarity checking pipeline detailed in this repository. To effectively address the sophisticated nature of modern academic misconduct, the data is structured as $(X, y)$ pairs evaluated specifically at the paragraph level. The input feature space, $X$, represents a suspicious candidate paragraph paired with its closest semantic match retrieved from a source corpus using Sentence-BERT (SBERT) contextual embeddings. The target label, $y$, encapsulates the system's final decision-fusion verdict: Clean, Classic Plagiarism, LLM-Paraphrased Plagiarism, or LLM-Generated Content. By fusing Smith-Waterman structural alignment scores with an independent AI-text classifier, these dataset examples demonstrate the pipeline's ability to move beyond simple lexical matching to successfully detect both traditional human obfuscation and source-less synthetic text.

## Dataset Examples: Scientific Article Similarity Checking

This directory contains sample $(X, y)$ pairs demonstrating the evaluation capabilities of the hybrid plagiarism detection pipeline. Because this system operates at the paragraph level, each $X$ input consists of a suspicious candidate paragraph and a retrieved source paragraph. 

The target $y$ maps to the final decision fusion verdict, combining both the Smith-Waterman structural alignment score and the AI-text classification label.

## Data Schema

*   **`x_suspicious`**: The paragraph under evaluation extracted from the candidate document.
*   **`x_source`**: The highest-scoring reference paragraph retrieved from the source corpus via Sentence-BERT (SBERT) cosine similarity. If no source exists, this value is `null`.
*   **`y_label`**: The textual classification of the fusion verdict.
*   **`y_class_id`**: The integer mapping of the verdict $\{0, 1, 2, 3\}$.

## Classification Categories

1.  **Clean (Class 0):** The AI classifier labels the text as human, and the alignment score is low.
2.  **Classic Plagiarism (Class 1):** The AI classifier labels the text as human, but the alignment score is high (indicating copy-pasting or manual patchwriting).
3.  **LLM-Paraphrased Plagiarism (Class 2):** The AI classifier labels the text as LLM-generated, and the alignment score is high (indicating an LLM was used to rewrite a specific source).
4.  **LLM-Generated Content (Class 3):** The AI classifier labels the text as LLM-generated, and the alignment score is low (indicating synthetic, source-less "hallucinated" content).

## Example Scenarios

* **EX-001 (Clean):** Represents authentic human writing where the AI classifier detects human authorship and the Smith-Waterman alignment score remains low. The text discusses semi-supervised Mean Teacher paradigms without demonstrating structural overlap with the retrieved source.
* **EX-002 (Classic Plagiarism):** Demonstrates traditional copy-pasting or manual patchwriting. The classifier flags the text as human, but the Smith-Waterman algorithm detects high structural alignment with the source paragraph detailing HPC cluster execution and MixMatch frameworks.
* **EX-003 (LLM-Paraphrased Plagiarism):** Illustrates the use of a Large Language Model to disguise stolen work. The classifier identifies the text as AI-generated, while the alignment step successfully maps the underlying semantic sequence back to the original source.
* **EX-004 (LLM-Generated Content):** Captures fully synthetic text that lacks any real provenance. The classifier strongly flags the text as LLM-generated, and the alignment score remains low because no semantic match exists in the source corpus.

Refer to the [samples.JSON](https://github.com/Sinthiya-Nawshin/ML-based-article-similarity-checking/blob/main/data/samples.json) file for structured examples.
