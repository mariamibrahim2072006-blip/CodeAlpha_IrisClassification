# Iris flower classification

CodeAlpha DS task 1. Prepared for Mariam Ibrahim's review.

**Status:** Working review package, not yet submitted. Prepared with AI assistance. Mariam should run the project, review the choices and explain the results before it is represented as her completed internship work. No claim of independent authorship, internship completion or certification is made.

## What the project does

Classify setosa, versicolor and virginica from four flower measurements in centimetres. The official task permits scikit-learn dataset access. Its corrected Iris copy is used rather than the linked Kaggle copy; scikit-learn documents two corrected values relative to older copies.

One duplicate feature profile is removed before splitting, leaving 149 rows. The 80/20 stratified split leaves 30 held-out examples. Five-fold training-only macro-F1 selects between standardized logistic regression and a random forest. A majority baseline is reported. The all-data petal scatterplot is descriptive only and is not used for model selection. Two test errors and a small test set make the uncertainty visible. No generalization to other plant populations or measurement processes is established.

## Run it

Python 3.10.12 was used for the recorded run. Install Python first, then run from this folder:

```bash
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell, instead:
# .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python main.py
python -m unittest test_project.py
```

The first run of credit/sales needs internet to download the source data. Subsequent runs use the local cache. Iris and breast-cancer data are bundled with scikit-learn. Results are written under `results/`. No credentials are required. Nothing is sent or published by the scripts. The notebook needs Jupyter (`pip install notebook`) only if you want to open it interactively.

## Recorded held-out results

Seed: 42. Training rows: 119. Test rows: 30.

| Model | accuracy | precision | recall | f1 |
|---|---:|---:|---:|---:|
| baseline | 0.3333 | 0.1111 | 0.3333 | 0.1667 |
| logistic | 0.9333 | 0.9333 | 0.9333 | 0.9333 |


Binary classification precision, recall and F1 use class 1 (default or malignant). Iris metrics use macro averaging. Classification row indexes in `test_predictions.csv` refer to the cleaned analysis table, not the original file. Sales row indexes are original CSV row indexes. Exact train-only cross-validation means and standard deviations are in `results/metrics.json`. Data-quality counts are in `results/data_quality.json` for classification.

## Files

- `main.py`: complete source, including data loading and model evaluation.
- `walkthrough.ipynb`: executed notebook with explanation, code, recorded output and plots.
- `results/`: actual run metrics, test predictions and charts, not invented examples.
- `test_project.py`: automated output checks and a full rerun.
- `requirements.txt`: versions used in the verified run.

## Data and attribution

Source: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html

This classic public research dataset is loaded through scikit-learn, which documents its corrected copy. Measurements are in centimetres.

## Review before publishing

Explain the target, the split, why the baseline matters, what leakage means, and one limitation. Re-run the code and check the outputs. A LinkedIn video/post and the official form are still required by CodeAlpha; neither is included as a completed step here.
