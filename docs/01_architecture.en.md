# System Architecture & Adversarial Defense Topology

[*日本語版はこちら (01_architecture.ja.md)*](./01_architecture.ja.md)

## 1. Architectural Overview

The **S-ABS Protocol** is engineered as a four-layer, non-custodial credit attestation and automated settlement infrastructure. Rather than pooling premiums to underwrite correlated risks, S-ABS verifies an entity's **Absorptive Capacity** at the balance-sheet and physical-telemetry levels, aiming at rule-based settlement via commercial contract law and cryptographic proofs `[Hypothesis]` `[Not implemented]`. Maturity tags follow the README legend (`[Defined]` / `[Hypothesis]` / `[Not implemented]` / `[Needs empirical validation]`); legal claims in this document are unverified legal hypotheses unless stated otherwise (see `ISSUE-01`, `ISSUE-03` in [`ISSUES.en.md`](../ISSUES.en.md)).

```
[ Enterprise Balance Sheet / RWAs ]      [ Operational & R&D Telemetry ]
                │                                        │
                ▼ (Time-Lock & Dynamic Lien)             ▼ (Provenance Attestation)
┌─────────────────────────────────────────────────────────────────────────┐
│ LAYER 2: AUDIT, ORACLE & CONTROL LAYER                                  │
│  ├─ Multi-Jurisdictional Asset Verification & Yield Pass-Through        │
│  ├─ Macro-Adaptive Governor (PID Control Loop)                          │
│  ├─ Percolation Concentration Tax & Geopolitical Risk Haircuts          │
│  └─ Demurrage (Half-Life Decay) & Asymmetric Hysteresis Engine          │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
         ┌───────────────────────────┴───────────────────────────┐
         ▼                                                       ▼
┌─────────────────────────────────────────┐ ┌─────────────────────────────┐
│ LAYER 1: MARKET & CREDIT ATTESTATION    │ │ LAYER 3: LEGAL SETTLEMENT   │
│  ├─ Dynamic Credit Pass (Badge / API)   │ │  ├─ Bilateral Liquidated    │
│  └─ Threshold ZKP (YES/NO Verification) │ │  │   Damages Agreement       │
│                                         │ │  └─ Automated Escrow &      │
│  ──► Reinsurance Actuarial Feeds ──►    │ │      Intl. Arbitration      │
└─────────────────────────────────────────┘ └─────────────────────────────┘
                                     │
                                     ▼ (Systemic Stress Trigger)
┌─────────────────────────────────────────────────────────────────────────┐
│ LAYER 4: CAPITAL & SYSTEMIC BACKSTOP LAYER                              │
│  └─ Protocol SaaS Revenue & Third-Line Liquidity Stabilizer Reserve     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Layer-by-Layer Functional Specification

### Layer 1: Market & Credit Attestation Layer
* **Dynamic Credit Pass:** A machine-verifiable credential (JSON-LD / QR / REST endpoint) intended to broadcast the entity's solvency tier and active **Self-Coverage Cap ($\text{Cap}$)** status `[Hypothesis]` `[Not implemented]`. "Deterministic" refers only to the Cap formula defined in the README `[Defined]`, not to a guaranteed payment floor.
* **Threshold ZKP (YES/NO Attestation):** Zero-knowledge proof circuits allowing an entity to prove $\text{Cap}_i(t) \ge R_{\text{req}}$ (where $R_{\text{req}}$ is a counterparty's required coverage threshold) without directly disclosing raw cash balances, asset compositions, or counterparty graphs `[Hypothesis]`. Privacy is limited: the pass itself discloses a verified cap floor, jurisdictions, asset classes, and a credit rank, and repeated threshold queries could narrow down $\text{Cap}$ by binary search; query rate-limiting/coarsening is not yet specified (see `ISSUE-04`, `ISSUE-09`). A ZKP proves a computation over inputs, not the real-world truth of bank/ERP/RWA inputs, which depends on oracles/validators (see `ISSUE-10`, `ISSUE-12`).
* **Reinsurance Actuarial Feeds:** Standardized risk-telemetry APIs intended to let global reinsurers ingest buffer data and failure metrics to price excess-of-loss (XoL) tail coverage `[Hypothesis]` `[Needs empirical validation]`; the mapping to actuarial loss distributions is unresolved (see `ISSUE-15`).

### Layer 2: Audit, Oracle & Control Layer
* **Eligible Buffer Verification:** Continuously monitors connected bank accounts (Open Banking APIs), ERP ledgers, and tokenized real-world assets (RWAs) across multiple jurisdictions.
* **Yield-Bearing Escrow:** Locked collateral continues to generate native yields (e.g., sovereign treasury yields, commodity lease returns), with the design goal of streaming income (stated as 100%) back to the asset owner `[Hypothesis]`. This does not eliminate opportunity cost: lockup/lien restrictions, haircuts, fees, taxes, and liquidity loss may remain.
* **Control & Topology Engines:** Dynamically adjusts effective haircuts and lock durations in response to macro volatility, network hub concentration, and audit freshness.

### Layer 3: Institutional & Legal Settlement Layer (*Lex Mercatoria*)
* **Non-Insurer Positioning (unverified legal hypothesis):** The design intends that the protocol operator does not act as a risk bearer, pool manager, or counterparty to compensation claims. Whether this positioning survives substance-over-form regulatory tests (insurance/guarantee/surety, escrow, deposit-taking, securities, payments, credit-rating regulation) is unverified and jurisdiction-dependent (see `ISSUE-01`).
* **Bilateral Liquidated Damages Agreements:** Participating enterprises execute standardized commercial contracts pre-defining objective breach triggers and liquidated damages caps.
* **Automated Execution & International Arbitration:** Upon verified trigger fulfillment, escrow settlement is intended to execute by rule. Disputed cases are intended to be routed to expedited international commercial arbitration; arbitral awards may be enforceable under the New York Convention, subject to its conditions and local law. The Convention does not by itself guarantee automated transfer, interim freezing, or post-transfer clawback, and automated execution can race a dispute filing (see `ISSUE-03`).

### Layer 4: Capital & Systemic Backstop Layer
* **Protocol Economics:** Funded via tiered SaaS subscriptions and institutional actuarial query fees, scaled dynamically by enterprise audit volume.
* **Systemic Backstop Reserve:** A segregated third-line liquidity reserve, accumulated from protocol surplus, intended to stabilize settlement execution during extreme macro dislocations `[Hypothesis]`. Unresolved tension: if this reserve pays counterparty losses, that may constitute risk-bearing/pooling and undermine the non-insurer positioning; permitted uses, payout conditions, and fund ownership are not yet defined (see `ISSUE-01`).

---

## 3. Adversarial Threat Model & 10 Counter-Patches

S-ABS is designed under a zero-trust, adversarial assumption. Below are the 10 primary attack vectors identified through red-teaming and their corresponding proposed architectural counter-patches. The counter-patches are design hypotheses `[Hypothesis]` `[Needs empirical validation]`, not demonstrated defenses; several depend on unresolved issues noted in the rows.

| # | Threat Vector | Attack Mechanism | Architectural Counter-Patch |
| :--- | :--- | :--- | :--- |
| **01** | **High-Frequency Window Dressing** | Temporarily borrowing funds (flash loans / intraday transfers) to inflate balances during API polling, then withdrawing immediately. | **Programmable Time-Lock & Dynamic Lien:** Eligible buffers require a minimum 72-hour lock and cryptographic lien encumbrance while active $\text{Cap}$ commitments are open. |
| **02** | **Sovereign Asset Freeze** | A host government freezes domestic bank accounts or custodians due to sanctions or geopolitical conflict, rendering $\text{Cap}$ uncollectible. | **Multi-Jurisdictional RWA Dispersion:** Prohibits single-country concentration; applies real-time geopolitical risk haircuts that zero out assets in high-freeze jurisdictions. |
| **03** | **Default Contagion (Domino Cascade)** | Entity A defaults, eroding Entity B's receivables and triggering simultaneous credit contraction across hundreds of linked firms. | **Dynamic Counterparty Haircuts & Circuit Breakers:** Receivables are discounted by the debtor's S-ABS score; rapid network-wide score drops trigger automated settlement pacing. |
| **04** | **Oracle Bribery & AI Manipulation** | Colluding insiders or adversarial inputs corrupt ERP/bank feeds or trick valuation models into issuing false `AAA` ratings. | **Threshold ZKP & Validator Slashing:** Verifies cryptographic bank/custodian signatures rather than raw mutable inputs; validator nodes stake collateral intended to be subject to slashing (stated as 100%) upon audit failure; who adjudicates "audit failure", minimum stake, Sybil resistance, and legal enforceability of slashing are unresolved (see `ISSUE-12`). Also, an issued `credit_rank` such as "AAA" is not a regulated credit rating; its regulatory treatment is unverified (see `ISSUE-01`). |
| **05** | **Unlicensed Insurance Classification** | Financial regulators classify S-ABS as an unauthorized insurer collecting premiums and paying claims, halting operations. | **Dual-Contract Commercial Structure & Regulator API (unverified legal hypothesis):** Intended to be structured as B2B liquidated damages SaaS, with a macro-risk monitoring API for central banks whose privacy properties depend on differential-privacy calibration that is not yet specified (see `ISSUE-01`, `ISSUE-04`). Self-classification as "SaaS, not insurance" does not bind regulators or courts. |
| **06** | **Hyperinflation & Fiat Collapse** | Global monetary crisis causes sovereign bonds and fiat currencies to lose >50% real value simultaneously, wiping out buffer collateral. | **Hard-Asset Priority Weighting:** Assigns superior collateral weights to non-fiat physical infrastructure assets (bullion, energy capacity, data-center power rights, logistics slots). |
| **07** | **Dead-Capital Opportunity Cost** | Enterprises abandon the protocol because locking cash/treasuries for 72+ hours incurs unacceptable working-capital opportunity costs. | **Yield-Bearing Escrow:** Intended to stream underlying treasury, staking, or commodity yields (stated as 100%) to the depositor during the lock period, offsetting part of the opportunity cost; lockup/liquidity, haircut, fee, tax, and credit-risk costs remain. |
| **08** | **Collusive Sham Disputes** | Entity A and shell Entity B stage a fake contract breach to drain escrowed funds into B prior to A declaring fraudulent bankruptcy. | **Graph Independence Verification & Milestone Release:** Analyzes UBOs, payment graphs, and metadata; high-correlation pairs would be barred from instant payout and restricted to audited milestone releases; the graph-independence detection itself is unresolved (see `ISSUE-11`). |
| **09** | **Circuit-Breaker Bank Run** | Participants anticipate an impending circuit breaker and simultaneously withdraw buffers minutes prior, causing a self-fulfilling liquidity run. | **Asymmetric Exit Queue & Jitter:** Enforces randomized cooldown delays (jitter) on buffer releases and keeps circuit-breaker trigger curves non-linear inside `[Foundry Core / Proprietary Calibration]`. |
| **10** | **Adverse Selection in Failure Logs** | Firms submit trivial failure logs to earn buffer discounts while concealing catastrophic engineering defects ("lemon market"). | **Silence Haircut & Retroactive Clawback:** Penalizes statistically anomalous low-failure reporting rates against sector baselines; unlogged real-world failures would trigger score collapse and backstop penalties; detection baselines, severity weighting, and the legal basis for retroactive penalties/clawback are unresolved (see `ISSUE-03`, `ISSUE-08`). |

---

## 4. Interdisciplinary Control Mechanisms

Beyond discrete security patches, S-ABS incorporates four continuous dynamic regulators derived from control theory, network science, behavioral economics, and thermodynamics:

### 4.1 Macro-Adaptive Governor (PID Control Loop)
Drawing on Ashby's *Law of Requisite Variety*, static reserve ratios fail under non-stationary market regimes. S-ABS proposes a closed-loop **PID Controller** ingesting macro stress telemetry (volatility indices, credit spreads, supply-chain latency) `[Hypothesis]` `[Needs empirical validation]`. As control engineering this is not yet defined in the public layer: controlled variable, setpoint, error signal, sampling period, actuator limits, and stability conditions are unspecified, and stress-time haircut increases could amplify Cap contractions procyclically (see `ISSUE-05`).
* **Proportional ($P$):** Scales required buffer haircuts linearly with immediate market stress deviations.
* **Integral ($I$):** Accumulates persistent systemic strain to prevent gradual under-collateralization during prolonged downturns.
* **Derivative ($D$):** Detects rapid acceleration in default velocity (*critical slowing down*), preemptively extending time-lock durations before cascading failures materialize.

### 4.2 Percolation Concentration Tax
In scale-free commercial networks, failure of a single central hub (e.g., a major custodian bank or dominant counterparty) triggers rapid percolation collapse. S-ABS evaluates network topology in real time and would apply an exponential **Percolation Concentration Tax** whenever an entity's reliance on a single custodian, jurisdiction, or counterparty exceeds systemic safety bounds, aiming to incentivize mesh diversification `[Hypothesis]` `[Needs empirical validation]`. The tax does not appear in the public Cap formula, and the concentration metric / correlation structure behind $H_k(\text{Geo}, \text{Conc})$ is not yet defined (see `ISSUE-06`).

### 4.3 Demurrage & Asymmetric Hysteresis
To prevent post-certification complacency (moral hazard), `Dynamic Credit Pass` scores undergo continuous **Demurrage** (exponential half-life decay $e^{-\lambda \Delta t}$) unless refreshed by verified audit heartbeats and telemetry updates. Furthermore, S-ABS enforces **Asymmetric Hysteresis**: recovering a downgraded rank would require significantly longer lock durations and stricter verification than initial onboarding `[Hypothesis]`. The demurrage decay form $e^{-\lambda \Delta t}$ is defined `[Defined]`, but calibration of $\lambda$ and hysteresis multipliers, and their behavioral effect, need validation (see `ISSUE-07`).

### 4.4 Negative Entropy Feedback (Dissipative Metabolism)
Modeled as an open dissipative structure, S-ABS rewards entities that externalize internal operational entropy (R&D failures, near-misses, stress-test anomalies) through **Cryptographic Provenance Oracles** into **R&D Failure Repositories**. Verified failure transparency lowers uncertainty in actuarial modeling, granting a proportional expansion in the entity's effective $\text{Cap}$ via the $\mathcal{F}(\text{Logs}_i)$ multiplier, bounded by the README invariant $\text{Cap}_i(t) \le B_i(t)$ `[Defined]`. Whether disclosure signals lower risk, and how trivial-log flooding, staleness, and legal exposure from disclosure (admissions, trade secrets) are handled, is unresolved (see `ISSUE-08`, `ISSUE-14`).

*(Note: Specific PID gain coefficients, percolation critical thresholds $N_{\text{crit}}$, demurrage half-life constants $\lambda$, silence-penalty sector distributions, and exit-queue jitter functions are isolated within `[Foundry Core / Proprietary Calibration]`.)*

---

## 5. Protocol Execution Flows (Sequence Diagrams)

### 5.1 Normal Operation: Threshold ZKP Attestation & Yield-Bearing Lock

```mermaid
sequenceDiagram
    autonumber
    participant Enterprise as Enterprise i (Debtor)
    participant Escrow as Yield-Bearing Escrow (Multi-Jurisdictional RWA)
    participant Oracle as Layer 2: Audit, Oracle & PID Governor
    participant Counterparty as Enterprise j (Counterparty)

    Enterprise->>Escrow: Allocate Sovereign Debt / Bullion RWA (Min 72h Timelock)
    Escrow-->>Enterprise: Stream 100% Underlying Asset Yield (Real-Time)
    Oracle->>Escrow: Verify Custody, Dispersion & PID Haircuts
    Oracle->>Oracle: Compute Cap_i(t) & Graph Independence Check
    Counterparty->>Oracle: POST /v1/zkp/verify-threshold (R_req = $25M)
    Oracle-->>Counterparty: Return Threshold ZKP ("YES": Cap_i(t) >= R_req) + Receipt
    Note over Enterprise,Counterparty: Raw balance sheet data is not directly disclosed in this step (see privacy limits in §2)
    Enterprise->>Escrow: Bind Programmable Pledge to Bilateral Contract Hash
