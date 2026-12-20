# Standard JSON Schemas & API Specifications


> **Terminology:** The disclosure layer is Public / Foundry Core. The schema field `tier` (e.g. `TIER_2_FULL_ESCROW`) is an economic escrow/access tier and is kept unchanged; "Tier" is reserved for such economic access / license tiers.

[*日本語版はこちら (02_schema_api.ja.md)*](./02_schema_api.ja.md)

> **Document Status**: RFC Draft v1.0 (Public Specification)  
> **Scope**: Standard JSON-LD payloads for `Dynamic Credit Pass`, `Threshold ZKP` attestation interfaces, `Cryptographic Provenance Oracle` ingestion schemas, and `Reinsurance Actuarial Feeds`.

---

## 1. Design Principles for System Interoperability

To function as an open, low-layer credit and risk protocol, S-ABS exposes strictly typed, stateless JSON/REST and gRPC interfaces. External systems—including Open Banking APIs, ERP ledgers, R&D Failure Repositories, Cryptographic Provenance Oracles, and Reinsurance Actuarial Engines—are intended to interact through these public schemas `[Hypothesis]` `[Not implemented]`. The payloads below are illustrative examples, not evidence of a running service; maturity tags follow the README legend (`[Defined]` / `[Hypothesis]` / `[Not implemented]` / `[Needs empirical validation]`).

---

## 2. Standard Schema: `Dynamic Credit Pass` (v1.0)

The `Dynamic Credit Pass` is the machine-verifiable credential issued to an entity $i$ at timestamp $t$. It is intended to expose solvency tiering and active `Cap` commitments while not directly revealing underlying raw asset balances `[Hypothesis]`. Privacy is limited: the example itself discloses a cap floor amount, primary jurisdiction, collateral jurisdictions and asset classes, and a credit rank (see `ISSUE-04`, `ISSUE-09` in [`ISSUES.en.md`](../ISSUES.en.md)).

```json
{
  "$schema": "https://s-abs.org/schemas/credit-pass/v1.0.json",
  "pass_id": "sabs:pass:8f92a1c4-77b0-4e91-9d2a-1104c8b9e012",
  "protocol_version": "1.0.0",
  "issued_at": "2026-11-22T06:00:00Z",
  "expires_at": "2026-11-25T06:00:00Z",
  "demurrage_half_life_active": true,
  "entity": {
    "did": "did:web:enterprise-alpha.example.com",
    "jurisdiction_primary": "CH",
    "graph_independence_verified": true
  },
  "solvency_attestation": {
    "tier": "TIER_2_FULL_ESCROW",
    "credit_rank": "AAA",
    "consecutive_clean_days": 1460,
    "verified_cap_floor": {
      "amount": 50000000,
      "currency": "USD",
      "attestation_mode": "THRESHOLD_ZKP_BOUND"
    },
    "collateral_profile": {
      "multi_jurisdictional_dispersion": true,
      "jurisdictions": ["CH", "SG", "AE"],
      "asset_classes": ["SOVEREIGN_DEBT", "PHYSICAL_BULLION_RWA", "INFRA_CAPACITY"],
      "yield_pass_through_enabled": true,
      "min_timelock_hours": 72
    }
  },
  "telemetry_metabolism": {
    "provenance_oracle_bound": true,
    "negative_entropy_bonus_active": true,
    "silence_penalty_status": "CLEAR"
  },
  "legal_settlement_binding": {
    "framework": "BILATERAL_LIQUIDATED_DAMAGES",
    "arbitration_seat": "SIAC_SINGAPORE",
    "ny_convention_enforceable": true
  },
  "calibration_binding": {
    "parameter_set_id": "ps-example-0001",
    "parameter_commitment": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
    "circuit_id": "example-circuit-v1",
    "circuit_hash": "sha256:2222222222222222222222222222222222222222222222222222222222222222",
    "verification_key_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
    "proof_system": "example-proof-system-v1",
    "schema_version": "1.1",
    "issuer_key_id": "example-issuer-key-1",
    "valid_from": "2026-11-01T00:00:00Z",
    "valid_until": "2027-02-01T00:00:00Z",
    "revocation_ref": "registry-example:v1:position-0001"
  },
  "asset_valuation_epoch": "2026-11-22T00:00:00Z",
  "aggregate_commitment_binding": {
    "committed_total_commitment": "sha256:4444444444444444444444444444444444444444444444444444444444444444",
    "invariant": "sum(committed) <= Cap",
    "invariant_proof_ref": "example-invariant-proof-0001"
  },
  "cryptographic_proof": {
    "zkp_circuit_id": "sabs-cap-threshold-v1",
    "zkp_proof_hex": "0x19a8f0c3e7b2...94d1",
    "validator_quorum_signatures": [
      {
        "validator_id": "did:sabs:validator:node-ch-01",
        "staked_collateral_verified": true,
        "signature": "0x8b4e21...f09a"
      }
    ]
  }
}
```

