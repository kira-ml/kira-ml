<div align="center">
  <img src="assets/banner.png" alt="Ken Ira Lacson — Decision Reliability for Financial ML" width="100%" />
</div>

**Decision Reliability for Financial ML.** Evaluation-first machine learning for credit, fraud, and financial risk: calibrated, cost-sensitive, and valid under the data a decision actually sees.

[LinkedIn](https://www.linkedin.com/in/ken-ira-lacson-852026343/) · [Email](mailto:keniralacson@gmail.com) · [Kaggle](https://www.kaggle.com/keniralacson) · [GitHub](https://github.com/kira-ml)

---

> The binding constraint is usually the evaluation, not the model.

I study **when a financial ML decision claim should be believed**. The work sits at the decision layer: calibrated probabilities, asymmetric costs, finite review capacity, delayed and selective labels, temporal validation, and model risk. The question is not only whether a model predicts well, but whether the evidence supports the action it is used for.

My default is baseline-first, point-in-time, net-of-cost, and pre-registered where the claim allows it.

| Research | Evaluation | Current |
|:---|:---|:---|
| Decision reliability · credit · fraud · portfolio risk | Temporal · delayed/selective labels · calibration · cost-sensitive | Delayed-label flagship · model risk · external review |

---

## Focus

**Decision reliability.** A result can survive operational stress tests and still fail an evidence audit. I build and audit the measurement layer that makes a financial decision claim defensible.

| Pillar | What I am building |
|:---|:---|
| **Risk domain** | Account opening, transaction fraud, credit underwriting, loss forecasting |
| **Decision science** | Calibration, expected cost, capacity-constrained review, cost-sensitive thresholds |
| **Valid evaluation** | Temporal splits, delayed and selective labels, dependence-aware intervals, drift, pre-registration, claim ledgers |

---

## Flagship project

<sub>FEATURED · RESEARCH + SYSTEM</sub>

### Delayed-Label Fraud Decisioning

**A seven-gate reliability audit of a cost-sensitive account-opening fraud policy.**

**Question.** Does an approve/review/block policy beat the best fair baseline under delayed, censored, and selective labels — and should the resulting claim be believed?

**Design.** Bank Account Fraud (BAF) benchmark; chronological train/validation/test; calibration gate; frozen cost matrix; capacity-constrained review; paired bootstrap; pre-registered stress audits.

**Finding.** The original 57.91% headline against a 0.5 cut-off falls to a **22.29% net advantage** against the best fair cost-optimal baseline. An independent red-team audit then shows the 22.29% is a **concentrated tail effect**: under the pre-registered absolute top 1%, the top 1% of applications accounts for **103% of the net benefit**, and the other 99% are approximately flat to slightly worse. At 2% review capacity, the original comparator gave **0.00%**; the final A1 comparator gives **16.55%**. The "2-month delay" is **not identified**.

**Verdict.** The claim is **not reliable under the conjunctive R1–R7 rule**. It is a documented boundary result, not a production or external-validity claim. The contribution is the audit protocol, the correction, and the reproducible boundary.

**Artifacts.** [Paper (PDF)](https://github.com/kira-ml/delayed-label-fraud-decisioning/blob/main/paper/paper.pdf) · [One-page boundary result](https://github.com/kira-ml/delayed-label-fraud-decisioning/blob/main/docs/boundary_result.md) · [Code + reports](https://github.com/kira-ml/delayed-label-fraud-decisioning)

`Python` `scikit-learn` `LightGBM` `cost-sensitive learning` `calibration` `block bootstrap` `pre-registration` `model risk`

---

## Selected work

**Epistemic DRO** — uncertainty-aware mean–CVaR portfolios; pre-registered evaluation. One negative result, two pre-holdout stops, untouched 2025–2026 holdout. [Paper](https://github.com/kira-ml/epistemic-dro/blob/main/paper/mini_paper.pdf) · [Repo](https://github.com/kira-ml/epistemic-dro)

**Robustfolio** — evaluation benchmark for portfolio construction; seven methods, 168 out-of-sample months, eight pre-registered gates. Both treatments fail. [Working paper](https://github.com/kira-ml/robustfolio/blob/main/essays/robustfolio-working-paper.pdf) · [Repo](https://github.com/kira-ml/robustfolio)

**Execution Lab** — execution costs and market impact; four schedules, 76 tests, capacity stress; released v0.1.0. [Repo](https://github.com/kira-ml/execution-lab) · [Method](https://github.com/kira-ml/execution-lab/blob/main/docs/METHOD.md)

**Synthesis:** [Two nulls, one evaluation problem](https://github.com/kira-ml/robustfolio/blob/main/essays/two-nulls-one-evaluation-problem.md) — what the two research projects teach about comparator choice, power, gate error rates, and holdout discipline.

---

## How I work

| Principle | In practice |
|:---|:---|
| **Baseline first** | A complex model must beat a simple regularized baseline on identical splits. |
| **Point-in-time or not at all** | No random splits on temporal data; features are lagged; costs are net. |
| **Pre-register the decision rule** | Comparator, metric, gates, and holdout are fixed before the result. |
| **Audit the claim** | Check the tail sign, comparator history, and stress identification before promoting a result. |
| **Report the null** | A clean negative result is a successful outcome if the protocol holds. |

---

## Research pipeline

```mermaid
flowchart LR
    A["Point-in-time data"] --> B["Calibrated model"] --> C["Cost-sensitive decision"] --> D["Evidence audit"]
    classDef paper fill:#F7F4EC,stroke:#C9C2B6,color:#14213D;
    classDef ink fill:#14213D,stroke:#14213D,color:#FFFFFF;
    class A,B,C paper;
    class D ink;
```

*Point-in-time data → calibrated model → cost-sensitive decision → evidence audit. The verdict is fixed before the result.*

---

## Toolkit

| Layer | Tools |
|:---|:---|
| **Modeling** | Python · PyTorch · scikit-learn · LightGBM · probabilistic models |
| **Evaluation** | Walk-forward validation · bootstrap intervals · calibration · power analysis · block dependence · claim ledgers |
| **Quantitative finance** | CVXPY · mean–CVaR · DRO · covariance shrinkage · factor models · execution costs |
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
