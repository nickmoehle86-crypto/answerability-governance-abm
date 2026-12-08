# Parameters (model V4.1)

Grades: **A** = empirical evidence from corporate settings; **B** = empirical evidence from an adjacent setting (public procurement, task-level evaluations, experiments); **C** = an assumption with plausibility checks only. Dollar results depend directly on the grade-C parameters and are illustrative. Results should be read as shares, ratios and signs. Full references are in the thesis.

| Parameter | Default | Why this level | Source (grade) | Varied in |
|---|---|---|---|---|
| Capability, structured checks (detection probability) | 0.95 | Best current models score above 0.9 on structured procure-to-pay outputs (0.92–1.00) and up to 0.93 on reading real scanned invoices. Applies to sanctions screening, single-invoice fraud at the three-way match and financial errors at spend authorisation. Equal for agents and humans by design (capability parity). | Rezaei et al. 2026; Berghaus et al. 2025 (IEEE BigData); Allen and Hatfield 2025 (working paper) (B) | Exp. 2 (0.80–0.99); Exp. 10; Exp. 9 |
| Capability, judgement-heavy checks | 0.80 | Models score 0.63–0.83 on interpretive outputs. Applies to novel cases (exception handling) and to schemes across invoices. | Rezaei et al. 2026; McKinley et al. 2026 (B) | Exp. 2 (0.15 below structured); Exp. 10; Exp. 9 |
| Auto-approval floor | $2,500 | A real limit in procurement regulation; a US federal threshold, used here as a stylised value. It lies between the lowest purchase-approval tiers of two company policies (about $100 and $5,000). | FAR § 2.101; § 13.203(a)(2); AVZ Minerals 2020; Carbon Revolution 2021 (B) | Exp. 3 ($500–$25,000); Exp. 9 ($1,000–$10,000) |
| Contract-award tier | $25,000 | Contract actions above $25,000 must be publicised. A US federal threshold, used here as a stylised value. | FAR § 5.101(a)(1) (B) | – |
| Purchase amount | Lognormal μ 8.0, σ 1.3 | Stylised right-skewed spend; the median (≈ $2,980) sits near the floor. | Assumption (C) | Exp. 9 (μ 7–9, σ 0.9–1.7) |
| Legal severity per violation | $42,800 | Average settlement per apparent violation ($20M for 467 violations, all judged egregious); penalties are assessed per violation. | OFAC 2024; Economic Sanctions Enforcement Guidelines (A) | Exp. 8b, 9 (×0.5–2) |
| Fraud severity | $145,000 | Median loss per occupational-fraud case. A case usually spans many transactions, so charging it to each fraudulent purchase overstates small-purchase fraud. | ACFE 2024; ACFE 2026 (A) | Exp. 8b, 9 (×0.25–2); Exp. 8f |
| Share of eligible purchases split | 11% | A value chosen inside the documented range of 2–13%; rates above about 15% are a stress test. Applied per purchase between the floor and $25,000. | Palguta and Pertold 2017; Taş 2023; USDA OIG 2023 (B) | Exp. 4 (0–90%); Exp. 9 (0–0.9) |
| Review independence | 0 | Reviewers anchor on the machine's output. | Parasuraman and Manzey 2010 (B) | Exp. 6a (0, 0.5, 1) |
| Problem rates: legal / fraud / financial / novel | 1.5 / 3 / 8 / 5% | Problems that remain after deterministic rules; checked for plausibility against audit and fraud-survey evidence. | GAO 2008; ACFE 2024; Kim and Yang 2024 (C) | Exp. 8c (×0.5–2); Exp. 9 (×0.5–2) |
| Agent false-alarm rate | 2% | Plausible for AI screening. | Allen and Hatfield 2025 (B) | Exp. 6b (1–10%); Exp. 9 |
| Owner audit sample | 2% | No source on owners' sampling rates. | Assumption (C) | Exp. 8d (0–10%); Exp. 9 |
| Adversarial suppliers | 1 of 40 (2%) | No prevalence data. | Assumption (C) | Exp. 8d (2–10%) |
| Scheme start rate | 5% per period; size $60,000–$250,000 | Size matches billing-scheme losses. | Assumption; ACFE 2024 (C) | Exp. 8d (1–10%); Exp. 9 |
| Scheme detection without an aggregate owner | 2% | Conservative; accidental discovery and automated monitoring detect few frauds. | Assumption; ACFE 2024 (C) | Exp. 8a (0.02–0.95); Exp. 9 (0.02–0.50) |
| Risk slope (legal and fraud risk vs amount) | 0 (off) | Tests assumption A1; the average risk is unchanged. | Design | Exp. 8f (0–1); Exp. 9 (0–1) |
| Replications | 200 paired (seeds 4242 + *i*); Exp. 9: 20 per draw | Every world faces identical purchases. | Design | – |

## Experiment 9: global sweep inputs (Latin hypercube, 200 draws, design seed 9090)

| Input | Uniform range |
|---|---|
| Capability, structured checks | 0.80–0.99 |
| Capability, judgement-heavy checks | 0.65–0.95 |
| Problem rates (legal, fraud, financial, novel), each | ×0.5–2 |
| Legal severity | ×0.5–2 |
| Fraud severity | ×0.25–2 |
| Splitting rate | 0–0.9 |
| Spend distribution μ / σ | 7–9 / 0.9–1.7 |
| Scheme start rate | 0.01–0.10 per period |
| Scheme detection without an owner | 0.02–0.50 |
| False-alarm rate | 0.01–0.10 |
| Owner audit rate | 0–0.10 |
| Risk–amount slope (severity mode) | 0–1 |
| Auto-approval floor | $1,000–$10,000 (log-uniform) |

There are seventeen inputs in total, because the four problem rates count separately.
