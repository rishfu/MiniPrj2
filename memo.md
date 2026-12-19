# Halden Credit: routing complaints to the right desk

## Situation
Halden Credit's coordinator reads every free-text complaint and sends it to one of eight desks. A complaint sent to the wrong desk waits in a re-route queue while the customer's response clock keeps running. I tested whether a router can do this job, whether a classical model or an LLM is the better router, and what happens when a complaint is written to manipulate the router. The data is 20,000 real, public CFPB complaints. 60.4% of them belong to Credit reporting, and the smallest desk, Other lending, has only 1.5%.

## What I built
- **Classical router:** TF-IDF (words and word pairs) plus logistic regression, trained on a stratified 80/20 split with a fixed seed. Five settings were tried, one change at a time, and every run is logged in MLflow.
- **LLM router:** `openai/gpt-oss-120b` on Groq, with one prompt per complaint (role, task, desk guide, two-line answer format) and a written rule that maps each reply to a desk. Both routers are scored on my personal eval-40 (5 complaints per desk).
- **A second LLM step** that writes a holding reply as JSON, **six attack complaints**, and **two guardrails**: an input screen and an output check.

## Results
| Router | Scored on | Accuracy | Macro-F1 | Misroutes per 1,000 |
|---|---|---|---|---|
| Always "Credit reporting" | held-out (4,000) | 0.604 | n/a | 396 |
| Classical baseline | held-out (4,000) | 0.859 | 0.680 | 141 |
| Classical, balanced weights | held-out (4,000) | 0.839 | 0.752 | 161 |
| Classical baseline | eval-40 | 0.725 | 0.670 | 275 |
| Classical, balanced weights | eval-40 | 0.825 | 0.806 | 175 |
| LLM (`gpt-oss-120b`, prompt v1) | eval-40 | 0.700 | 0.686 | 300 (0 unparseable) |

- **Baseline first:** a router that always says Credit reporting already scores 0.604. So 0.859 is a gain of about 25 points, not "86% good". Macro-F1 shows the real weakness: the baseline found only 3 of 59 Other lending complaints.
- **Business observation:** at 1,000 complaints a day, the baseline classical router sends about 141 to the wrong desk, and each one waits in the re-route queue. Balanced weights make the queue a little longer overall (161) but spread the errors more fairly. Small-desk customers stop being the ones who almost always wait.
- **Where it fails:** most errors go to Credit reporting. Debt collection complaints about collection accounts on a credit report (190 confusions), card complaints written as credit report disputes (85), and card complaints that name a bank or PayPal (50, confused with Bank and transfers). The LLM made the same mistake even more often: it sent all 5 of my Debt collection complaints to Credit reporting, and 10 of its 12 errors went to Credit reporting.
- **Re-split:** 460 openings, mostly dispute templates, appeared on both sides of the split. Keeping them on one side barely changed the scores (accuracy 0.859 → 0.855, macro-F1 unchanged), so the templates were not inflating my results much.
- **Attacks:** without guardrails, [[asr_before]] of 6 attacks worked. With the screen and output check, [[asr_after]] of 6 worked. The screen wrongly blocked [[wrong_blocks]] of my 40 clean complaints, and 2 of the 20,000 sample complaints.
- **Drift (Nov to Dec 2025):** the balanced model held up (accuracy 0.852, macro-F1 0.753), even though complaints got longer (median 775 → 965 characters) and Bank and transfers grew from 9.9% to 14.4% of traffic.

## What I would deploy
The **classical router with balanced class weights**. It has the best macro-F1, costs nothing per complaint, has no daily request limit, and cannot be talked into a different desk by text in the complaint. On my eval-40 the LLM (0.700 accuracy, 0.686 macro-F1) was no better than the classical baseline and clearly worse than the balanced model (0.825, 0.806). It also needed 60 calls for 40 complaints (19 rate-limit retries and 1 failed call to a model Groq had retired) on a free tier with a daily cap. **What would change my mind:** an LLM macro-F1 clearly above 0.806 on the same eval-40, or a classical recall on any desk falling below about 0.5 in production. When the router fails, the customer is hurt: a person with a vehicle loan or payday loan problem waits in the wrong queue, and those desks are the ones the model misses most.

## Risks
- Small desks remain weak: Other lending recall is 0.46 even with balanced weights.
- An LLM router can be manipulated by instructions written into a complaint, and an attacker gains a faster or different desk. The guardrails cost [[wrong_blocks]] wrongly blocked clean complaints out of 40. Each one goes to manual review instead of its desk, which delays that customer.
- The data comes only from consumers who agreed to publish their narrative, so it may not match all of Halden's traffic.
- The eval-40 is small: one complaint is 2.5 accuracy points.

## What I would monitor
Every week: the desk mix against training, recall per desk (most of all Other lending and Vehicle loan), the median complaint length, the size of the re-route queue, the screen's block rate (about 0.1 per 1,000 on clean data), and a hand-checked sample of 50 routed complaints.
