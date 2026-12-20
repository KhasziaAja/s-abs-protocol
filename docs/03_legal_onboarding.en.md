# Legal Settlement Framework & Phased Onboarding Flow

[*日本語版はこちら (03_legal_onboarding.ja.md)*](./03_legal_onboarding.ja.md)

> **Document Status**: RFC Draft v1.0 (Public Specification)  
> **Scope**: Legal structuring (*Lex Mercatoria*), Bilateral Liquidated Damages Term Sheet, International Commercial Arbitration routing, and the two-phase enterprise onboarding funnel designed to resolve cold-start friction.

---

## 1. Institutional Positioning: Digital *Lex Mercatoria*

S-ABS Protocol is intended to operate across sovereign borders without triggering regulatory classification as an unlicensed insurance carrier, and is therefore structured as a **commercial verification SaaS** in the tradition of *Lex Mercatoria* (private commercial ordering). **This is an unverified legal hypothesis, not a legal opinion or an established conclusion.** The reasoning "bilateral liquidated damages + SaaS, therefore not insurance" is a self-classification; regulators and courts may instead apply substance-over-form tests covering insurance/guarantee/surety, deposit-taking, escrow services, securities, payments, and credit-rating regulation (including for any `credit_rank` such as "AAA"), none of which has been analyzed jurisdiction by jurisdiction yet. Maturity tags follow the README legend (`[Defined]` / `[Hypothesis]` / `[Not implemented]` / `[Needs empirical validation]`). See `ISSUE-01`–`ISSUE-03` in [`ISSUES.en.md`](../ISSUES.en.md).

### 1.1 Structural Separation of Roles

| Entity / Role | Legal Function | Regulatory Boundary |
| :--- | :--- | :--- |
| **S-ABS Protocol Operator** | Objective state-verification engine and cryptographic attestation provider (intended role). | **Intended non-insurer positioning** `[Hypothesis]`: the design intends no premium pooling, risk underwriting, assumption of counterparty liability, or discretionary claims adjustment. Whether this holds under substance-over-form tests — especially if the Layer 4 backstop reserve ever pays counterparty losses — is unverified (see `ISSUE-01`). |
| **Depositor Enterprise ($i$)** | Asset owner placing reserves into a self-controlled, **Yield-Bearing Escrow** with a programmable lien. | Intended to retain beneficial ownership and native yield of collateral (stated as 100%) unless an objective contract breach is verified; actual treatment depends on custody, lien perfection, and insolvency law (see `ISSUE-02`). |
| **Counterparty ($j$)** | Commercial trading partner relying on `Dynamic Credit Pass` and `Threshold ZKP` attestations. | Enters a direct bilateral commercial contract with Entity $i$; would hold a lien claim upon verified trigger fulfillment, whose priority/enforceability (perfection against insolvency clawback) is not yet established (see `ISSUE-02`). |
| **Arbitral Institution** | Independent international tribunal (e.g., SIAC, ICC) designated in the bilateral agreement. | Provides arbitral awards that may be enforceable across the many jurisdictions party to the **New York Convention (1958)**, subject to its conditions, reservations, and local law. The Convention governs award enforcement; it does not guarantee automated escrow transfer, interim freezing, or post-transfer clawback (see `ISSUE-03`). |

---

## 2. Model Term Sheet: Bilateral Liquidated Damages Agreement

All `Tier 2 (Full Escrow)` commitments executed via S-ABS are intended to be governed by a standardized commercial rider attached to the underlying Master Services Agreement (MSA) or Supply Contract. The model rider below is a drafting hypothesis `[Hypothesis]`: the parties' acknowledgment that the arrangement is "not insurance" does not bind regulators or courts, a "first-priority" programmable lien requires jurisdiction-specific perfection (see `ISSUE-02`), and clauses deeming ZKP receipts *prima facie* evidence can bind the parties only to the extent the tribunal and applicable law allow (see `ISSUE-03`). The arbitration seat/institution is shown as a choice (`[SIAC / ICC]`, `[Singapore / Zurich]`) here while schema examples fix `SIAC_SINGAPORE`; harmonizing this is an open design decision.

