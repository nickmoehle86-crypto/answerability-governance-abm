# ODD description of model V4.1

Follows the ODD protocol (Grimm et al. 2020). Parameter values and sources are in `parameters.md`.

## 1. Purpose and patterns
The model shows, under capability parity, how the rule that assigns human owners (by amount, by origin, or by execution) changes who owns the losses of an agentic procure-to-pay process, and at what human workload. The model must reproduce three patterns:
- identical loss per transaction across governance rules (the parity check);
- all unowned per-purchase loss below the floor under DoA;
- bunching of seen amounts just below the floor.

## 2. Entities, state variables and scales
- **Agents:** requesters (20), executors (4), controllers (4) and suppliers (40). Suppliers have the state variable `adversarial?`, which is true for one supplier.
- **Purchases:** transient records with amount, amount seen by governance (after splitting), problem type, detection outcome, flags and owner.
- **Global state:** governance rule, floor, the two capability levels, rates, risk mode and slope, and per-layer counters for the fourteen layers (steps, human touches, accountability-bearing decisions, owned decisions).
- **Time:** one step is one period, and a run is 100 periods (10,000 purchases). There is no space; the grid is used only for the visual demo.

## 3. Process overview and scheduling
Each period:
1. Every requester processes five purchases in turn: draw the amount, split if eligible, draw the problem, check by an executor, flag and escalate, take the audit sample, record the loss and its owner, and count layer activity.
2. Every supplier is visited. The adversarial supplier may start a split-invoice scheme, which is either caught or becomes a loss.

Every supplier draws its random numbers every period, adversarial or not, and random draws follow a fixed order. Runs with the same seed therefore see the same purchases under every rule.

## 4. Design concepts
- **Basic principle:** capability parity. Ownership determines who answers, not who detects.
- **Emergence:** the unowned share, and its response to capability and to the floor, arise from the interaction of amounts, splitting, problem types and the ownership rule.
- **Adaptation:** requesters split purchases between the floor and $25,000 into pieces just below the floor (probability 0.11). The adversarial supplier splits invoices.
- **Objectives:** requesters avoid approval; the adversary avoids detection.
- **Learning and prediction:** none.
- **Sensing:** governance sees only the (possibly split) amount and the layer, never the latent problem.
- **Interaction:** indirect, through the approval rule and the match layer.
- **Stochasticity:** amounts, problems, detection, false alarms, audits, splitting and schemes.
- **Collectives:** none.
- **Observation:** losses per channel, unowned loss, purchases touched, and per-layer steps, touches and owned decisions, averaged over 200 paired replications.

## 5. Initialisation
Create the agents. Mark the first round(0.02 × 40) = 1 supplier as adversarial; this is deterministic, so pairing holds. Admit every supplier (layer 5) and count first payments (layer 12). The seed of replication *i* is 4242 + *i*.

## 6. Input data
None at run time. The calibrated constants are a legal severity of $42,800 per violation (OFAC 2024) and a fraud severity of $145,000 (ACFE 2024).

## 7. Submodels
- **Purchase:** amount = exp(N(8.0, 1.3)).
- **Splitting:** if floor ≤ amount < $25,000 and u < 0.11, then seen amount = amount / max(2, ceil(amount / (0.8 × floor))).
- **Problem:** legal 1.5%, fraud 3%, financial 8%, novel 5%.
- **Detection:** u < the capability of the check's category: structured (0.95) for legal, fraud and financial problems; judgement-heavy (0.80) for novel cases.
- **Flags:** a sanctions flag is raised if a legal problem is detected or a false alarm (2%) occurs; the match flag works the same way for fraud. Novel cases escalate if detected.
- **Loss if missed:** $42,800 (legal), $145,000 (fraud), or the amount (financial and novel).
- **Ownership:**
  - Human world: always owned.
  - DoA: owned if the seen amount ≥ floor.
  - HCOT-RRAR: an origin trigger for legal, fraud and novel problems; the amount trigger for financial ones.
- **Scheme:** starts with probability 0.05 per period, with size U($60,000, $250,000). If an owner of the match layer sees all invoices, it is caught with probability judgement-heavy capability × min(1, 0.2 + 0.05 × ceil(size / (0.8 × floor))); otherwise with probability 0.02. A missed scheme is unowned unless the match layer has such an owner.
- **Risk and amount (Experiment 8f only):** in severity mode the legal and fraud loss, and in incidence mode the legal and fraud probability, is multiplied by size-factor = (amount / e^μ)^slope / exp(slope²σ²/2), capped at 19. This keeps the average equal to 1 across the spend distribution.
- **Layer accounting:** for each purchase and layer, add the steps executed, human touches (by world and disposition), accountability-bearing decisions and owned decisions.

## Verification
Every main output has a closed-form expected value. Comparing these with the simulated means is docking (Axtell et al. 1996): across 30 quantities from Experiments 1–6, shares agree within 0.8 percentage points and dollar amounts within $0.06M. The derivation and the full comparison are in the thesis appendix.
