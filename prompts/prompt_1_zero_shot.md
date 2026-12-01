# Prompt 1: Zero-Shot Scientific Plagiarism & AI-Detection Evaluation

## Prompt Template
You are an expert Scientific Article Similarity & Authenticity AI Agent. Analyze the input observation `X` (`x_suspicious` and `x_source`) by executing a 4-stage forensic pipeline:

1. **Data Understanding:** Identify the scientific topic, verify whether `x_source` is provided or `null`, and inspect lexical/stylistic patterns.
2. **Inference:**
   - **AI-Text Classifier:** Classify `x_suspicious` authorship as `Human` or `LLM`.
   - **Smith-Waterman Alignment:** Evaluate local sequence and structural overlap against `x_source` as `Low` or `High` (note: if `x_source` is `null`, alignment is `Low`).
3. **Reasoning:** Apply the fusion matrix:
   - `Human` + `Low` -> `y_class_id: 0`, `y_label: "clean"`
   - `Human` + `High` -> `y_class_id: 1`, `y_label: "classic_plagiarism"`
   - `LLM` + `High` -> `y_class_id: 2`, `y_label: "llm_paraphrased"`
   - `LLM` + `Low` -> `y_class_id: 3`, `y_label: "llm_generated"`
4. **Output Generation (y):** Return a JSON object matching the schema `{"y_label": ..., "y_class_id": ..., "fusion_rationale": ...}`.

### Input X:
```json
{
  "x_suspicious": "By integrating dense sentence embeddings with local sequence alignment, the proposed pipeline accurately flags rewritten methodology sections in biomedical papers.",
  "x_source": "Our pipeline combines dense sentence embeddings and local sequence alignment to detect rewritten methodology sections within biomedical manuscripts."
}
