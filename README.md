# 6CM511 Coursework 2 Technical Artefact (Case Study 4)
**Student ID:** `100722332` | **Module:** 6CM511 – Modelling and Evaluating Emerging Technologies (University of Derby, 2026–27)

## Overview
This repository contains the fully reproducible technical artefact accompanying the CW2 business report:
*Modelling, Empirical Validation, and Strategic Deployment of a Generative AI Student Support Assistant*.

All four notebooks build upon the synthetic Northfield University Case Study 4 Starter Kit (`40` policy documents, `74` official test questions, `717,600` hourly academic-year queries) with substantial methodological, economic, and empirical upgrades.

## Repository Structure
```text
CW2/
├── artefact/
│   ├── 6CM511_CaseStudy4_GenAI_Assistant_GPU_Starter_Kit/   # Original synthetic dataset
│   ├── notebooks_upgraded/
│   │   ├── 01_rag_upgraded_evaluation.ipynb     # PII redaction, 90-Q benchmark, TF-IDF vs BM25 vs Hybrid, threshold utility
│   │   ├── 02_gpu_sizing_and_carbon.ipynb       # RTX 4060 + 7 DC GPUs, KV-cache sensitivity, UK DESNZ 2024 carbon model
│   │   ├── 03_tco_sensitivity_and_mcda.ipynb    # Cited 2025/26 pricing, 0.25 FTE MLOps fix, Hybrid Cloud, Break-even, Tornado, MCDA
│   │   └── 04_local_llm_rtx4060_benchmark.ipynb # Live Qwen2.5-3B-Instruct (INT4) Ollama benchmark on RTX 4060 GPU (n=30)
│   └── README.md
├── figures/                                     # 6 publication-grade 300-DPI figures + JSON metrics
└── report/
    └── 100722332_6CM511_CW2_Report.docx         # Anonymous CW2 Business Report (2,832 body words)
```

## Quick Reproduction Steps
1. **Install Python Dependencies (Python 3.10+):**
   ```bash
   pip install pandas numpy matplotlib scikit-learn scipy requests nbconvert ipykernel
   ```
2. **Run Core Modelling Notebooks (CPU-only, < 45 seconds total):**
   Execute `01_rag_upgraded_evaluation.ipynb`, `02_gpu_sizing_and_carbon.ipynb`, and `03_tco_sensitivity_and_mcda.ipynb` in order.
3. **Reproduce Live Local LLM Benchmark (Optional, requires 8 GB+ CUDA GPU + Ollama):**
   - Install Ollama (`v0.40+`) and import `Qwen2.5-3B-Instruct` (`Q4_K_M`, 1.93 GB) as `qwen2.5-3b-rag`.
   - Execute `04_local_llm_rtx4060_benchmark.ipynb` (~70 seconds on NVIDIA RTX 4060 Laptop GPU).

## Key Verified Results
| Metric | Value | Source Notebook |
| :--- | :--- | :--- |
| Hybrid Top-1 / Top-3 Retrieval Recall (`n = 90`) | `79.0%` / `94.7%` | NB01 |
| Live `Qwen2.5-3B-INT4` Key-Fact Accuracy (`n = 30`) | `80.0%` | NB04 |
| Live `Qwen2.5-3B-INT4` Safe Refusal / Hallucination | `100.0%` / `0.0%` | NB04 |
| RTX 4060 Measured Speed vs. 60%-BW Theory | `92.2 tok/s` vs. `79.6 tok/s` (`+15.9%`, P95 `0.66 s`) | NB04 & NB02 |
| Annual TCO at 1×: Hybrid Tiered Cloud vs. In-House L40S | `£1,964/yr` vs. `£35,359/yr` (`77.8%` ops staff) | NB03 |
| Weighted MCDA Winner (Balanced / Cost-Constrained) | **Hybrid Tiered Cloud** (`85.3` / `88.6`) | NB03 |
