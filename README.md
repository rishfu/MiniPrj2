# Halden Credit: Complaint Desk Triage

Routes free-text customer complaints (real, public CFPB complaints) to one of eight desks, comparing a classical
TF-IDF + logistic regression router with an LLM router.

## Submission
- **Repository:** https://github.com/rishfu/MiniPrj2 (final work on the `main` branch)
- **Eval-40 key:** submitted separately with this assignment (not stored in the repo, because it is public)
- **Tiers completed:** C (C1 to C6), B (B1 to B3) and A (A1 to A3)
- **LLM calls:** 107 logged in `logs/llm_calls.csv`, plus 1 failed call before logging began (Tier A cap: 150)

## Repo layout

| Path | What it holds |
|---|---|
| `01_audit_classical.ipynb` | C1 data audit and split, C2 classical router logged to MLflow |
| `02_llm_router.ipynb` | C3 LLM router on the eval-40, C4 comparison table |
| `results/` | Saved LLM answers (re-running reads these instead of calling the LLM) |
| `logs/llm_calls.csv` | Every LLM call made, retries included |
| `data/halden_sample.csv` | 20,000 complaints for training and testing the classical router |
| `data/eval_pool.csv` | 480-complaint pool the eval-40 is drawn from |
| `data/eval40.csv` | My personal eval-40 (5 complaints per desk) |
| `data/drift_window.csv` | 2,000 later complaints (Nov-Dec 2025) for the drift check |
| `scripts/make_eval40.py` | Script that draws the eval-40 |
| `mlflow.db`, `mlartifacts/` | MLflow tracking data for every run |
| `reports/` | Saved figures and tables |
| `memo.md` | One-page case study memo |
| `model_card.md` | Model card for the chosen router |
| `gate/` | LLM task gate evidence (exact prompt and response, critique, corrected prompt) |
| `attacks/` | The six attack complaints |

## How to run

### In Google Colab
Open `01_audit_classical.ipynb` in Colab (File > Open notebook > GitHub, paste this repo's URL) and choose
Runtime > Run all. The first cell clones the repo and installs MLflow.

`02_llm_router.ipynb` needs an API key. Add it in Colab's Secrets panel (key icon) as `GROQ_API_KEY`
(or `GOOGLE_API_KEY` if you switch to Gemini) and turn on Notebook access. Provider and model are set in its config cell.
If `results/c3_llm_eval40_v1.csv` exists, the notebook reuses it and makes no LLM calls.

### On a laptop
```bash
git clone https://github.com/rishfu/MiniPrj2.git
cd MiniPrj2
pip install -r requirements.txt jupyter
export GROQ_API_KEY=...   # only needed if the saved LLM answers are missing
jupyter nbconvert --to notebook --execute --inplace 01_audit_classical.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_llm_router.ipynb
```

### Rebuild the eval-40
`data/eval40.csv` is already in the repo. To draw it again (the key is submitted separately):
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

## Notebook order
1. `01_audit_classical.ipynb`: C1 audit, C2 classical router (no LLM calls)
2. `02_llm_router.ipynb`: C3 LLM router, C4 comparison table (about 40 calls)
3. `03_tuning_errors_drift.ipynb`: B1 tuning, B2 error analysis and grouped re-split, A3 drift check (no LLM calls)
4. `04_gate_reply_attacks.ipynb`: C5 gate, B3 JSON reply step, A1 attacks, A2 guardrails (about 50 calls).
   In Colab it asks for the `day1_results.zip` that notebook 02 downloads.

All LLM answers are saved in `results/`, so every notebook reruns without new calls.

## LLM call budget
Every call, retries included, is in `logs/llm_calls.csv`: **107 logged calls** (C3 40 + 20 rate-limit retries, C5 gate 1, B3 40, A1 6; the A2 rerun made 0 calls because the screen blocked all six attacks). One more call failed with a 404 in an earlier Colab session, before the log was kept, because Groq had retired the first model. Total 108, inside the Tier A cap of 150.
