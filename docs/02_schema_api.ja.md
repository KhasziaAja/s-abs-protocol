# 標準JSONスキーマおよびAPIインターフェース仕様


> **用語:** 公開層は Public / Foundry Core と呼ぶ。スキーマ項目 `tier`（例: `TIER_2_FULL_ESCROW`）は経済的なエスクロー／アクセス階層であり維持する。「Tier」はこのような経済的アクセス／ライセンス階層の専用語とする。

[*English Version (02_schema_api.en.md)*](./02_schema_api.en.md)

> **文書ステータス**: RFC ドラフト v1.0（Public 仕様）
>
> **対象範囲**: `Dynamic Credit Pass` の標準JSON-LDペイロード、`Threshold ZKP` 証明インターフェース、`Cryptographic Provenance Oracle` 取り込みスキーマ、および `Reinsurance Actuarial Feeds`（再保険数理フィード）。

## 1. システム相互運用性のための設計原則

オープンな低レイヤー信用・リスクプロトコルとして機能するため、S-ABSは厳密に型定義されたステートレスなJSON/RESTおよびgRPCインターフェースを公開する。Open Banking API、ERP元帳、R&D失敗リポジトリ、暗号学的来歴オラクル、再保険数理エンジンなどの外部システムは、これらの公開スキーマを介して連携することを想定する `[仮説]` `[未実装]`。以下のペイロードは例示であり、稼働中サービスの証拠ではない。成熟度タグはREADMEの凡例（`[定義済み]`／`[仮説]`／`[未実装]`／`[要実証]`）に従う。

## 2. 標準スキーマ：`Dynamic Credit Pass` (v1.0)

`Dynamic Credit Pass` は、時点 $t$ においてエンティティ $i$ に発行される機械検証可能なクレデンシャルである。背後にある生の資産残高を直接明かすことなく、支払能力ランクおよび有効な自前補償枠（$\text{Cap}$）のコミットメントを公開することを目指す `[仮説]`。プライバシーには限界がある。例示自体が補償下限額、主法域、担保法域・資産クラス、信用ランクを開示している（[`ISSUES.ja.md`](../ISSUES.ja.md) の `ISSUE-04`、`ISSUE-09`）。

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

### 主要フィールド定義

* `credit_rank`（例： `"AAA"`）: プロトコル内部のラベルであり、規制上の信用格付ではなく、格付機関の格付と比較可能でもない。Cap／テレメトリからランクへの対応は公開層で定義されておらず、このようなラベル付与が信用格付規制に触れるかは未検証の法務論点である（`ISSUE-01`）。
* `verified_cap_floor`: 正確な準備金の上限額を明かすことなく、発行時点における自前補償の下限額（$\text{Cap}_i(t)$）を宣言する。これは将来の支払いの保証ではない。資産評価・流動性、オラクル／バリデータ入力の真実性（ZKPは計算の証明であって入力の真実の証明ではない）、法執行可能性、および同時コミットメント合計が $\text{Cap}$ 内に収まること（そのための予約・排他規則は未定義）に依存する（`ISSUE-01`〜`ISSUE-03`、`ISSUE-09`〜`ISSUE-12`）。
* `ny_convention_enforceable`（例： `true`）: 発行者の主張であり、法的判断ではない。ニューヨーク条約はその条件の下で仲裁判断の執行を規律するもので、エスクロー自動送金・凍結・爪戻しを保証しない（`ISSUE-03`）。
* `multi_jurisdictional_dispersion`: 単一国家による凍結リスクを低減する狙いで（無力化ではない）、担保が複数法域に分散配置されていると主張するブール値フラグ。法域間の凍結・流動性ショックの相関は未検証である。
* `silence_penalty_status`: エンティティの運用失敗報告頻度が業種別統計ベースラインと整合しているかを示すステータス（`CLEAR`、`WARNING`、`HAIRCUT_APPLIED`）。
* `validator_quorum_signatures`: 監査失敗時に預託保証金が没収（スラッシング、目標設計では100%）される想定の検証ノード群による暗号学的署名。監査失敗の判定主体、最低ステーク額、Sybil耐性、スラッシングの執行可能性は未解決である（`ISSUE-12`）。


### キャリブレーション束縛と公開不変条件（第4弾(A)）[Defined format] [Not implemented registry]

Cap判定は非公開キャリブレーション（ヘアカット、$\alpha$、$\mathcal{F}(\text{Logs})$、$\mathcal{H}(\text{Geo},\text{Conc})$、デマレッジ・パラメータ）に依存する。したがって全ての `Dynamic Credit Pass` は次を必須とする: (1) `calibration_binding` エンベロープ（正準ポリシーはプロフィール・リポジトリ。ソルト付きコミットメント、低エントロピー値の素ハッシュ禁止。`parameter_commitment`/`circuit_hash`/`verification_key_hash` は閾値証明の公開入力とする）、(2) Capが参照する評価時点 `asset_valuation_epoch`、(3) 同時コミットメント総額へのコミットメントと公開不変条件 $\sum \text{committed} \le \text{Cap}$ の証明参照 `aggregate_commitment_binding`。不変条件自体は校正値が非公開でも公開し証明対象とする: 命題としては [Publicly reproducible]、どのパラメータ集合がCapを生んだかは [Bound but non-public]、ヘアカット／パラメータ妥当性と損失確率は [Unverified]。

