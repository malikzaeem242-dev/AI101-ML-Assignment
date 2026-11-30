# AI Use Disclosure — AI-101 Machine Learning Assignment (All 9 Tasks)

**Student:** Zaeem Jamil | **Roll No.:** 70177742 | **Section:** C  
**Repository:** https://github.com/malikzaeem242-dev/AI101-ML-Assignment-70177742  

---

## General Statement
I used **Gemini 4 Hydrogen (via Antigravity IDE)** for generating boilerplate Python/Jupyter code for data preprocessing, EDA plotting, `scikit-learn` / `PyTorch` / `Transformers` model training and evaluation pipelines, and LaTeX/HTML report formatting across the nine assignment tasks. All experiments, metrics, plots, error analyses, and conclusions were produced by executing every notebook top-to-bottom locally and verifying all reported numbers directly against the executed notebook outputs. I understand and take full responsibility for every line of code, result, and analysis submitted in this repository.

---

## Per-Task Disclosure

### Pool A — Numerical Tasks
- **Task A1 (Breast Cancer Diagnosis):** I used Gemini 4 Hydrogen for generating boilerplate Python/Jupyter code for EDA plots, `scikit-learn` `Pipeline`/`GridSearchCV` evaluation, clinical threshold sweeps, and report formatting in `A1_notebook.ipynb` and `70177742_A1_Report.pdf`. Verified by executing `A1_notebook.ipynb` top-to-bottom locally and checking all CV/test metrics against `scikit-learn` outputs.
- **Task A2 (Concrete Compressive Strength):** I used Gemini 4 Hydrogen for generating boilerplate Python/Jupyter code for EDA visualizations, `water/cement` and `log(age)` feature engineering, `GridSearchCV` regression comparison, and report formatting in `A2_notebook.ipynb` and `70177742_A2_Report.pdf`. Verified by executing `A2_notebook.ipynb` top-to-bottom locally and checking all RMSE/MAE/R² tables and residual plots.
- **Task A3 (Dry Bean Varieties):** I used Gemini 4 Hydrogen for generating boilerplate Python/Jupyter code for EDA plots, stratified 70/15/15 tuning, `class_weight` comparison, PCA dimensionality curves, and report formatting in `A3_notebook.ipynb` and `70177742_A3_Report.pdf`. Verified by executing `A3_notebook.ipynb` top-to-bottom locally and inspecting per-class recall and confusion matrices.

### Pool B — Mixed (Numerical + Text) Tasks
- **Task B1 (Fraudulent Job Postings):** I used Gemini 4 Hydrogen for generating boilerplate Python/Jupyter code for HTML text cleaning, `ColumnTransformer` pipelines, PR-AUC/threshold optimization, 3-way modality ablation, and report formatting in `B1_notebook.ipynb` and `70177742_B1_Report.pdf`. Verified by executing `B1_notebook.ipynb` top-to-bottom locally and inspecting ablation tables and false-positive examples.
- **Task B2 (Wine Critic Scores):** I used Gemini 4 Hydrogen for generating boilerplate Python/Jupyter code for deduplication checks, `ColumnTransformer` TF-IDF/metadata pipelines, Ridge/SGD/LightGBM ablations, points-band MAE diagnostics, and report formatting in `B2_notebook.ipynb` and `70177742_B2_Report.pdf`. Verified by executing `B2_notebook.ipynb` top-to-bottom locally and validating Ridge coefficients and tail biases.
- **Task B3 (E-Commerce Clothing Reviews):** I used Gemini 4 Hydrogen for generating boilerplate Python/Jupyter code for review merging, `ColumnTransformer` pipelines (excluding `Recommended IND`), class-weighting comparisons, 3-class re-framing, and report formatting in `B3_notebook.ipynb` and `70177742_B3_Report.pdf`. Verified by executing `B3_notebook.ipynb` top-to-bottom locally and inspecting misclassified reviews.

### Pool C — Sequence-to-Sequence Tasks
- **Task C1 (English-to-Urdu NMT):** I used Gemini 4 Hydrogen for generating boilerplate PyTorch GRU+Luong attention code, greedy vs. beam search decoding, `Helsinki-NLP/opus-mt-en-ur` inference, and report formatting in `C1_notebook.ipynb` and `70177742_C1_Report.pdf`. Verified by executing `C1_notebook.ipynb` top-to-bottom locally and checking sacreBLEU, chrF, attention heatmaps, and example translations.
- **Task C2 (Abstractive News Summarisation):** I used Gemini 4 Hydrogen for generating boilerplate PyTorch/Transformers code for Lead-1, GRU+Attention, `t5-small` fine-tuning, ROUGE evaluation, and report formatting in `C2_notebook.ipynb` and `70177742_C2_Report.pdf`. Verified by executing `C2_notebook.ipynb` top-to-bottom locally and manually auditing 20 generated summaries for hallucinations.
- **Task C3 (Image Captioning):** I used Gemini 4 Hydrogen for generating boilerplate PyTorch/Torchvision code for cached ResNet-50/EfficientNet-B0 feature extraction, merge-LSTM training, greedy vs. beam search decoding, corpus BLEU-1..4 evaluation, and report formatting in `C3_notebook.ipynb` and `70177742_C3_Report.pdf`. Verified by executing `C3_notebook.ipynb` top-to-bottom locally and inspecting generated captions on test images.
