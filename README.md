# Answerability and the Governance of Agentic Execution: NetLogo model (V4.1)

This repository holds the simulation model, the full output and the result tables for the Master's Work Project

> Nick Möhle (2026). *The Limits of Automation Are Not Only Limits of Capability: Answerability and the Governance of Agentic Execution.* Work Project, Master in Management, Nova School of Business and Economics. Supervisor: Leid Zejnilovic.

The thesis argues that accountability used to come for free with human execution: whoever carried out a process step answered for it. The only written rule that names approvers, the Delegation of Authority (DoA) matrix, assigns approval by amount. So once AI agents execute, nobody is named for legal, reputational or fraud risk below the matrix's floor. The thesis proposes a three-step framework to close this gap: the Human-Centred Origin Test (HCOT), an exposure profile, and a Retain / Redesign / Automate / Remove (RRAR) disposition.

The agent-based model holds capability equal for agents and humans (capability parity) and varies only *who owns* each decision. It runs one company processing 10,000 purchases through a 14-layer procure-to-pay process in three worlds (Human, DoA, HCOT-RRAR), plus two intermediate configurations. It illustrates the mechanism with standardised parameters. It is not calibrated to one organisation and makes no empirical claim about real procurement.

## Contents

| Path | Content |
|---|---|
| `model/answerability_model_V4_1.nlogox` | The frozen model of record (V4.1), unchanged |
| `output/v4-1_run-everything_2026-11-29.txt` | Complete Command Center output of the final run (`run-everything`) |
| `output/exp9-sweep.csv` | One row per Latin-hypercube draw of Experiment 9 (200 draws) |
| `output/tables/*.csv` | Every result table of the final run as CSV, one file per experiment or sub-table |
| `docs/ODD.md` | Model description following the ODD protocol (Grimm et al. 2020) |
| `docs/parameters.md` | Parameters, sources, grades and the ranges each experiment varies |
| `LICENSE` | MIT |

Dollar columns in the CSVs are in millions of US dollars per run (`_usd_m`), and shares are in percent (`_pct`).

## How to reproduce the results

1. Install [NetLogo](https://ccl.northwestern.edu/netlogo/) 7.0.4 (the version used; NetLogo 7 is needed for the `.nlogox` format).
2. Open `model/answerability_model_V4_1.nlogox`.
3. In the Command Center, type `run-everything` and press Enter.
4. Compare the output with `output/v4-1_run-everything_2026-11-29.txt`.

`run-everything` first runs `v41-check`, then Experiments 1–7, 8a–8f, 10 and 9. On the author's machine, Experiments 1–7 took about 5 minutes and Experiment 9 about 16 minutes. Every row uses 200 paired replications (seeds 4242 + *i*), except Experiment 9, which uses 20 per draw (design seed 9090). All worlds therefore process identical purchases, and the output is the same on every run: the final run (29 November 2026) gives exactly the same numbers as earlier runs of V4.1. The only change in the final version was the wording of three printed interpretive notes (Experiments 2, 6c and 8f). `exp9-sweep.csv` is written next to the saved model.

Headline lines to check (Experiment 1): unowned share of loss DoA 51.2%, HCOT-RRAR 1.1%; within-purchase loss $3.52M per run in every configuration; total loss including schemes $4.29M (DoA) and $3.67M (HCOT-RRAR).

## Notes on the frozen model

The model file is frozen and has not been edited since the final run. The following small points differ from the thesis text; the numbers are unaffected.

- **Percentiles in Experiment 9.** The thesis reports the gap's minimum, median and maximum as printed by NetLogo (5.0 / 49.3 / 96.9 points). Other software may compute the median slightly differently from the same data in exp9-sweep.csv.
- **Layer 6 label.** Experiment 7(c) prints sanctions screening as "Retain". In the thesis this layer is classified as composite and redesigned (a script matches, the owner decides each hit). The owner and the origin trigger are the same, so no result changes.
- **Terminology.** The thesis uses *answerability* and *exposure profile*. Where the code or comments use earlier working terms, they mean the same thing.
- **Title.** The header of the frozen model file still carries the working title ("…Are Not Limits of Capability"). The final thesis title is "…Are Not Only Limits of Capability". The model is unchanged.
## Citation

Please cite the thesis (above) and NetLogo:

> Wilensky, Uri. 1999. *NetLogo.* Evanston, IL: Center for Connected Learning and Computer-Based Modeling, Northwestern University. http://ccl.northwestern.edu/netlogo/

The version cited in the thesis is the release tagged **v4.1**.