### Key Field Definitions
* `credit_rank` (example: `"AAA"`): An internal protocol label, **not** a regulated credit rating and not comparable to agency ratings; the mapping from Cap/telemetry to rank is not defined in the public layer, and whether issuing such labels implicates credit-rating regulation is an unverified legal question (see `ISSUE-01`).
* `verified_cap_floor`: Declares an attested self-coverage floor amount ($\text{Cap}_i(t)$) at issuance, without revealing exact upper-bound reserves. It is not a guarantee of future payment: it depends on asset valuation/liquidity, oracle/validator input truthfulness (a ZKP proves computation, not input truth), legal enforceability, and on aggregate concurrent commitments staying within $\text{Cap}$ — a reservation/exclusion rule for which is not yet defined (see `ISSUE-01`–`ISSUE-03`, `ISSUE-09`–`ISSUE-12`).
* `ny_convention_enforceable` (example: `true`): An assertion by the issuer, not a legal determination. The New York Convention governs enforcement of arbitral awards under its conditions; it does not guarantee automated escrow transfer, freezing, or clawback (see `ISSUE-03`).
* `multi_jurisdictional_dispersion`: Boolean flag asserting collateral is distributed across jurisdictions, intended to reduce (not neutralize) single-state freeze risk; correlation of freeze/liquidity shocks across jurisdictions is unvalidated.
* `silence_penalty_status`: Indicates whether the entity's operational failure reporting frequency aligns with sector statistical baselines (`CLEAR`, `WARNING`, `HAIRCUT_APPLIED`).
* `validator_quorum_signatures`: Cryptographic signatures from bonded validator nodes whose staked collateral is intended to be subject to slashing (stated as 100%) upon audit failure; adjudication of audit failure, minimum stake, Sybil resistance, and slashing enforceability are unresolved (see `ISSUE-12`).

### Calibration Binding & Public Invariants (batch 4 (A)) [Defined format] [Not implemented registry]

The Cap judgment depends on non-public calibration (haircuts, $\alpha$, $\mathcal{F}(\text{Logs})$, $\mathcal{H}(\text{Geo},\text{Conc})$, demurrage parameters). Every `Dynamic Credit Pass` MUST therefore carry: (1) a `calibration_binding` envelope (canonical policy in the profile repository; salted commitment — bare hashes of low-entropy values are prohibited — with `parameter_commitment`/`circuit_hash`/`verification_key_hash` as public inputs of the threshold proof); (2) `asset_valuation_epoch`, the valuation time the Cap refers to; and (3) `aggregate_commitment_binding`, a commitment to the aggregate of concurrent commitments together with a proof reference for the public invariant $\sum \text{committed} \le \text{Cap}$. The invariant itself is public and a proof target even where the calibration values are not: [Publicly reproducible] as a statement, [Bound but non-public] as to which parameter set produced the Cap, and [Unverified] as to haircut/parameter adequacy and loss probability.

- **Haircut table (undecided).** Whether the haircut table is published is not decided here. The two options and their consequences: publish it (counterparties can verify Cap adequacy themselves), or keep it non-public under the binding envelope (counterparties can verify identity/consistency/validity only, and **cannot verify Cap adequacy** — any presentation of the pass MUST say so rather than implying a verifiable guarantee).
- **Normative values.** Challenge periods and validator quorum/stake rules determine counterparty rights and are normative values under the canonical policy: the default is publication with versioning. This section classifies only; it does not set or publish any such value. Passes without the envelope: calibration identity [Unverified].

---

## 3. Ingestion Schema: Provenance Oracle & Failure Telemetry

To compute the **Negative Entropy Feedback** multiplier $\mathcal{F}(\text{Logs}_i)$ and enforce the **Silence Haircut**, S-ABS is intended to ingest standardized telemetry packets (privacy properties not yet established; see `ISSUE-04`) from external **Cryptographic Provenance Oracles** and **R&D Failure Repositories**.

```json
{
  "$schema": "https://s-abs.org/schemas/telemetry-ingest/v1.0.json",
  "telemetry_id": "sabs:tel:3c71e9a0-12b4-4f88-a019-5541d2e8c901",
  "entity_did": "did:web:enterprise-alpha.example.com",
  "timestamp": "2026-11-22T05:45:12Z",
  "sector_code": "ISIC_2100_PHARMA_RND",
  "provenance_verification": {
    "hardware_tee_attested": true,
    "thermodynamic_cost_verified": true,
    "causal_lineage_root": "0x7f83b1657ff1fc53b92dc18148a1d65dfc2d4b1fa3d677284addd200126d9069",
    "integrity_score_normalized": 0.96
  },
  "failure_entropy_metrics": {
    "event_type": "BOUNDARY_EXPLORATION_FAILURE",
    "payload_disclosed": false,
    "zkp_frontier_expansion_proof": "0x44c2a9...11e0"
  }
}
```