```

### 5.2 Breach Event: Rule-Based Settlement & Arbitral Dispute Routing `[Hypothesis]`

```mermaid
sequenceDiagram
    autonumber
    participant Oracle as Staked Validator Quorum
    participant GraphEngine as Graph Independence Engine
    participant Escrow as Smart Escrow Contract
    participant Counterparty as Enterprise j (Creditor)
    participant Arbitration as SIAC / ICC Tribunal (NY Convention)

    Oracle->>Escrow: Submit Cryptographic Breach Proof (Quorum Signed)
    Escrow->>GraphEngine: Verify Non-Collusion (UBO & Cashflow Graph)
    alt Graph Independence == PASS & No Dispute Filed
        GraphEngine-->>Escrow: Approved for Deterministic Execution
        Escrow->>Counterparty: Auto-Transfer Liquidated Damages (Up to Cap)
    else High Correlation Detected OR Dispute Filed Within Window
        GraphEngine-->>Escrow: Flagged (Collusion Risk / Dispute Hold)
        Escrow->>Escrow: Freeze Funds in Neutral Dispute Hold
        Escrow->>Arbitration: Route ZKP Receipts & Lineage Root as Prima Facie Evidence
        Arbitration-->>Escrow: Issue Binding Arbitral Award / Clawback Order
    end