```text
================================================================================
MODEL RIDER: BILATERAL LIQUIDATED DAMAGES & PROGRAMMABLE ESCROW AGREEMENT
================================================================================

1. NATURE OF ARRANGEMENT (NON-INSURANCE ACKNOWLEDGMENT)
   The Parties expressly acknowledge that this Agreement constitutes a bilateral
   commercial covenant for pre-estimated liquidated damages under general contract
   law. Neither the S-ABS Protocol nor its oracle operators act as an insurer,
   guarantor, or fiduciary risk-bearer.

2. DETERMINISTIC SELF-COVERAGE CAP (CAP) & DYNAMIC LIEN
   Obligor (Entity i) agrees to maintain eligible buffer collateral equal to or
   exceeding the Committed Cap (USD [AMOUNT]) within a designated Yield-Bearing
   Escrow. Obligee (Entity j) is granted a first-priority programmable security
   interest (lien) over said collateral for the duration of the Settlement Window.

3. OBJECTIVE TRIGGER CONDITIONS & AUTOMATED EXECUTION
   Upon cryptographic attestation by the designated Oracle Quorum that an Objective
   Breach Event (as defined in Schedule A: e.g., verified delivery default, SLA
   downtime breach, or insolvency filing) has occurred, the Escrow smart contract
   shall execute deterministic disbursement up to the Committed Cap.

4. GRAPH INDEPENDENCE & COLLUSION SAFEGUARD
   If automated graph telemetry detects undisclosed Ultimate Beneficial Owner
   (UBO) overlap or circular funding correlation between Obligor and Obligee,
   instant disbursement is suspended in favor of audited milestone verification.

5. DISPUTE RESOLUTION & ARBITRAL FINALITY (NEW YORK CONVENTION)
   Any dispute regarding oracle accuracy or trigger validity shall be finally
   resolved by expedited arbitration administered by [SIAC / ICC] in [Singapore /
   Zurich]. Cryptographic ZKP receipts and provenance lineage roots generated by
   the protocol shall be admissible as prima facie documentary evidence.
================================================================================
```

---

## 3. Resolving the Cold-Start Problem: Phased Onboarding Flow

Requiring enterprises to immediately lock multi-jurisdictional RWAs for 72+ hours creates prohibitive adoption friction in early network stages. S-ABS proposes to address this via a **two-phase progressive onboarding funnel** `[Hypothesis]` `[Not implemented]`:

```text
[ PHASE 1: ZERO-LOCK TELEMETRY ATTESTATION (Entry Tier) ]
  ├─ Onboarding: Read-Only Open Banking / ERP API + Provenance Oracle Binding
  ├─ Capital Lock: $0 (Zero working-capital lockup; zero subscription fee)
  ├─ Output: Lightweight Dynamic Credit Pass (Real-Time Solvency & Failure-Log Score)
  └─ Value Prop: Replaces static credit bureau reports; lowers baseline audit friction
                                     │
                                     ▼ (Triggered by High-Value Contract / L/C Cost)
[ PHASE 2: PROGRAMMABLE ESCROW & FULL CAP (Institutional Tier) ]
  ├─ Onboarding: Multi-Jurisdictional RWA / Treasury Allocation + Dynamic Lien
  ├─ Capital Lock: Minimum 72-Hour Programmable Lock (100% Yield Pass-Through)
  ├─ Output: Threshold ZKP ("YES/NO" Cap Proof) + Reinsurance Actuarial Feed
  └─ Value Prop [Hypothesis]: May reduce bank L/C fees (cited 1.5%–3.0%, source/applicability unverified) if counterparties accept it in lieu of an L/C; XoL reinsurance discounts are not established
```

### 3.1 Phase 1: Zero-Lock Telemetry Attestation (`TIER_1_TELEMETRY`)
* **Target Friction:** No capital lockup; integration targeted within 24 hours via read-only API keys `[Hypothesis]` `[Not implemented]` (reference connectors are unresolved, see `ISSUE-13`). "Zero-lock" means no collateral lock; it does not mean zero cost, zero risk, or a coverage guarantee, and a Phase 1 telemetry score must not be confused with a collateral-backed Phase 2 Cap.
* **Mechanism:** The enterprise connects its banking/ERP read feeds and binds its operational telemetry to a **Cryptographic Provenance Oracle**. S-ABS computes a real-time **Absorptive Capacity** score (subject to standard **Demurrage** decay if telemetry stops).
* **Commercial Utility (hypothesized):** Use in domestic B2B supply chains to attest operational health and engineering transparency without locking cash; counterparty acceptance is unvalidated.

