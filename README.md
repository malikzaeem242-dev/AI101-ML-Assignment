# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Details |
| :--- | :--- |
| **Student Name** | Zaeem Jamil |
| **Roll Number** | 70177742 |
| **Section** | C |
| **Course** | Introduction to Artificial Intelligence (AI-101) — Fall 2026 |
| **Instructor** | Dr. Muhammad Awais, AI Architect, Department of Intelligent Systems, The University of Lahore |
| **GitHub Repository** | [https://github.com/malikzaeem242-dev/AI101-ML-Assignment-70177742](https://github.com/malikzaeem242-dev/AI101-ML-Assignment-70177742) |

---

## Submission Summary (All 9 Tasks Across Pools A, B, and C)

This repository completes **all 9 tasks** across the three required data modalities (**3 graded primary tasks: `A1`, `B1`, `C1`** and **6 bonus tasks: `A2`, `A3`, `B2`, `B3`, `C2`, `C3`**). Every task directory contains a standalone executed Jupyter notebook (top-to-bottom with fixed seed `42` and saved outputs), generated `figures/`, a dataset download guide in `data/README.md`, and a two-column IEEE-formatted PDF report under `report/` with TeX/HTML sources in `report/source/`.

| Pool & Modality | Task ID | Role | Problem Title | Notebook | Report PDF |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Pool A: Numerical** | `A1` | **Graded** | Breast Cancer Diagnosis (Classification) | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177742_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70177742_A1_Report.pdf) |
| **Pool A: Numerical** | `A2` | Bonus | Concrete Compressive Strength (Regression) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177742_A2_Report.pdf](A2_Concrete_Strength/report/70177742_A2_Report.pdf) |
| **Pool A: Numerical** | `A3` | Bonus | Dry Bean Varieties (Multi-Class Classification) | [A3_notebook.ipynb](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70177742_A3_Report.pdf](A3_Dry_Bean_Varieties/report/70177742_A3_Report.pdf) |
| **Pool B: Mixed (Num+Text)** | `B1` | **Graded** | Fraudulent Job Postings (Imbalanced Clf + Ablation) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177742_B1_Report.pdf](B1_Fake_Job_Postings/report/70177742_B1_Report.pdf) |
| **Pool B: Mixed (Num+Text)** | `B2` | Bonus | Wine Critic Scores (Text+Meta Regression) | [B2_notebook.ipynb](B2_Wine_Review_Scores/B2_notebook.ipynb) | [70177742_B2_Report.pdf](B2_Wine_Review_Scores/report/70177742_B2_Report.pdf) |
| **Pool B: Mixed (Num+Text)** | `B3` | Bonus | E-Commerce Clothing Review Ratings (Ordinal/Multi-Class) | [B3_notebook.ipynb](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177742_B3_Report.pdf](B3_Clothing_Review_Ratings/report/70177742_B3_Report.pdf) |
| **Pool C: Seq2Seq** | `C1` | **Graded** | English-to-Urdu Neural Machine Translation | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70177742_C1_Report.pdf](C1_English_Urdu_NMT/report/70177742_C1_Report.pdf) |
| **Pool C: Seq2Seq** | `C2` | Bonus | Abstractive Summarisation of BBC News (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177742_C2_Report.pdf](C2_News_Summarisation/report/70177742_C2_Report.pdf) |
| **Pool C: Seq2Seq** | `C3` | Bonus | Image Captioning on Flickr8k | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177742_C3_Report.pdf](C3_Image_Captioning/report/70177742_C3_Report.pdf) |

---

## Repository Structure

```text
AI101-ML-Assignment/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer_Diagnosis/
│   ├── A1_notebook.ipynb
│   ├── data/README.md
│   ├── figures/
│   └── report/
│       ├── 70177742_A1_Report.pdf
│       └── source/
├── ... (A2, A3, B1, B2, B3, C1, C2, C3 follow the exact same layout)
```

---

## Setup & Reproduction Instructions

1. **Create and activate a Python 3.10+ virtual environment**, then install dependencies:
   ```bash
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # Linux/macOS:        source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Download datasets and pretrained weights (optional auto-download in notebooks):**
   - Raw datasets and large checkpoints (>50 MB) are excluded via `.gitignore`.
   - Follow the per-task instructions in each folder's `data/README.md` (`A1`..`C3`) to populate `data/` (using `scikit-learn`, `ucimlrepo`, `kagglehub`, `datasets`, and Hugging Face / `torchvision`).

3. **Re-execute any notebook top-to-bottom (`random_state=42`):**
   ```bash
   cd A1_Breast_Cancer_Diagnosis
   jupyter nbconvert --to notebook --execute --inplace A1_notebook.ipynb
   ```

---

## Academic Integrity & AI Disclosure

See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for the complete general and per-task AI assistance disclosure statement.
