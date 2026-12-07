<div align="center">
  <img src="assets/banner.png" alt="Ken Ira Lacson — Decision Reliability for High-Stakes ML/AI" width="100%" />
</div>

### Decision Reliability for High-Stakes ML/AI

**Model risk & decision validation for ML systems in regulated finance — with a decision-reliability edge.**

Financial ML is used to make decisions, not predictions. The same is now true of AI systems more broadly. The hard part is not fitting a model; it is knowing whether the resulting decision claim is calibrated, cost-sensitive, and valid under the data the system actually sees.

I work on **Decision Reliability for High-Stakes ML/AI**: the measurement and decision layer that makes ML/AI claims defensible. Finance is the anchor — credit, fraud, onboarding, portfolio, execution — because the decisions are monetized, regulated, and data-rich. The method travels to any high-stakes decision where the cost of being wrong is real and someone must sign off.

[LinkedIn](https://www.linkedin.com/in/ken-ira-lacson-852026343/) · [Email](mailto:keniralacson@gmail.com) · [Kaggle](https://www.kaggle.com/keniralacson) · [GitHub](https://github.com/kira-ml)

---

## Two anchor domains, one question

| Domain | Decision | What can invalidate the claim | Work |
|:---|:---|:---|:---|
| **FinTech** | Approve, review, or block an account application | Delayed/selective labels, finite review capacity, cost-matrix assumptions, weak baselines | Delayed-Label Fraud Decisioning |
| **Quantitative Finance** | Allocate across assets; evaluate a strategy net of costs | Estimation uncertainty, execution costs, multiple testing, holdout reuse, tail risk | Epistemic DRO · Robustfolio · Execution Lab |

The specialization is the method, not the domain. The domain determines the label, the cost, and the failure mode. Finance is where I can test the method against real costs, regulation, and outcome feedback; the same questions transfer to other high-stakes systems.

---

## The next domain: AI evaluation and assurance

The same questions apply to LLM and agent systems: what is the decision unit, what label is observed, what does the eval assume, and would the claim survive a fair re-run? I am building toward **AI evaluation and assurance** — decision-relevant evals, reason-code audits, and AI governance — with finance as the first regulated testbed.

This is the next leg, not a claimed body of work yet. The finance projects are the evidence; the AI evaluation artifact is the next proof point.

---

## What decision reliability means here

A model can pass calibration and still support a decision that should not be made. I separate three layers:

| Layer | Question | What I build |
|:---|:---|:---|
| **Prediction** | Does `p` mean `P(fraud/default/return)` where the decision uses it? | Reliability curves, ECE, stratified calibration |
| **Decision** | Does the action minimize expected cost or risk under real constraints? | Approve/review/block argmin, capacity rules, portfolio construction, execution schedules |
| **Evidence** | Would the claim survive a fair comparison and a re-run? | Fair baselines, dependence-aware intervals, pre-registration, power audits, claim ledgers |

The third layer is the specialization. A result can survive operational stress tests and still fail an evidence audit. I try to find that failure before someone deploys it.

---

## Flagship projects

### Delayed-Label Fraud Decisioning

**FinTech · account-opening fraud · delayed and selective labels**

**Question.** Does an approve/review/block policy beat the best fair baseline when labels arrive late, censoring is explicit, and review capacity is finite — and should the claim be believed?

**What I built.** A seven-gate reliability audit on the Bank Account Fraud benchmark: chronological splits, a calibration gate, a frozen cost matrix, capacity-constrained review, paired bootstrap, and pre-registered stress audits.

**What it shows.** The original 57.91% headline against a 0.5 cut-off falls to a **22.29% net advantage** against the best fair baseline. A red-team audit then shows that even 22.29% is a **concentrated tail effect**: the absolute top 1% accounts for **103% of the net benefit**, and the other 99% are flat to slightly worse. At 2% review capacity, the original comparator gave **0.00%**; the final A1 comparator gives **16.55%**. The "2-month delay" is **not identified**. The claim is **not reliable under R1–R7**; the project publishes the boundary result.

**What it demonstrates.** Fraud decisioning is a decision-reliability problem: a calibrated model and a chronological split are not enough if the comparator, the tail, or the stress identification is wrong.

[Paper (PDF)](https://github.com/kira-ml/delayed-label-fraud-decisioning/blob/main/paper/paper.pdf) · [One-page boundary result](https://github.com/kira-ml/delayed-label-fraud-decisioning/blob/main/docs/boundary_result.md) · [Code + reports](https://github.com/kira-ml/delayed-label-fraud-decisioning)

`Python` `scikit-learn` `LightGBM` `cost-sensitive learning` `calibration` `block bootstrap` `pre-registration`

### Epistemic DRO

**Quantitative Finance · portfolio construction · uncertainty-aware risk**

**Question.** Does ML epistemic uncertainty improve the tail-risk/return trade-off of a distributionally robust mean–CVaR portfolio, net of costs?

**What I built.** A pre-registered evaluation with an untouched 2025–2026 holdout, a power audit of the information gate, and a claim ledger separating measured, pre-registered, post-hoc, and not-claimed statements.

**What it shows.** One completed negative result and two pre-holdout stops. The useful finding is not a better portfolio; it is that the evaluation gate itself can be underpowered. That is a decision-reliability result: the protocol, not the model, determines what can be claimed.

**What it demonstrates.** The same evidence standard used for fraud decisions applies to portfolio construction: calibration, tail risk, multiple testing, and holdout discipline.

[Paper](https://github.com/kira-ml/epistemic-dro/blob/main/paper/mini_paper.pdf) · [Repo](https://github.com/kira-ml/epistemic-dro)

`Python` `CVXPY` `LightGBM` `conformal prediction` `walk-forward` `mean–CVaR` `DRO`

### Robustfolio

**Quantitative Finance · strategy evaluation · comparator and multiple-testing risk**

**Question.** Does a robust portfolio method beat the best simple baseline after costs — once you account for having tried more than one method?

**What I built.** An evaluation benchmark with seven constructions, 168 out-of-sample months, eight pre-registered gates, and a paired test with power analysis.

**What it shows.** Both treatments fail. The comparator and the evaluation rule bind the verdict more than the model does. The null is reported as a successful outcome because the protocol held.

**What it demonstrates.** Decision reliability is not only about labels; it is also about the multiplicity of strategy choices and the honesty of the comparator.

[Working paper](https://github.com/kira-ml/robustfolio/blob/main/essays/robustfolio-working-paper.pdf) · [Repo](https://github.com/kira-ml/robustfolio)

`Python` `CVXPY` `walk-forward` `bootstrap inference` `deflated claims`

### Execution Lab

**Quantitative Finance systems · execution costs · released tool**

**Question.** Given a target portfolio and a rebalance, which execution schedule minimizes expected cost plus timing risk — and does the strategy ranking survive realistic costs?

**What I built.** A released v0.1.0 system with four schedules, 76 tests, and a capacity stress test.

**What it demonstrates.** A strategy that looks good at a flat 10-bps assumption can lose its ranking once spread, commission, impact, and timing risk are modeled. Decision reliability includes the execution layer.

[Repo](https://github.com/kira-ml/execution-lab) · [Method](https://github.com/kira-ml/execution-lab/blob/main/docs/METHOD.md)

`Python` `CLI` `cost modeling` `capacity analysis`

**Synthesis:** [Two nulls, one evaluation problem](https://github.com/kira-ml/robustfolio/blob/main/essays/two-nulls-one-evaluation-problem.md) — what the quantitative projects teach about comparator choice, power, gate error rates, and holdout discipline.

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

Decision reliability · model risk & validation · fintech decision systems · credit/fraud decisioning · calibration · delayed and selective labels · portfolio construction · AI evaluation & assurance (next)

Open to Summer 2027 internships in model risk, decision science, credit/fraud strategy, AI evaluation/assurance, and quantitative research.

---

<div align="center">

<sub>Research prototypes, not investment advice. No alpha or live-trading claims. No production fraud system; public or synthetic data only.</sub>

</div>
