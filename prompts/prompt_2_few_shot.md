# Prompt 2: Few-Shot Evaluation (Using `data/samples.json`)

## Purpose
Extends Prompt 1 by giving the AI Agent four calibrated `(X, y)` ground-truth examples from `data/samples.json` before asking it to classify the new input $X$.

---

## Prompt

### Instructions
You are an End-to-End Scientific Article Similarity AI Agent. Use the four reference examples below to calibrate your judgment, then process the final **Target Input X** through Data Understanding, Inference, Reasoning, and Output Generation.

---

### Reference Examples (from `data/samples.json`)

**Example 1 (`EX-001` — Class 0)**
* **Input X:** `{"x_suspicious": "In our framework, the high-resolution patch-based U-Net is trained on 3D CT scans using a semi-supervised Mean Teacher paradigm. By explicitly weighting the consistency loss, the model effectively balances labeled and unlabeled data during the optimization phase.", "x_source": "The standard U-Net architecture has been widely adapted for 3D medical image segmentation, utilizing contracting and expanding paths to retain spatial resolution."}`
* **Output y:** `{"y_label": "clean", "y_class_id": 0, "fusion_rationale": "AI-Text Classifier = Human, Smith-Waterman Alignment = Low."}`

**Example 2 (`EX-002` — Class 1)**
* **Input X:** `{"x_suspicious": "Semi-supervised learning algorithms using Mean Teacher and MixMatch frameworks were executed on the HPC cluster. The analysis of code and LaTeX manuscripts shows resolution trade-offs for pancreatic cancer detection.", "x_source": "We executed semi-supervised learning algorithms, specifically Mean Teacher and MixMatch frameworks, on the HPC cluster. Our analysis of the code and LaTeX manuscripts demonstrates significant resolution trade-offs for pancreatic cancer detection in CT scans."}`
* **Output y:** `{"y_label": "classic_plagiarism", "y_class_id": 1, "fusion_rationale": "AI-Text Classifier = Human, Smith-Waterman Alignment = High."}`

**Example 3 (`EX-003` — Class 2)**
* **Input X:** `{"x_suspicious": "Leveraging a high-performance computing environment, we deployed a Mean Teacher architecture to segment pancreatic tumors. This semi-supervised approach mitigates the necessity for fully annotated CT datasets while maintaining diagnostic precision.", "x_source": "The Mean Teacher model was trained on the HPC cluster to perform pancreatic tumor segmentation. This semi-supervised method reduces the need for large, fully labeled CT datasets without sacrificing accuracy."}`
* **Output y:** `{"y_label": "llm_paraphrased", "y_class_id": 2, "fusion_rationale": "AI-Text Classifier = LLM, Smith-Waterman Alignment = High."}`

**Example 4 (`EX-004` — Class 3)**
* **Input X:** `{"x_suspicious": "Recent advancements in quantum-accelerated U-Nets have revolutionized pancreatic cancer screening. By utilizing hyper-dimensional voxel mapping, these networks achieve a 100% dice score on unlabelled datasets, completely eliminating the need for radiological review.", "x_source": null}`
* **Output y:** `{"y_label": "llm_generated", "y_class_id": 3, "fusion_rationale": "AI-Text Classifier = LLM, Smith-Waterman Alignment = Low (Source-less synthetic generation)."}`

---

### Target Input X
```json
{
  "x_suspicious": "By integrating dense sentence embeddings with local sequence alignment, the proposed pipeline accurately flags rewritten methodology sections in biomedical papers.",
  "x_source": "Our pipeline combines dense sentence embeddings and local sequence alignment to detect rewritten methodology sections within biomedical manuscripts."
}
