# AI-101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) — Fall 2026  
**Institution:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais, AI Architect

## Student Details

| Field | Value |
|---|---|
| **Student Name** | Ammailah Fatimah |
| **SAP ID** | 70177720 |
| **Section** | BSRAI (Section B) |
| **GitHub Username** | ammailah |
| **Graded Tasks (3)** | **A1** (Pool A), **B1** (Pool B), **C2** (Pool C) |
| **Bonus Tasks (6)** | A2, A3, B2, B3, C1, C3 (All 9 tasks attempted) |

> *Note: Update Ammailah Fatimah, 70177720, BSRAI (Section B), and ammailah before pushing to GitHub, and rename the repository and report PDFs with your actual Roll Number.*

## Tasks Overview

| ID | Pool | Task | Role | Notebook | Report |
|---|---|---|---|---|---|
| **A1** | Pool A (Numerical) | Breast Cancer Diagnosis | **Graded** | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [PDF](A1_Breast_Cancer/report/70177720_A1_Report.pdf) / [TeX](A1_Breast_Cancer/report/source/70177720_A1_Report.tex) |
| **A2** | Pool A (Numerical) | Concrete Compressive Strength | Bonus | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [PDF](A2_Concrete_Strength/report/70177720_A2_Report.pdf) / [TeX](A2_Concrete_Strength/report/source/70177720_A2_Report.tex) |
| **A3** | Pool A (Numerical) | Dry Bean Varieties | Bonus | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [PDF](A3_Dry_Bean/report/70177720_A3_Report.pdf) / [TeX](A3_Dry_Bean/report/source/70177720_A3_Report.tex) |
| **B1** | Pool B (Mixed) | Fraudulent Job Postings | **Graded** | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [TeX](B1_Fake_Job_Postings/report/source/70177720_B1_Report.tex) |
| **B2** | Pool B (Mixed) | Wine Critic Scores | Bonus | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [TeX](B2_Wine_Reviews/report/source/70177720_B2_Report.tex) |
| **B3** | Pool B (Mixed) | Clothing Review Star Ratings | Bonus | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [TeX](B3_Clothing_Reviews/report/source/70177720_B3_Report.tex) |
| **C1** | Pool C (Seq2Seq) | English → Urdu NMT | Bonus | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [TeX](C1_English_Urdu_NMT/report/source/70177720_C1_Report.tex) |
| **C2** | Pool C (Seq2Seq) | BBC News Summarisation (XSum) | **Graded** | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [TeX](C2_News_Summarisation/report/source/70177720_C2_Report.tex) |
| **C3** | Pool C (Seq2Seq) | Image Captioning (Flickr8k) | Bonus | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [TeX](C3_Image_Captioning/report/source/70177720_C3_Report.tex) |

## How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Pool A (A1, A2, A3):** Run locally on CPU. Datasets load automatically via `scikit-learn` (A1) and `ucimlrepo` (A2, A3). Already executed with all outputs and PDF reports generated.
3. **Pool B (B1, B2, B3):** Download datasets from Kaggle (see each task's `data/README.md`) or attach directly on Kaggle Notebooks, then run `B*_notebook.ipynb` top-to-bottom.
4. **Pool C (C1, C2, C3):** Run on Google Colab (T4 GPU) or Kaggle Notebooks (GPU). C1 and C2 download automatically from Hugging Face `datasets`; C3 attaches Flickr8k on Kaggle.
5. **Reports:** Compile any `.tex` file on Overleaf (IEEEtran two-column format) or update with your executed Pool B / Pool C numbers to produce the 2-page `<RollNo>_<TaskID>_Report.pdf`.

## Random Seed & Reproducibility
All experiments fix `RANDOM_SEED = 42` across NumPy, scikit-learn, and PyTorch. All scalers, imputers, vectorizers, and encoders are fitted strictly on the training split inside `sklearn.pipeline.Pipeline` / `ColumnTransformer` to prevent data leakage.
