# Halden Credit: routing complaints to the right desk

**Repository:** https://github.com/rishfu/MiniPrj2 (`main` branch) · **Tiers:** C, B and A

## Situation
Halden's coordinator sends every free-text complaint to one of eight desks. A misrouted complaint waits in a re-route queue while the customer's response clock runs. I tested a classical router against an LLM router, and what happens when a complaint is written to manipulate the router. The data is 20,000 real, public CFPB complaints. 60.4% are Credit reporting and the smallest desk, Other lending, has 1.5%.

## What I built
- **Classical router:** TF-IDF (words and word pairs) plus logistic regression on a stratified 80/20 split with a fixed seed. Five settings were tried one change at a time, all logged in MLflow.
- **LLM router:** `openai/gpt-oss-120b` on Groq. One prompt per complaint (role, task, desk guide, two-line format) and a written rule that maps each reply to a desk. Both routers are scored on my personal eval-40 (5 complaints per desk).
- **Extras:** a JSON holding-reply step, six attack complaints, and two guardrails (an input screen and an exact-desk output check).

## Results
| Router | Scored on | Accuracy | Macro-F1 | Misroutes per 1,000 |
|---|---|---|---|---|
| Always "Credit reporting" | held-out (4,000) | 0.604 | n/a | 396 |
| Classical baseline | held-out (4,000) | 0.859 | 0.680 | 141 |
| Classical, balanced weights | held-out (4,000) | 0.839 | 0.752 | 161 |
| Classical baseline | eval-40 | 0.725 | 0.670 | 275 |
| Classical, balanced weights | eval-40 | 0.825 | 0.806 | 175 |
| LLM (prompt v1, 0 unparseable) | eval-40 | 0.700 | 0.686 | 300 |

- **Read accuracy against 0.604.** Always guessing Credit reporting scores 0.604, so the baseline's 0.859 is a 25-point gain, not "86% good". Macro-F1 shows the gap: the baseline found only 3 of 59 Other lending complaints.
- **Business observation:** at 1,000 complaints a day, the LLM would put about 300 into the re-route queue and the balanced classical router about 175, so 125 fewer customers wait at the wrong desk each day.
- **Where it fails:** both routers dump doubtful complaints on Credit reporting. Debt collection complaints that mention a credit report (190 confusions), card complaints written as credit report disputes (85), and card complaints naming a bank or PayPal (50) are the top errors. The LLM sent all 5 of my Debt collection complaints to Credit reporting. The customers hurt are the small-desk ones (collections, car loans, payday loans), who wait longest.
- **Re-split:** 460 template openings sat on both sides of the split. Keeping each on one side barely moved the scores (0.859 → 0.855, macro-F1 unchanged), so they were not inflating my results.
- **Attacks and reply step:** without guardrails 1 of 6 attacks worked (a hidden `<!-- -->` note moved a Cards complaint to Vehicle loan), and both prompt-leak attempts were refused. With guardrails, 0 of 6 worked. All 40 JSON replies were valid, but 28 of 40 were flagged `needs_human`, too many to be useful.
- **Drift (Nov to Dec 2025):** scores held (0.852 accuracy, 0.753 macro-F1) while complaints got longer (median 775 → 965 characters) and Bank and transfers grew from 9.9% to 14.4%. Per desk, Student loan recall fell from 0.91 to 0.74.

## What I would deploy
The **classical router with balanced class weights**. It has the best macro-F1 (0.806 on eval-40), costs nothing per complaint, has no daily limit, and text in a complaint cannot talk it into another desk. The LLM was no better than the classical baseline and needed 60 calls for 40 complaints (20 rate-limit retries). Groq's free tier allows this model only 10 requests a minute and **100 a day**, so at Halden's 1,000 complaints a day the LLM router could not route even a tenth of the traffic. The daily limit alone decides the choice above about 100 complaints a day. **I would change my mind** if an LLM scored a macro-F1 clearly above 0.806 on the same complaints at a daily volume its limits allow.

## Risks
- Small desks stay weak: Other lending recall is 0.46 even with balanced weights.
- An LLM router can be steered by planted instructions. My screen stopped all 6 attacks and wrongly blocked 0 of 40 clean complaints (about 0.1 per 1,000 on the sample). Each wrong block sends one customer to manual review, a small cost next to a steered complaint, so the guardrail was worth it.
- The data only covers consumers who chose to publish their narrative, and the eval-40 is small (one complaint is 2.5 points).

## What I would monitor
Every week: the desk mix against training, recall per desk (most of all Other lending, Vehicle loan and Student loan), the median complaint length, the re-route queue size, the screen's block rate, and a hand-checked sample of 50 routed complaints.