### 3.2 Phase 2: Programmable Escrow & Full Cap (`TIER_2_FULL_ESCROW`)
* **Conversion Trigger:** When a Phase 1 enterprise bids on a cross-border contract, infrastructure project, or high-value SLA requiring a Letter of Credit (L/C), surety bond, or collateral deposit.
* **Mechanism:** Instead of paying bank L/C issuance fees (cited here as 1.5%–3.0%; source and applicability unverified, value unchanged), the enterprise would place existing sovereign debt or tokenized bullion into a **Yield-Bearing Escrow**, if counterparties accept this in lieu of an L/C `[Hypothesis]`.
* **Economic Outcome (hypothesized)** `[Hypothesis]` `[Needs empirical validation]`: The enterprise keeps its treasury yield (target design: 100% pass-through, subject to custody/fees/taxes and remaining lockup costs), satisfies the counterparty via `Threshold ZKP`, and exports its attested `Cap` floor to **Reinsurance Actuarial Feeds** in the hope of discounted excess-of-loss (XoL) tail coverage; no actuarial loss-distribution mapping or discount evidence exists yet (see `ISSUE-15`).

---

## 4. Dispute Lifecycle & Exit Queue Mechanics

1. **Normal Completion:** Upon expiration of the contract window without breach, the dynamic lien is intended to release automatically. Collateral would enter an **Asymmetric Exit Queue** (subject to randomized cooldown jitter) before returning to unrestricted liquidity, aiming to prevent coordinated liquidity runs `[Hypothesis]`; effectiveness and insolvency-law compatibility are unvalidated (see `ISSUE-02`).
2. **Objective Breach Trigger:** When a breach is attested by the bonded validator quorum, funds would transfer to the counterparty's settlement address. If a formal arbitration notice is filed within the challenge window, disputed funds would enter a neutral `Dispute Hold` state pending arbitral award. **Race condition:** if no notice is filed within the window — whose duration is not yet a public parameter — transfer may complete before any award, and post-transfer clawback mechanics are not specified; the New York Convention does not itself supply them (see `ISSUE-03`). Whether the challenge-window duration becomes a public parameter is an open design decision (unchanged here).

*(Note: Specific exit-queue jitter distributions, dispute challenge window durations, and validator slashing bond ratios are isolated within `[Foundry Core / Proprietary Calibration]`.)*

## Grounding & Verification Requirements (batch 4 B-2)

Status note (2026-12-20): the claims below remain [Hypothesis] / [Unverified]. This section does not ground them; it specifies exactly what evidence would be required before any of them may be stated as established, and cites only official sources verified on 2026-12-20. No legal conclusion is asserted.

### B2-3. "Not insurance" positioning and credit_rank
- Grounding required, per jurisdiction of operation, at the level of statutory elements — not by self-labeling: insurance/guarantee/surety substance tests, deposit-taking, escrow services, securities, payment services, and credit-rating regulation. The parties' contractual acknowledgment that the arrangement "is not insurance" does not bind regulators or courts.
- `credit_rank` values such as "AAA" resemble regulated credit-rating scales. Until the credit-rating analysis above exists, the display must either be removed or renamed to a form that cannot be mistaken for a regulated rating; the schema description added in batch 4 B-1 (internal label, not a regulated rating) is a disclosure, not a grounding.

### B2-5. Automated execution vs. arbitration; New York Convention; ZKP receipt evidence
- Official source verified: UNCITRAL, Convention on the Recognition and Enforcement of Foreign Arbitral Awards (New York, 1958) https://uncitral.un.org/en/texts/arbitration/conventions/foreign_arbitral_awards (checked 2026-12-20). The Convention addresses recognition/enforcement of awards; it does not supply interim freezing, automated transfer, or post-transfer clawback.
- Grounding required: (1) the challenge-window duration as a public normative parameter (rights-affecting values are public by the batch 4 (A) boundary policy), so the race condition in this chapter is bounded by a stated number; (2) a specified clawback path after transfer (who can compel return, under what instrument, in which forum); (3) the extent to which party agreement can bind a tribunal's evidence evaluation of ZKP receipts, per seat; (4) harmonization of seat/institution between this chapter's choice format and schema examples.