---

## 4. Core API Endpoints (REST / JSON)

### 4.1 `POST /v1/zkp/verify-threshold` (Threshold ZKP Attestation)
Intended to let a prospective counterparty verify whether Entity $i$ holds sufficient $\text{Cap}_i(t)$ to cover a specific transaction requirement $R_{\text{req}}$ (`YES` / `NO`), without directly exposing raw balance-sheet data `[Hypothesis]` `[Not implemented]` (reference circuit unresolved, see `ISSUE-09`). Repeated queries at varying $R_{\text{req}}$ could narrow down $\text{Cap}_i(t)$ by binary search; query rate-limiting/coarsening is not yet specified.

**Request Payload:**
```json
{
  "target_entity_did": "did:web:enterprise-alpha.example.com",
  "counterparty_did": "did:web:supplier-beta.example.com",
  "required_cap_usd": 25000000,
  "settlement_currency": "USD",
  "proposed_duration_hours": 720
}
```

**Response Payload:**
```json
{
  "request_id": "req-99281-ab4f",
  "evaluated_at": "2026-11-22T06:05:00Z",
  "threshold_satisfied": true,
  "graph_independence_check": "PASS",
  "macro_governor_status": "NORMAL_REGIME",
  "zkp_attestation_receipt": {
    "circuit": "sabs-cap-threshold-v1",
    "public_inputs_hash": "0x9e21...44b8",
    "proof": "0x3a7f...88c1"
  }
}
```
*(Note: If `graph_independence_check` detects high UBO or transactional correlation between `target_entity_did` and `counterparty_did`, instant automated settlement is disabled and routed to milestone-based escrow release.)*

### 4.2 `POST /v1/escrow/lock-commitment` (Dynamic Lien & Yield Pass-Through)
Intended to bind a verified buffer slice to a specific **Bilateral Liquidated Damages Agreement**, activating the programmable time-lock while routing native yield to the depositor (target design: 100%, subject to custody/fees/taxes; lockup costs remain). Note: no rule yet ensures the sum of committed slices across agreements stays within $\text{Cap}_i(t)$; without a reservation/exclusion ledger the same buffer could be committed multiple times.

**Request Payload:**
```json
{
  "pass_id": "sabs:pass:8f92a1c4-77b0-4e91-9d2a-1104c8b9e012",
  "contract_hash": "0x5d41402abc4b2a76b9719d911017c592",
  "committed_cap_usd": 25000000,
  "lock_duration_hours": 720,
  "arbitration_clause_id": "SIAC-MODEL-2026-V1"
}
```

### 4.3 `GET /v1/actuarial/reinsurance-feed/{entity_did}` (Reinsurance Actuarial Feed)
Intended to provide standardized risk metrics to authorized **Reinsurance Actuarial Engines** for pricing excess-of-loss (XoL) tail coverage above the entity's self-absorbed $\text{Cap}$ `[Hypothesis]` `[Needs empirical validation]`. The example `actuarial_loss_probability_modifier` value is illustrative, uncalibrated, and without derivation basis; no loss-distribution model, calibration method, or definition domain is provided yet (see `ISSUE-15`). Disclosed metrics such as failure-logging percentile also limit privacy.

**Response Payload:**
```json
{
  "entity_did": "did:web:enterprise-alpha.example.com",
  "feed_timestamp": "2026-11-22T06:10:00Z",
  "self_insured_retention_floor_usd": 50000000,
  "empirical_risk_metrics": {
    "continuous_audit_uptime_ratio": 0.9998,
    "verified_failure_logging_percentile": 88.5,
    "hub_concentration_index": "LOW_DISPERSION",
    "actuarial_loss_probability_modifier": 0.72
  },
  "oracle_signature": "0x7c11...e402"
}
```

### 4.4 `GET /v1/regulator/macro-systemic-monitor` (Privacy-Preserving Regulatory API)
Intended to be provided free of charge to central banks and financial supervisory authorities, exposing aggregated systemic stress indicators `[Hypothesis]` `[Not implemented]`. The example specifies only a differential-privacy $\epsilon$; without $\delta$, population, composition accounting, and reconstruction-attack analysis, privacy against individual-entity inference is not established (see `ISSUE-04`).

**Response Payload:**
```json
{
  "timestamp": "2026-11-22T06:15:00Z",
  "network_aggregate_metrics": {
    "total_verified_buffer_liquidity_band": "10B_TO_50B_USD",
    "macro_pid_governor_regime": "NOMINAL",
    "percolation_hub_stress_index": 0.14,
    "circuit_breaker_proximity": "GREEN"
  },
  "differential_privacy_epsilon": 0.1
}
```

---

*Note: Internal scoring weights, PID gain matrices, and differential privacy noise generators powering these endpoints reside within `[Foundry Core / Proprietary Calibration]`.*