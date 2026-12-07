<div align="center">
  <img src="assets/banner.png" alt="Ken Ira Lacson — Decision Reliability for Financial ML" width="100%" />
</div>

### Decision Reliability for Financial ML

Most financial ML failures are not modeling failures. They are **evaluation failures**: a calibrated score is fed into a cost model nobody validated, a weak baseline makes the model look better than it is, a delayed label is treated as a negative, or a concentrated tail is reported as a broad gain.

I build and audit the measurement layer that makes a financial decision claim defensible: calibrated probabilities, asymmetric costs, finite review capacity, delayed and selective labels, temporal validation, and model risk.

[LinkedIn](https://www.linkedin.com/in/ken-ira-lacson-852026343/) · [Email](mailto:keniralacson@gmail.com) · [Kaggle](https://www.kaggle.com/keniralacson) · [GitHub](https://github.com/kira-ml)

---

## What decision reliability means here

A model can pass calibration and still support a decision that should not be made. The work separates three layers:

| Layer | Question | What I build |
|:---|:---|:---|
| **Prediction** | Does `p` mean `P(fraud)` where the decision uses it? | Reliability curves, ECE, stratified calibration |
| **Decision** | Does the action minimize expected cost under real capacity? | Approve/review/block argmin, cost matrix, capacity rules |
| **Evidence** | Would the claim survive a fair comparison and a re-run? | Fair baselines, dependence-aware intervals, pre-registration, claim ledgers |

The third layer is the specialization. A result can survive operational stress tests and still fail an evidence audit. I try to find that failure before someone deploys it.

---

## Flagship: Delayed-Label Fraud Decisioning

**A seven-gate reliability audit of a cost-sensitive account-opening fraud policy.**

**Question.** Does an approve/review/block policy beat the best fair baseline under delayed, censored, and selective labels — and should the resulting claim be believed?

**Design.** Bank Account Fraud (BAF) benchmark; chronological train/validation/test; calibration gate; frozen cost matrix; capacity-constrained review; paired bootstrap; pre-registered stress audits.

**What the audit found.**

| Check | Result |
|:---|:---|
| Unconstrained net advantage | 22.29% [19.71%, 24.95%] vs the best fair baseline |
| Unconstrained absolute top 1% | 103% of net benefit; other 99% flat to slightly worse |
| 2% review capacity | original comparator 0.00%; final A1 comparator 16.55% |
| "2-month delay" | not identified |
| Verdict | not reliable under the conjunctive R1–R7 rule |

**Why it matters.** The original 57.91% headline against a 0.5 cut-off was a threshold artifact. The fair-baseline correction cut it to 22.29%. The red-team audit then showed that even 22.29% is a concentrated tail effect, and that the capacity comparator had been amended after a null design check. The project did not rescue the headline; it published the boundary result. That is the specialization in practice.

**Paper.** *When Robustness Is Not Reliability: A Correction Audit of Cost-Sensitive Account-Opening Fraud Decisions under Operational Stress.* [PDF](https://github.com/kira-ml/delayed-label-fraud-decisioning/blob/main/paper/paper.pdf) · [One-page boundary result](https://github.com/kira-ml/delayed-label-fraud-decisioning/blob/main/docs/boundary_result.md) · [Code + reports](https://github.com/kira-ml/delayed-label-fraud-decisioning)

`Python` `scikit-learn` `LightGBM` `cost-sensitive learning` `calibration` `block bootstrap` `pre-registration` `model risk`

---

## Selected work

| Project | Decision-reliability question | What it demonstrates |
|:---|:---|:---|
| **[Epistemic DRO](https://github.com/kira-ml/epistemic-dro)** · [Paper](https://github.com/kira-ml/epistemic-dro/blob/main/paper/mini_paper.pdf) | Does ML epistemic uncertainty improve the tail-risk/return trade-off net of costs? | Pre-registration, power audit, holdout discipline; one negative result and two pre-holdout stops |
| **[Robustfolio](https://github.com/kira-ml/robustfolio)** · [Working paper](https://github.com/kira-ml/robustfolio/blob/main/essays/robustfolio-working-paper.pdf) | Does a robust portfolio method beat the best simple baseline after costs and multiple testing? | Comparator choice, null results, deflated claims; seven constructions, 168 out-of-sample months, eight gates |
| **[Execution Lab](https://github.com/kira-ml/execution-lab)** · [Method](https://github.com/kira-ml/execution-lab/blob/main/docs/METHOD.md) | Does a strategy ranking survive realistic execution costs? | Cost-aware evaluation, capacity stress, released system; four schedules, 76 tests |

**Synthesis:** [Two nulls, one evaluation problem](https://github.com/kira-ml/robustfolio/blob/main/essays/two-nulls-one-evaluation-problem.md) — comparator choice, power, gate error rates, and holdout discipline.

---

## How I work

- **Baseline first.** A complex model must beat a simple regularized baseline on identical splits.
- **Point-in-time or not at all.** No random splits on temporal data; features lagged; costs net.
- **Pre-register the decision rule.** Comparator, metric, gates, and holdout fixed before the result.
- **Audit the claim.** Check the tail sign, comparator history, and stress identification before promoting a result.
- **Name the reversal.** Every claim has a stated condition that would change it.
- **Report the null.** A clean negative result is a successful outcome if the protocol holds.

---

## Toolkit

| Layer | Tools |
|:---|:---|
| **Modeling** | Python · PyTorch · scikit-learn · LightGBM · probabilistic models |
| **Evaluation** | Walk-forward · bootstrap intervals · calibration · power analysis · block dependence · claim ledgers |
| **Decision / risk** | Cost-sensitive policies · expected cost · capacity · CVXPY · mean–CVaR · DRO · factor models |
| **Engineering** | pandas · NumPy · pytest · Git · GitHub Actions · Typst |

---

## Currently

**BS Computer Science, specialization in Machine Learning** · National University (PH) · 2024–2028

Decision reliability · credit/fraud decision systems · calibration · delayed and selective labels · model risk

Open to Summer 2027 ML/DS research internships in fintech/risk and quantitative research roles.

---

<div align="center">

<sub>Research prototypes, not investment advice. No alpha or live-trading claims. No production fraud system; public or synthetic data only.</sub>

</div>