```

## Grounding & Verification Requirements (batch 4 B-2)

Status note (2026-12-20): the claims below remain [Hypothesis] / [Unverified]. This section does not ground them; it specifies exactly what evidence would be required before any of them may be stated as established, and cites only official sources verified on 2026-12-20. No legal conclusion is asserted.

### B2-4. Layer 4 backstop reserve vs. "bears no risk"
- The two claims cannot both stand undefined. Grounding is a definition, to be fixed before operation: permitted uses of the reserve, payout conditions and triggers, funding source and ownership of accumulated surplus, and the decision-maker for payouts. If the reserve pays counterparty losses, the arrangement bears risk and the non-insurer positioning (B2-3) must be re-examined on that basis; if it never pays losses, its function must be renamed to what it actually does (e.g. operational liquidity) and the "backstop" wording removed.

### B2-11. Failure-log disclosure expanding Cap
- Grounding required: (1) adverse-selection controls with stated detection baselines and severity weighting (trivial-log flooding, stale logs, selective disclosure); (2) legal-exposure handling for disclosers — disclosed failure logs may function as admissions in litigation and may leak trade secrets; the specification must state redaction standards, use restrictions binding recipients, and that disclosure is voluntary with informed consent about these risks; (3) empirical evidence that disclosure predicts lower loss, without which the Cap multiplier F(Logs) remains [Unverified].
