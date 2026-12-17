# Halden Credit: Complaint Desk Triage

Routes free-text customer complaints (real, public CFPB complaints) to one of eight desks, comparing a classical
TF-IDF + logistic regression router with an LLM router.

## Repo layout

| Path | What it holds |
|---|---|
| `01_audit_classical.ipynb` | C1 data audit and split, C2 classical router logged to MLflow |
| `data/halden_sample.csv` | 20,000 complaints for training and testing the classical router |
| `data/eval_pool.csv` | 480-complaint pool the eval-40 is drawn from |
| `data/eval40.csv` | My personal eval-40 (5 complaints per desk) |
| `data/drift_window.csv` | 2,000 later complaints (Nov-Dec 2025) for the drift check |
| `scripts/make_eval40.py` | Script that draws the eval-40 |
| `mlflow.db`, `mlartifacts/` | MLflow tracking data for every run |
| `reports/` | Saved figures |

## How to run

### In Google Colab
Open `01_audit_classical.ipynb` in Colab (File > Open notebook > GitHub, paste this repo's URL) and choose
Runtime > Run all. The first cell clones the repo and installs MLflow.

### On a laptop
```bash
git clone https://github.com/rishfu/MiniPrj2.git
cd MiniPrj2
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute --inplace 01_audit_classical.ipynb
```

### Rebuild the eval-40
`data/eval40.csv` is already in the repo. To draw it again (the key has been sent to the TA, because this repo is public):
```bash
python3 scripts/make_eval40.py data/eval_pool.csv "<key>" data/eval40.csv
```

### View the MLflow runs
```bash
mlflow ui --backend-store-uri sqlite:///mlflow.db
```
Then open http://localhost:5000 and choose the `halden-triage` experiment.
In Colab, the last cell of each notebook lists the runs with `mlflow.search_runs`.

## Data
Complaints come from the US Consumer Financial Protection Bureau's public Consumer Complaint Database,
supplied in the course project pack. Only text from these files is ever sent to an LLM provider.