- **ヘアカット表（未決）。** 公開可否はここでは決定しない。二択と帰結: 公開する（相手方がCap妥当性を自ら検証できる）か、束縛エンベロープの下で非公開とする（相手方は同一性・一貫性・有効期間のみ検証でき、**Cap妥当性は検証できない**。パスの提示では検証可能な保証であるかのように示さず、その旨を明記しなければならない）。
- **規範値。** 異議申立期間やバリデータ定足数・ステーク規則は相手方の権利に効く規範値であり、原則は版管理付き公開である。本節は分類のみで、値の設定・公開はしない。エンベロープのないパスはキャリブレーション同一性 [Unverified]。

## 3. 取り込みスキーマ：来歴オラクルおよび失敗テレメトリ

**負のエントロピー還元ループ（Negative Entropy Feedback）** 係数 $\mathcal{F}(\text{Logs}_i)$ の算出および **沈黙の減点（Silence Haircut）** の執行を行うため、S-ABSは外部の **暗号学的来歴オラクル（Cryptographic Provenance Oracles）** および **R&D失敗リポジトリ（R&D Failure Repositories）** から標準化されたテレメトリを受信することを想定する（プライバシー特性は未確立、`ISSUE-04`）。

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

## 4. コアAPIエンドポイント (REST / JSON)

### 4.1 `POST /v1/zkp/verify-threshold` (閾値ゼロ知識証明検証)

取引相手候補が、エンティティ $i$ の生の貸借対照表データを直接閲覧することなく、特定の取引要求額 $R_{\text{req}}$ をカバーするのに十分な $\text{Cap}_i(t)$ を保有しているか（`YES` / `NO`）を検証することを目指すエンドポイント `[仮説]` `[未実装]`（リファレンス回路は未解決、`ISSUE-09`）。$R_{\text{req}}$ を変えて照会を繰り返せば二分探索で $\text{Cap}_i(t)$ を絞り込める。照会制限・粗粒度化は未規定である。

**リクエストペイロード:**

```json
{
  "target_entity_did": "did:web:enterprise-alpha.example.com",
  "counterparty_did": "did:web:supplier-beta.example.com",
  "required_cap_usd": 25000000,
  "settlement_currency": "USD",
  "proposed_duration_hours": 720
}
```

**レスポンスペイロード:**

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

*(注：`graph_independence_check` において `target_entity_did` と `counterparty_did` の間に実質的支配者（UBO）や取引履歴の高度な相関が検知された場合、即時自動清算は無効化され、第三者監査を伴うマイルストーン型段階解放エスクローへルーティングされる。)*

### 4.2 `POST /v1/escrow/lock-commitment` (動的質権および利回り透過ロック)

検証済みバッファーの一部を特定の **2社間事前損害賠償予定約定（Bilateral Liquidated Damages Agreement）** に紐付け、預託者への利回り還元（目標設計では100%。ただしカストディ・手数料・税が前提で、ロックコストは残る）を維持したままプログラマブル・タイムロックを有効化することを目指す。注意：複数契約にわたるコミット済みスライス合計が $\text{Cap}_i(t)$ を超えない規則はまだなく、予約・排他台帳がなければ同一バッファを多重にコミットできてしまう。

**リクエストペイロード:**

```json
{
  "pass_id": "sabs:pass:8f92a1c4-77b0-4e91-9d2a-1104c8b9e012",
  "contract_hash": "0x5d41402abc4b2a76b9719d911017c592",
  "committed_cap_usd": 25000000,
  "lock_duration_hours": 720,
  "arbitration_clause_id": "SIAC-MODEL-2026-V1"
}
```

### 4.3 `GET /v1/actuarial/reinsurance-feed/{entity_did}` (再保険数理フィード)

認可された **再保険数理エンジン（Reinsurance Actuarial Engines）** に対し、エンティティの自己吸収枠 $\text{Cap}$ を超える超過損害再保険（XoL）のテールリスク料率を算定するための標準化リスク指標を提供することを目指す `[仮説]` `[要実証]`。例示の `actuarial_loss_probability_modifier` は未較正・算出根拠なしの例示値であり、損失分布モデル、較正方法、定義域はまだ提示されていない（`ISSUE-15`）。失敗ログ百分位等の開示指標もプライバシーを制限する。

**レスポンスペイロード:**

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

### 4.4 `GET /v1/regulator/macro-systemic-monitor` (プライバシー保護型・規制当局監視API)

中央銀行および金融監督当局に対して無償で提供されることを想定するエンドポイント。システミック・ストレス指標の集計値を公開することを目指す `[仮説]` `[未実装]`。例示は差分プライバシーの $\epsilon$ のみを示しており、$\delta$、母集団、合成の会計、再構築攻撃の分析がなければ、個別企業推定に対するプライバシーは確立していない（`ISSUE-04`）。

**レスポンスペイロード:**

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

*注：これらのエンドポイントを駆動する内部スコアリングの重み付け、PIDゲイン行列、および差分プライバシーノイズ生成器は `[Foundry Core / Proprietary Calibration]` 内に隔離されている。*