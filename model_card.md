# Model card: Halden complaint desk router

**Model:** TF-IDF (word 1-2 grams, min_df 2, sublinear tf) plus logistic regression (C 1.0, class_weight balanced), scikit-learn. Chosen in B1 by macro-F1. MLflow runs: `B1_balanced_weights`, `A3_drift_check`.

**Intended use:** suggest which of Halden Credit's eight desks should handle an English free-text consumer complaint, as a first routing step that a coordinator can override.

**Data:** 20,000 public CFPB complaints with narratives (September 2023 to March 2024), with personal details masked as XXXX. Natural desk mix: 60.4% Credit reporting, down to 1.5% Other lending. Only consumers who chose to publish their narrative are included.

**Metrics:**
| Set | Accuracy | Macro-F1 |
|---|---|---|
| Held-out split (4,000) | 0.839 | 0.752 |
| Eval-40 (5 per desk) | 0.825 | 0.806 |
| Drift window, Nov to Dec 2025 (2,000) | 0.852 | 0.753 |

The always-Credit-reporting baseline scores 0.604 accuracy.

**Known failure modes:**
- Debt collection complaints about collection accounts on a credit report are sent to Credit reporting.
- Card complaints written as credit report disputes, or naming a bank or PayPal, are sent to Credit reporting or to Bank and transfers.
- Other lending recall is only 0.46 (0.27 on the drift window). Student loan recall fell from 0.91 to 0.74 on the drift window.
- Very short complaints carry little signal.

**Never use it for:**
- deciding the outcome of a complaint, or any credit, collections or legal decision about a customer
- complaints that are not in English, or text from outside the complaint channel
- routing without a human able to re-route, or as the only check for fraud or vulnerable customers

**Monitoring:** weekly desk mix, recall per desk, median length, re-route queue size and a hand-checked sample. Retrain if any desk's recall drops by more than 10 points.
