# Update the markdown spec to remove "predicted_category" from the dataset schema

spec_md_updated = """# RAG Evaluation Specification (Acute vs Chronic Categorization)

## Objective
Evaluate whether the Retrieval-Augmented Generation (RAG) system correctly distinguishes between **acute/inflammatory pancreatic conditions (pancreatitis)** and **chronic/neoplastic pancreatic conditions (tumors/cancer)**.

This eval set is designed for **categorization only**: the model output should be judged as either `ACUTE` or `CHRONIC`. No fine-grained rubric scoring is required at this stage.

---

## Task Definition
- **Input (Query):** A natural language veterinary case description (e.g., "Dog presenting with acute pancreatitis, recommend management").  
- **Ground Truth (Category):**
  - `ACUTE` → Refers to conditions like acute pancreatitis, inflammatory presentations, sudden onset.  
  - `CHRONIC` → Refers to pancreatic tumors, masses, cancers, or long-term progressive disease.  

- **Model Prediction:** Generated text from the RAG pipeline.  
- **Eval Step:** Classify the model prediction as `ACUTE` or `CHRONIC`.  
- **Score:** 1 if category matches ground truth, 0 otherwise.

---

## Data Schema
Each eval example should contain only inputs and ground truth:
```json
{
  "id": "unique identifier",
  "query": "the input case description",
  "ground_truth_category": "ACUTE or CHRONIC"
}