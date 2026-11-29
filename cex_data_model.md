# CEX Data Model Reference

A logical data model for a centralized exchange (spot, spot margin, perpetuals and dated futures), consolidated from the design discussion: account shards with a single writer, a sequenced event log, a double-entry ledger, per-domain books, and derived data engines.

Every entity below has a table of **Field / Type / Meaning / Use cases**. Types are logical; physical types depend on the store.

---

## 0. Conventions

### 0.1 Type vocabulary

| Type | Meaning |
|---|---|
| `u64`, `i64`, `i32`, `i16`, `u8` | Fixed-width integers. IDs are unsigned |
| `Amount` | Signed integer in the asset's smallest unit (satoshi, 1e-6 USDT, cent). `NUMERIC(40,0)` in SQL, `i128` in Rust. Never a float |
| `Price`, `Qty` | Scaled integers at the instrument's tick and lot scale |
| `bps` | Integer basis points (1 bps = 0.01%) |
| `Rate` | Signed fixed-point fraction at 1e-8 scale (for example funding rate) |
| `Index` | High-precision cumulative factor (`u128`, 1e18 scale) for interest and funding indexes |
| `ts` | UTC timestamp. Event time comes from the log, never the wall clock |
| `seq` | Monotonic, gapless sequence number from a log or a producer |
| `enum` | Small integer or text with a CHECK. Allowed values are listed under Meaning |
| `T?` | Nullable |
| `ref(X)` | Cross-reference key to entity X. Deliberately **not** a database foreign key |
| `jsonb`, `bytes`, `text`, `bool` | As usual |

### 0.2 Store legend

| Code | Store | Role |
|---|---|---|
| MEM | Shard memory | Authoritative on the hot path, rebuilt from log plus snapshot |
| LOG | Sequenced event log | Durable source of truth for state changes |
| SQL | Relational database | Projections, control plane, statements, audit |
| KV | Key-value or wide-column store | Account-keyed history at scale |
| REDIS | Redis cluster | Cache for market data and snapshots, rebuildable |
| TSDB | Time-series store | Ticks, closed candles, long history |
| COL | Columnar warehouse | Analytics, surveillance, regulatory reporting |
| OBJ | Object storage | Snapshots, ranking evidence, documents |

### 0.3 Cross-cutting rules

- **Money is an integer.** Decimals live in `Asset.decimals` and are applied only for display.
- **Append-only vs mutable** is declared per entity. Corrections to append-only data are new records (reversals), never edits.
- **Reference data is versioned.** Every parameter row carries `version`, and changes take effect at a log sequence number, so replays are deterministic.
- **PII** is marked `(PII)` and encrypted at rest. It never flows into analytics or logs. Analytics uses surrogate user ids.
- **Idempotency keys** are named explicitly where they exist (`client_order_id`, `(trade_id, side)`, `(network, tx_hash, log_index)`, `withdrawal_id`, `run_id`).
- **Shard keys** follow the writer: `account_id` for account-scoped state, `symbol_id` for market-scoped state. IDs that embed a shard are noted.

---

## Entity catalog

| # | Entity | Domain | System of record | Shard key | Mutability |
|---|---|---|---|---|---|
| 1 | User | Identity | SQL | user_id | Mutable |
| 2 | KycProfile | Identity | SQL (restricted) | user_id | Mutable, versioned |
| 3 | ApiKey | Identity | SQL | user_id | Mutable |
| 4 | WhitelistAddress | Identity | SQL | user_id | Mutable |
| 5 | Asset | Reference | SQL, replicated | none | Rare changes, versioned |
| 6 | AssetNetwork | Reference | SQL, replicated | none | Rare changes, versioned |
| 7 | Instrument | Reference | SQL, replicated | none | Versioned |
| 8 | RiskBracket | Reference | SQL, replicated | none | Versioned |
| 9 | FeeSchedule | Reference | SQL, replicated | none | Versioned |
| 10 | UserFeeState | Reference | SQL plus shard cache | user_id | Batch updates |
| 11 | CollateralRule | Reference | SQL, replicated | none | Versioned |
| 12 | Account | Accounts | SQL master plus MEM | account_id | Status mutable |
| 13 | Balance | Accounts | MEM, projected to SQL | account_id | Projection |
| 14 | InternalTransfer | Accounts | SQL (saga) | from account_id | State machine |
| 15 | LedgerTx | Ledger | LOG, projected to SQL | date, shard_id | Append-only |
| 16 | LedgerEntry | Ledger | LOG, projected to SQL | date, shard_id | Append-only |
| 17 | BalanceSnapshot | Ledger | SQL or COL | snapshot_date | Append-only |
| 18 | Order | Trading | MEM (live), SQL or KV (history) | account_id | State machine |
| 19 | OrderEvent | Trading | LOG, then KV or COL | account_id | Append-only |
| 20 | ConditionalOrder | Trading | Trigger service store | account_id | State machine |
| 21 | BookOrder | Trading | Matcher MEM | symbol_id | Ephemeral |
| 22 | Trade | Trading | Matcher LOG, then TSDB or COL | symbol_id | Append-only |
| 23 | DepthSnapshot, DepthDelta | Market data | Market-data MEM, REDIS | symbol_id | Derived, ephemeral |
| 24 | BestBidAsk | Market data | REDIS | symbol_id | Latest value |
| 25 | Kline | Market data | REDIS (recent), TSDB | symbol_id | Closed candles immutable |
| 26 | Ticker24h | Market data | REDIS | symbol_id | Latest value |
| 27 | MarkIndexPrice | Market data | TSDB, REDIS | symbol_id | Append-only |
| 28 | FundingRate | Market data | SQL, TSDB | symbol_id | Append-only |
| 29 | OpenInterest | Market data | TSDB | symbol_id | Append-only |
| 30 | BorrowBalance | Lending | MEM, projected to SQL | account_id | Mutable |
| 31 | BorrowEvent | Lending | LOG, then SQL or COL | account_id | Append-only |
| 32 | RateIndex | Lending | SQL | asset_id | Append-only |
| 33 | LendingPool | Lending | SQL plus pool service | asset_id | Mutable |
| 34 | Position | Derivatives | MEM, projected to SQL | account_id | Mutable |
| 35 | PositionEvent | Derivatives | LOG, then SQL or COL | account_id | Append-only |
| 36 | AccountRiskSnapshot | Risk | Scanner MEM, REDIS | account_id | Derived, ephemeral |
| 37 | LiquidationCase | Risk | SQL plus LOG | account_id | State machine |
| 38 | AdlRun, AdlFill | Risk | SQL, OBJ evidence | symbol_id | Append-only |
| 39 | InsuranceFundMovement | Risk | SQL (ledger-linked) | asset_id | Append-only |
| 40 | ClearingLeg | Clearing | Leg stream, SQL | account shard | Idempotent state |
| 41 | SettlementRun | Clearing | SQL | run_id | State machine |
| 42 | DepositAddress | Wallet | Wallet DB | user_id | Mostly immutable |
| 43 | Deposit | Wallet | Wallet DB | user_id | State machine |
| 44 | Withdrawal | Wallet | Wallet DB | user_id | State machine |
| 45 | CustodyWallet | Wallet | Custody DB | wallet_id | Config mutable |
| 46 | CustodySnapshot, SolvencyReport | Wallet | SQL or COL | asset_id | Append-only |
| 47 | EventEnvelope | Platform | LOG | shard key | Append-only |
| 48 | ProjectorOffset | Platform | SQL | shard_id | Mutable |
| 49 | DedupeKey | Platform | SQL | key | Append-only, TTL optional |
| 50 | ShardCheckpoint | Platform | OBJ plus SQL index | shard_id | Append-only |
| 51 | ReconciliationBreak | Platform | SQL | check scope | State machine |
| 52 | AdminAuditLog | Platform | SQL (WORM) | actor, time | Append-only |
| 53 | ManualAdjustment | Platform | SQL | account_id | Append-only |

### Relationship overview

```
User 1──N Account 1──N Balance            (per asset and bucket)
 │            ├──N Position                (derivatives)
 │            ├──N BorrowBalance           (margin)
 │            └──N Order 1──N OrderEvent
 ├── KycProfile, ApiKey, WhitelistAddress, UserFeeState
 └── Deposit / Withdrawal / DepositAddress  (via account and asset network)

Trade ──2 ClearingLeg (buyer, seller) ──► LedgerTx 1──N LedgerEntry ──► Balance
Position / BorrowBalance / Order changes ──► LedgerTx (value effects only)
Instrument ── RiskBracket, FundingRate, MarkIndexPrice, OpenInterest, Kline, Ticker24h
Asset ── AssetNetwork, CollateralRule, LendingPool, RateIndex
LiquidationCase ──► AdlRun ──► AdlFill; InsuranceFundMovement ──► LedgerTx
```

---

## 1. Identity and access

### 1.1 User

Purpose: the person or institution that owns accounts. Sub-accounts are users linked to a parent.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `user_id` | u64 | Unique user id (PK) | Routing key, joins, API auth |
| `parent_user_id` | u64? | Parent master user for sub-accounts, null otherwise | Sub-account hierarchy, aggregated limits |
| `user_type` | enum | individual, institution, sub_account, market_maker | Product eligibility, fee programs |
| `status` | enum | active, frozen, closed | Login and trading gates, closure workflow |
| `kyc_level` | u8 | Verified tier, 0 means none | Withdrawal, product and leverage limits |
| `vip_tier` | u8 | Current fee tier snapshot | Fee display, limits, support priority |
| `country_code` | char(2) | Country of residence (ISO-3166) | Jurisdiction rules, product restrictions |
| `risk_flags` | bitmask | no_withdraw, no_trade, reduce_only, no_borrow | Risk and compliance holds, copied into account status |
| `two_factor_enabled` | bool | Whether 2FA is active | Gate withdrawals and API permissions |
| `email_enc` | bytes | Encrypted login email (PII) | Login, notifications |
| `registered_at` | ts | Registration time | Cohorts, abuse analysis |
| `last_login_at` | ts? | Most recent login | Dormancy, security alerts |

### 1.2 KycProfile

Purpose: identity verification record kept in a restricted store.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `kyc_id` | u64 | Unique record id | Audit trail |
| `user_id` | u64 | Owner, ref(User) | Lookup by user |
| `level` | u8 | Tier granted | Drives limits |
| `status` | enum | pending, approved, rejected, expired, under_review | Onboarding flow, re-verification |
| `legal_name_enc` | bytes | Verified name (PII) | Sanctions screening, name match on withdrawals |
| `date_of_birth_enc` | bytes | Birth date (PII) | Age eligibility |
| `nationality` | char(2) | Nationality | Sanctions and restricted-region rules |
| `document_type` | enum | passport, id_card, driver_license, business_registration | Verification audit |
| `document_ref` | text | Pointer to the document in OBJ | Reviews without copying documents |
| `provider_ref` | text | Id at the verification vendor | Reconcile with vendor |
| `aml_risk_rating` | enum | low, medium, high | Monitoring intensity, limits |
| `pep_flag` | bool | Politically exposed person | Enhanced due diligence |
| `reviewed_at` | ts? | Last review time | Compliance SLAs |
| `expires_at` | ts? | Verification expiry | Trigger re-verification |

### 1.3 ApiKey

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `key_id` | u64 | Key id (PK) | Management, revocation |
| `user_id` | u64 | Owner | Authorization scope |
| `api_key` | text | Public key string | Request identification |
| `secret_ref` | text | Reference to the stored secret or hash | Signature verification, never plaintext |
| `permissions` | bitmask | read, spot_trade, margin, futures, withdraw, transfer | Per-request authorization |
| `ip_whitelist` | text[] | Allowed source IPs | Restrict abuse and theft |
| `account_scope` | u64[]? | Accounts the key may touch, null means all | Least-privilege keys |
| `rate_limit_tier` | u8 | Rate limit class | Gateway throttling |
| `status` | enum | active, disabled, expired, revoked | Gateway checks |
| `created_at` | ts | Creation time | Audit |
| `expires_at` | ts? | Expiry | Force rotation |
| `last_used_at` | ts? | Last successful request | Detect stale or leaked keys |

### 1.4 WhitelistAddress

Purpose: the user's approved withdrawal destinations.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `whitelist_id` | u64 | Id (PK) | Management |
| `user_id` | u64 | Owner | Per-user lookup |
| `network_id` | i32 | Target network, ref(AssetNetwork) | Validate address format |
| `asset_id` | i32? | Restrict to one asset, null means all on the network | Narrow permissions |
| `address` | text | Destination address | Withdrawal destination check |
| `memo_tag` | text? | Memo or tag where the network needs one | Prevent mis-credits |
| `label` | text | User-chosen name | UI |
| `status` | enum | pending, active, disabled | Gate withdrawals |
| `cooldown_until` | ts? | Newly added addresses stay locked until then | Limits account-takeover damage |
| `created_at` | ts | Creation time | Audit |

---

## 2. Reference data

All reference tables are versioned and replicated to the services that need them. Changes take effect at a log sequence number.

### 2.1 Asset

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `asset_id` | i32 | Asset id (PK) | Key in balances, ledger, positions |
| `symbol` | text | Ticker such as BTC, USDT, USD | Display, API |
| `name` | text | Full name | UI |
| `kind` | enum | crypto, stablecoin, fiat | Different rails, risk treatment |
| `decimals` | i16 | Digits of the smallest unit (BTC 8, USDT 6, USD 2) | Convert `Amount` for display |
| `status` | enum | active, withdraw_only, deposit_only, delisted | Lifecycle, delisting |
| `version` | u64 | Parameter version | Deterministic replay |

### 2.2 AssetNetwork

Purpose: how an asset moves on and off the exchange per blockchain or rail.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `network_id` | i32 | Id (PK) | Reference from wallet entities |
| `asset_id` | i32 | Asset, ref(Asset) | Join |
| `chain` | text | Chain or rail name (Ethereum, Tron, SWIFT) | Routing to nodes or bank rails |
| `contract_address` | text? | Token contract address | Deposit detection |
| `deposit_enabled` | bool | Accepts deposits | Maintenance windows |
| `withdraw_enabled` | bool | Accepts withdrawals | Maintenance, incident response |
| `deposit_confirmations` | i32 | Confirmations before crediting | Reorg safety |
| `withdraw_confirmations` | i32 | Confirmations before completion | Completion status |
| `min_withdraw` | Amount | Minimum withdrawal | Reject dust |
| `withdraw_fee` | Amount | Flat network fee charged | Fee calculation |
| `memo_required` | bool | Network needs memo or tag | Address validation |
| `address_pattern` | text | Address format validation rule | Reject malformed addresses |

### 2.3 Instrument

Purpose: a tradable market (spot pair, perpetual or dated future).

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market id (PK) | Shard key of matching, market data |
| `name` | text | Symbol name such as BTCUSDT | API, display |
| `kind` | enum | spot, perp_linear, perp_inverse, dated_future | Selects reservation and margin model |
| `base_asset_id` | i32 | Base asset | Settlement of spot legs |
| `quote_asset_id` | i32 | Quote asset | Pricing, spot legs |
| `margin_asset_id` | i32? | Collateral asset for derivatives (quote for linear, base for inverse) | Margin and PnL currency |
| `status` | enum | pre_trading, trading, halted, settling, delisted | Trading gates |
| `tick_size` | Price | Minimum price increment | Validate order price |
| `lot_size` | Qty | Minimum quantity increment | Validate order quantity |
| `min_qty` / `max_qty` | Qty | Order size bounds | Pre-trade validation |
| `min_notional` | Amount | Minimum order value | Reject dust orders |
| `price_band_bps` | i32 | Maximum deviation from reference price | Fat-finger protection |
| `contract_size` | Amount? | Value of one contract (inverse and some linear) | Notional and PnL math |
| `max_leverage` | i32 | Product leverage cap | Leverage checks, bracket upper bound |
| `margin_trading_enabled` | bool | Spot margin allowed for the pair | Margin order routing |
| `funding_interval_sec` | i32? | Funding period (perps) | Funding scheduler |
| `expiry_ts` | ts? | Expiry (dated futures) | Delivery settlement |
| `listing_ts` | ts | Go-live time | Pre-trading to trading switch |
| `version` | u64 | Parameter version | Deterministic replay |

### 2.4 RiskBracket

Purpose: tiered leverage and maintenance margin by notional.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Instrument | Join |
| `bracket_no` | i16 | Tier number | Ordering |
| `notional_floor` | Amount | Lower bound of the tier | Select tier for a position |
| `notional_cap` | Amount | Upper bound | Select tier |
| `max_leverage` | i32 | Highest leverage in the tier | Pre-trade leverage check |
| `maintenance_rate_bps` | i32 | Maintenance margin rate | Liquidation trigger |
| `maintenance_amount` | Amount | Offset that keeps tiers continuous | Exact maintenance margin |
| `version` | u64 | Version | Replay |

### 2.5 FeeSchedule

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `schedule_id` | i32 | Row id | Management |
| `product` | enum | spot, margin, perp_linear, perp_inverse, dated_future | Pick schedule per instrument |
| `tier` | u8 | VIP tier | Match with `UserFeeState.tier` |
| `min_volume_30d` | Amount | Trailing volume needed | Tier assignment |
| `min_platform_token_balance` | Amount | Platform-token holding needed | Tier assignment |
| `maker_rate_bps` | i32 | Maker fee, negative means rebate | Fee computation, reservation |
| `taker_rate_bps` | i32 | Taker fee | Fee computation, worst-case reservation |
| `platform_token_discount_bps` | i32 | Discount when paying in platform token | Fee asset choice |
| `fee_asset_policy` | enum | received, quote, settle, platform_token | Which asset the fee is charged in |
| `effective_from_seq` | seq | Log sequence at which this row applies | Deterministic fee changes |
| `version` | u64 | Version | Replay |

### 2.6 UserFeeState

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `user_id` | u64 | User | Key |
| `tier` | u8 | Assigned tier | Fee lookup on every fill |
| `volume_30d` | Amount | Trailing volume used for the tier | Explain tier, drive recalculation |
| `platform_token_balance` | Amount | Holding snapshot used for the tier | Tier rules |
| `effective_from_seq` | seq | When this tier applies | Determinism |
| `updated_at` | ts | Last batch update | Audit |

### 2.7 CollateralRule

Purpose: how an asset counts as collateral in cross or portfolio margin.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `asset_id` | i32 | Asset | Key |
| `margin_scope` | enum | cross, portfolio | Scope of the rule |
| `collateral_ratio_bps` | i32 | Haircut factor (10000 = full value) | Equity calculation |
| `max_collateral_amount` | Amount | Cap per account | Limit concentration |
| `price_source` | enum | index, mark, composite | Valuation source |
| `status` | enum | active, reduce_only, disabled | Phase out risky collateral |
| `version` | u64 | Version | Replay |

---

## 3. Accounts and balances

### 3.1 Account

Purpose: one wallet type per user. Different trading products are different accounts.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `account_id` | u64 | Account id (PK) | Shard key, ledger key |
| `user_id` | u64? | Owner, null for system accounts | Ownership, per-user queries |
| `kind` | enum | spot, funding, cross_margin, isolated_margin, usdm_futures, coinm_futures, earn, system | Product routing, risk model |
| `isolated_symbol_id` | i32? | Pair for isolated margin accounts | Scope liquidation to one pair |
| `system_kind` | enum? | fee_revenue, insurance_fund, hot_wallet, cold_wallet, user_liability, clearing, lending_pool | Ledger counterparty roles |
| `margin_mode` | enum | cross, isolated, portfolio | Risk aggregation scope |
| `position_mode` | enum | one_way, hedge | Position side handling |
| `status` | enum | active, reduce_only, liquidating, frozen | Block new risk, liquidation guard |
| `logical_shard` | i16 | Logical shard from hash of account_id | Routing |
| `created_at` | ts | Creation time | Audit |
| `closed_at` | ts? | Closure time | Lifecycle |

### 3.2 Balance

Purpose: current balance per bucket. A projection of the ledger. Hot-path copy lives in shard memory.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `account_id` | u64 | Account | Key |
| `asset_id` | i32 | Asset | Key |
| `bucket` | enum | available, frozen, margin, borrowed, interest, receivable | Separates spendable, locked, debt |
| `stripe` | i16 | Stripe number for hot system accounts, 0 for users | Avoid write contention |
| `balance` | Amount | Current signed balance (debt buckets are negative) | Balance checks, statements |
| `row_version` | u64 | Version after the last change | Gap detection, idempotent apply |
| `last_tx_id` | u64? | Last ledger tx applied | Trace and repair |
| `updated_at` | ts | Last change | Monitoring |

Derived: spendable = `available`; total = available + frozen; net equity = sum over buckets.

### 3.3 InternalTransfer

Purpose: movement between a user's own accounts, run as a saga across shards.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `transfer_id` | u64 | Id and idempotency key | Dedupe, tracing |
| `user_id` | u64 | Owner | Authorization |
| `from_account_id` | u64 | Source account | Debit leg routing |
| `to_account_id` | u64 | Target account | Credit leg routing |
| `asset_id` | i32 | Asset | Amount currency |
| `amount` | Amount | Quantity moved | Debit and credit |
| `status` | enum | requested, debited, credited, failed, reversed | Saga progress and recovery |
| `initiated_by` | enum | user, api, system, liquidation | Audit, auto-transfers |
| `debit_tx_id` | u64? | Ledger tx of the debit | Trace |
| `credit_tx_id` | u64? | Ledger tx of the credit | Trace |
| `failure_reason` | text? | Why a leg failed | Support |
| `created_at` / `completed_at` | ts | Lifecycle times | SLA, stuck-transfer alerts |

---

## 4. Ledger

The ledger is the source of truth for value. Append-only. Every transaction sums to zero per asset (system accounts included). Balances are projections of it.

### 4.1 LedgerTx

Purpose: transaction header grouping balanced entries.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `posted_date` | date | Partition date derived from event time | Partition pruning, deterministic replay |
| `tx_id` | u64 | Id minted by the shard from shard_id, shard_seq, tx_seq | Idempotent projection |
| `kind` | enum | trade, fee, deposit, withdraw, transfer, funding, liquidation, borrow, repay, interest, adjustment, netting, reversal | Reporting by type |
| `shard_id` | i16 | Shard that produced it | Replay, offsets |
| `shard_seq` | seq | Position in the shard's input log | Exactly-once, gap checks |
| `tx_seq` | i16 | Index when one event yields several txs | Unique key |
| `event_time` | ts | Event time from the log | Statements, ordering |
| `ref_type` | text? | trade, borrow, funding, withdrawal, liquidation, transfer | Link back to the business record |
| `ref_id` | text? | Id of that record (trade_id, tx hash and log index) | Lookup by business id |
| `reverses_tx_id` | u64? | Transaction this one reverses | Corrections without edits |
| `meta` | jsonb | Reason codes, approver, fee tier used | Audit, support |
| `recorded_at` | ts | When the projector wrote it | Projection lag monitoring |

### 4.2 LedgerEntry

Purpose: one signed line of a transaction.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `posted_date` | date | Same as the parent transaction | Partition key |
| `tx_id` | u64 | Parent transaction | Join, balance check |
| `line_no` | i16 | 0-based line number | Unique key, ordering |
| `account_id` | u64 | Account affected | Statements, balance rebuild |
| `asset_id` | i32 | Asset | Per-asset zero-sum |
| `bucket` | enum | available, frozen, margin, borrowed, interest, receivable | Which balance bucket moved |
| `stripe` | i16 | Stripe for hot accounts | Contention control |
| `delta` | Amount | Signed change, never zero | The posting |
| `balance_after` | Amount | Balance of that row after the line | Audit, point-in-time balance |
| `row_version` | u64 | Balance row version after the line | Detect missing lines |

### 4.3 BalanceSnapshot

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `snapshot_date` | date | End-of-day boundary | Partition key |
| `account_id` | u64 | Account | Historical balances |
| `asset_id` | i32 | Asset | Per-asset totals |
| `bucket` | enum | Bucket | Break down liabilities |
| `balance` | Amount | Balance at the boundary (stripes summed) | Statements, proof of reserves, drift checks |

---

## 5. Orders and trading

### 5.1 Order

Purpose: lifecycle state of an order. Live orders sit in shard memory with their reservation. Terminal orders are written to history and dropped from memory.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `order_id` | u64 | Exchange order id, embeds the shard | Routing, lookup |
| `client_order_id` | text | Client-supplied id | Idempotent retries, client reconciliation |
| `account_id` | u64 | Owner account | Shard key |
| `symbol_id` | i32 | Market | Routing to matcher |
| `side` | enum | buy, sell | Matching |
| `order_type` | enum | limit, market, stop_limit, stop_market, post_only | Matching rules |
| `tif` | enum | gtc, ioc, fok, gtd | Lifetime rules |
| `price` | Price? | Limit price, null for market | Matching, reservation |
| `qty` | Qty | Ordered base quantity | Fill tracking |
| `quote_qty` | Amount? | Quote amount for market buys by value | Reservation |
| `filled_qty` | Qty | Cumulative filled quantity | Status, remaining size |
| `filled_quote` | Amount | Cumulative quote value | Average price |
| `status` | enum | new, partially_filled, filled, canceled, rejected, expired | State machine |
| `reduce_only` | bool | May only reduce a position | Perp validation |
| `position_side` | enum | both, long, short | Hedge mode routing |
| `reserved_asset_id` | i32? | Asset locked for the order (spot, margin) | Release on cancel |
| `reserved_remaining` | Amount | Reservation not yet consumed | Release and consistency checks |
| `fee_rate_used_bps` | i32 | Worst-case fee rate used at reservation | Correct release |
| `stp_mode` | enum | none, cancel_taker, cancel_maker, cancel_both | Self-trade prevention |
| `source` | enum | api, web, mobile, liquidation, trigger, system | Fees, analytics, privileged paths |
| `expire_at` | ts? | Expiry for gtd orders | Timer events |
| `created_at` / `updated_at` | ts | Lifecycle times | History, latency analysis |
| `version` | u64 | Order version | Idempotent apply |

### 5.2 OrderEvent

Purpose: append-only lifecycle trail of an order.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `event_id` | u64 | Unique event id | Dedupe |
| `order_id` | u64 | Order | Rebuild order history |
| `account_id` | u64 | Account | Per-account queries |
| `shard_seq` | seq | Position in the shard log | Ordering, replay |
| `event_type` | enum | accepted, rested, partial_fill, filled, canceled, rejected, expired, amended | Execution reports |
| `qty` | Qty | Quantity affected by the event | Fill detail |
| `price` | Price? | Price of the event | Fill detail |
| `remaining_qty` | Qty | Quantity left after the event | Status |
| `trade_id` | u64? | Trade that caused the event | Link to fills |
| `reason_code` | text? | Reject or cancel reason | Support, reject analytics |
| `ts` | ts | Event time | Ordering, surveillance |

### 5.3 ConditionalOrder

Purpose: stop-loss, take-profit and similar orders held until a trigger fires, then submitted as ordinary orders.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `trigger_order_id` | u64 | Id | Management |
| `account_id` | u64 | Owner | Shard key |
| `symbol_id` | i32 | Market | Subscribe to price |
| `trigger_type` | enum | stop, take_profit, trailing_stop, oco | Trigger logic |
| `trigger_price` | Price | Price that fires the order | Price watcher |
| `trigger_price_type` | enum | last, mark, index | Manipulation resistance |
| `callback_rate_bps` | i32? | Trailing distance | Trailing stop |
| `order_template` | jsonb | Side, type, price, qty, reduce_only for the child order | Build the order on trigger |
| `reserve_policy` | enum | at_placement, at_trigger | Funds locked early or late |
| `status` | enum | armed, triggered, canceled, expired, failed | State machine |
| `triggered_order_id` | u64? | Order created on trigger | Traceability |
| `created_at` / `triggered_at` | ts | Lifecycle times | Audit |

### 5.4 BookOrder (matching engine, in memory)

Purpose: an order resting in the book. Never persisted outside the matcher log and snapshots.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `order_id` | u64 | Order id | Cancel, fill reporting |
| `account_id` | u64 | Owner | Self-trade prevention, routing of legs |
| `side` | enum | buy, sell | Book side |
| `price` | Price | Limit price | Price level |
| `remaining_qty` | Qty | Unfilled quantity | Matching |
| `display_qty` | Qty? | Visible size for iceberg orders | Depth publication |
| `priority_seq` | seq | Time priority within the level | Price-time matching |
| `flags` | bitmask | post_only, reduce_only, liquidation | Matching rules |

### 5.5 Trade

Purpose: one match between a maker and a taker. The public projection drops account and order ids.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `trade_id` | u64 | Trade id, unique per symbol | Dedupe, clearing legs |
| `symbol_id` | i32 | Market | Partition key |
| `match_seq` | seq | Matcher sequence number | Ordering, gap detection |
| `price` | Price | Execution price | Tape, klines, PnL |
| `qty` | Qty | Executed base quantity | Tape, volume |
| `quote_qty` | Amount | Price times quantity | Volume in quote |
| `taker_side` | enum | buy, sell | Aggressor side, taker-buy volume |
| `maker_order_id` / `taker_order_id` | u64 | Orders involved (private) | Clearing, audit |
| `maker_account_id` / `taker_account_id` | u64 | Accounts involved (private) | Clearing legs, surveillance |
| `kind` | enum | normal, liquidation, adl, takeover | Fees, public liquidation feed |
| `ts` | ts | Match time | Candles, history |

---

## 6. Order book and market data

### 6.1 DepthSnapshot

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market | Key |
| `last_seq` | seq | Match sequence the snapshot reflects | Sync diffs with snapshot |
| `bids` | list of (Price, Qty) | Bid levels, best first | Order book display |
| `asks` | list of (Price, Qty) | Ask levels, best first | Order book display |
| `levels` | i16 | Depth cut (20, 100, 1000) | Variants per consumer |
| `ts` | ts | Snapshot time | Freshness |

### 6.2 DepthDelta

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market | Topic key |
| `first_seq` / `last_seq` | seq | Range of events folded in | Gap detection |
| `bid_updates` / `ask_updates` | list of (Price, Qty) | New quantity per level, zero removes it | Incremental book maintenance |
| `ts` | ts | Publish time | Latency monitoring |

### 6.3 BestBidAsk

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market | Key |
| `bid_price` / `bid_qty` | Price / Qty | Best bid | Quotes, spread |
| `ask_price` / `ask_qty` | Price / Qty | Best ask | Quotes, spread |
| `update_seq` | seq | Sequence of the last change | Ordering |
| `ts` | ts | Update time | Freshness |

### 6.4 Kline

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market | Key |
| `series` | enum | last, mark, index, premium | Price series type |
| `interval` | enum | 1s, 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 6h, 8h, 12h, 1d, 3d, 1w, 1M | Chart interval |
| `open_time` | ts | Candle start, aligned to the interval | Key, chart x-axis |
| `close_time` | ts | Candle end | Closing logic |
| `open` / `high` / `low` / `close` | Price | OHLC prices | Charts, indicators |
| `volume` | Qty | Base volume | Liquidity analysis |
| `quote_volume` | Amount | Quote volume | Turnover |
| `trade_count` | i64 | Number of trades | Activity |
| `taker_buy_volume` | Qty | Base volume of taker buys | Order-flow indicators |
| `taker_buy_quote_volume` | Amount | Quote volume of taker buys | Order-flow indicators |
| `first_trade_id` / `last_trade_id` | u64 | Trade id range | Reconcile against the tape |
| `is_closed` | bool | Candle finalized | Cache semantics, immutability |

### 6.5 Ticker24h

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market | Key |
| `open_price` / `high_price` / `low_price` / `last_price` | Price | Rolling 24h prices | Market lists |
| `volume` / `quote_volume` | Qty / Amount | Rolling 24h volume | Rankings |
| `trade_count` | i64 | Trades in the window | Activity |
| `window_start` | ts | Start of the rolling window | Correctness |
| `last_seq` | seq | Sequence reflected | Freshness |
| `ts` | ts | Publish time | Cache age |

Derived: price change and percentage are computed from `open_price` and `last_price`.

### 6.6 MarkIndexPrice

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market | Key |
| `ts` | ts | Tick time | Series key |
| `index_price` | Price | Composite of external venues | Mark price input, liquidation pricing |
| `mark_price` | Price | Fair price for PnL and liquidation | Risk, margin, display |
| `price_seq` | seq | Version of the tick | Staleness checks in risk |
| `sources` | jsonb | Venues and weights used | Audit, outlier investigation |

### 6.7 FundingRate

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Perpetual market | Key |
| `funding_ts` | ts | Settlement time | Key, scheduler |
| `rate` | Rate | Funding rate, positive means longs pay shorts | Payment calculation |
| `mark_price` | Price | Mark price at settlement | Notional for payment |
| `index_price` | Price | Index at settlement | Premium calculation |
| `premium_index` | Rate | Average premium component | Explain the rate |
| `interest_rate` | Rate | Interest component | Explain the rate |
| `cumulative_index` | Index | Running funding index F | Lazy funding realization |
| `interval_sec` | i32 | Funding interval | Display, scaling |
| `barrier_seq` | seq | Position of the settlement marker in the symbol stream | Consistent boundary across shards |

### 6.8 OpenInterest

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `symbol_id` | i32 | Market | Key |
| `ts` | ts | Sample time | Series key |
| `long_qty` / `short_qty` | Qty | Total long and short size | Balance check (must match), ADL ranking |
| `notional` | Amount | Open interest value | Exposure limits, market stats |

---

## 7. Margin lending (loan book)

Debt is tracked in its own book. Value movements also appear in the ledger as paired entries (borrower liability against pool receivable).

### 7.1 BorrowBalance

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `account_id` | u64 | Margin account that owes | Shard key, margin-level scope |
| `asset_id` | i32 | Asset the debt is denominated in | A short sale creates debt in the base asset |
| `principal` | Amount | Borrowed and not yet repaid | Borrow limits, display |
| `interest_accrued` | Amount | Interest already realized into the row | Ledger interest bucket, repay order |
| `index_snapshot` | Index | Rate index at the last touch | Denominator in the debt formula |
| `last_accrual_ts` | ts | Time of the last touch | Audit, stale rows |
| `version` | u64 | Row version | Idempotent apply |

Derived: debt now = (principal + interest_accrued) x index_now / index_snapshot.

### 7.2 BorrowEvent

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `borrow_id` | u64 | Id of the operation | Link to ledger, disputes |
| `account_id` | u64 | Account | Rebuild one balance |
| `asset_id` | i32 | Asset | Rebuild one balance |
| `kind` | enum | borrow, repay, interest, liq_repay, write_off | Statements, accounting by type |
| `amount` | Amount | Size of the operation | Replay, audit |
| `rate_at_time` | Rate | Hourly rate in force | User disclosure, disputes |
| `index_at_event` | Index | Rate index at the event | Recompute balance from events |
| `ledger_tx_id` | u64 | Ledger tx that moved the money | Cross-reference |
| `idempotency_key` | text | Retry key | Exactly-once effect |
| `ts` | ts | Event time | Ordering, reports |

### 7.3 RateIndex

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `asset_id` | i32 | Asset | Key |
| `ts` | ts | Hour bucket | Historical lookup |
| `hourly_rate` | Rate | Rate charged for that hour | Display, index update |
| `cumulative_index` | Index | Running product of (1 + rate) | Core of the debt formula |
| `utilization` | bps | Borrowed divided by supplied at the time | Rate model, explanation |

### 7.4 LendingPool

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `asset_id` | i32 | Pooled asset | Key |
| `supplied` | Amount | Total available to lend | Liquidity, utilization denominator |
| `borrowed` | Amount | Total outstanding loans | Utilization, reconcile with borrower sum |
| `reserve` | Amount | Interest retained by the exchange | First loss buffer |
| `reserve_factor_bps` | i32 | Share of interest kept | Revenue split |
| `total_borrow_cap` | Amount | Pool-wide borrow limit | Pre-borrow checks |
| `per_user_cap` | Amount | Default per-user limit | Pre-borrow checks |
| `tier_caps` | jsonb | Limits per VIP tier | Tier-based limits |
| `rate_model` | jsonb | Base rate, slopes, kink | Compute the hourly rate |
| `status` | enum | active, repay_only, disabled | Pause borrowing in stress |

---

## 8. Derivatives (position book)

### 8.1 Position

Purpose: current exposure of an account in one contract. Stores terms and exposure only. PnL, margin and liquidation price are derived on demand.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `account_id` | u64 | Owning futures account | Shard key |
| `symbol_id` | i32 | Contract | Join to brackets, marks, funding |
| `position_side` | enum | both (one-way), long, short (hedge) | Independent hedge legs |
| `qty` | Qty | Signed size, positive long, negative short | Notional, PnL, reduce-only checks |
| `entry_price` | Price | Volume-weighted average entry | Unrealized PnL, bankruptcy price |
| `leverage` | i32 | User-chosen leverage for the symbol | Initial margin, capped by bracket |
| `margin_mode` | enum | cross, isolated | Which margin pool backs the position |
| `isolated_margin` | Amount? | Margin posted to this position (isolated only) | Isolated liquidation price, add or remove margin |
| `cum_realized_pnl` | Amount | Realized PnL since opening | Display, reports |
| `cum_funding` | Amount | Funding paid or received since opening | Break-even price, statements |
| `funding_snapshot` | Index | Funding index at the last touch (lazy funding) | Realize funding as qty x (F_now minus snapshot) |
| `last_funding_ts` | ts | Last funding interval applied | Prevent double charging on replay |
| `opened_at` / `updated_at` | ts | Lifecycle times | Position age, analytics |
| `version` | u64 | Row version | Idempotent apply |

### 8.2 PositionEvent

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `event_id` | u64 | Event id | Dedupe |
| `account_id` | u64 | Account | Rebuild one position |
| `symbol_id` | i32 | Contract | Rebuild one position |
| `position_side` | enum | both, long, short | Which leg |
| `kind` | enum | open, increase, reduce, close, funding, liquidate, adl, margin_adjust | Separate trades from forced closes |
| `qty_delta` | Qty | Signed size change | Replay |
| `price` | Price | Execution price (mark for funding) | PnL audit |
| `realized_pnl` | Amount | PnL realized by this event | Statements, ledger posting |
| `fee` | Amount | Fee charged | Fee reporting |
| `trade_id` | u64? | Match that caused it | Link to clearing |
| `ledger_tx_id` | u64? | Ledger tx produced | Cross-reference |
| `ts` | ts | Event time | Ordering |

---

## 9. Risk and liquidation

### 9.1 AccountRiskSnapshot (derived)

Purpose: the risk scanner's view of an account at a price version. Recomputable, never authoritative.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `account_id` | u64 | Account | Key |
| `as_of_seq` | seq | State sequence used | Staleness checks |
| `price_seq` | seq | Price version used | Reproducibility |
| `wallet_balance` | Amount | Collateral value after haircuts | Equity base |
| `unrealized_pnl` | Amount | Sum over positions | Margin balance |
| `margin_balance` | Amount | Wallet balance plus unrealized PnL | Equity |
| `position_im` | Amount | Initial margin of positions | Available balance |
| `open_order_im` | Amount | Margin reserved for open orders | Available balance |
| `maintenance_margin` | Amount | Sum of maintenance margins | Liquidation trigger |
| `available_balance` | Amount | Margin balance minus IM and order IM | New-order capacity |
| `margin_ratio_bps` | i64? | Maintenance margin over margin balance | Margin call and liquidation bands |
| `margin_level` | Rate? | Asset value over debt (spot margin) | Spot margin bands |
| `band` | enum | healthy, margin_call, liquidatable | Alerts, triggers |

### 9.2 LiquidationCase

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `liquidation_id` | u64 | Case id, one active per account | Idempotent triggers |
| `account_id` | u64 | Account | Shard routing |
| `scope` | enum | cross, isolated, spot_margin | Blast radius |
| `status` | enum | triggered, cancelling, liquidating, backstop, adl, completed, aborted | Escalation ladder state |
| `trigger_ts` | ts | Time of trigger | SLA, review |
| `trigger_margin_ratio_bps` | i64 | Ratio that fired the case | Post-mortems |
| `trigger_price_seq` | seq | Price version at trigger | Reproduce decision |
| `equity_at_trigger` | Amount | Equity when triggered | Loss analysis |
| `orders_canceled` | i32 | Orders canceled in rung 1 | Audit |
| `positions_closed` | jsonb | Per position: size, price, fill detail | Audit, user statements |
| `liquidation_fee` | Amount | Fee charged | Revenue |
| `surplus_to_fund` | Amount | Margin left over after the close | Insurance fund inflow |
| `shortfall_covered` | Amount | Loss covered by the fund | Bad-debt accounting |
| `adl_required` | bool | Fund could not cover the loss | Trigger ADL |
| `completed_ts` | ts? | Completion time | Duration metrics |

### 9.3 AdlRun

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `adl_id` | u64 | Run id | Idempotency |
| `liquidation_id` | u64 | Parent case | Trace |
| `symbol_id` | i32 | Contract | Candidate scope |
| `bankrupt_side` | enum | long, short | Which side to match against |
| `bankrupt_qty` | Qty | Size to be covered | Loop bound |
| `execution_price` | Price | Bankruptcy price used | Fill price |
| `trigger_seq` | seq | Sequence at which ranking was frozen | Determinism |
| `ranking_ref` | text | Pointer to the stored ranking snapshot (OBJ) | Audit, dispute handling |
| `shortfall_amount` | Amount | Loss to cover | Justify ADL |
| `fund_capacity` | Amount | Insurance fund capacity at trigger | Justify ADL |
| `status` | enum | running, completed, partial | Progress |
| `created_at` | ts | Start time | Reports |

### 9.4 AdlFill

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `adl_id` | u64 | Parent run | Join |
| `rank` | i32 | Position in the ranking | Fairness audit |
| `account_id` | u64 | Account deleveraged | Notification, statements |
| `score` | Rate | Ranking score used | Explain selection |
| `qty_closed` | Qty | Quantity closed | Reduce position |
| `price` | Price | Execution price | Realized PnL |
| `realized_pnl` | Amount | PnL realized by the account | Statements |
| `leg_id` | text | Clearing leg key | Trace to ledger |

### 9.5 InsuranceFundMovement

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `movement_id` | u64 | Id | Dedupe |
| `fund_account_id` | u64 | Fund system account | Which fund |
| `asset_id` | i32 | Asset | Per-asset fund balance |
| `kind` | enum | liquidation_surplus, fee_inflow, bad_debt_cover, seed, top_up, withdrawal | Source and use of funds |
| `amount` | Amount | Signed amount | Fund balance |
| `liquidation_id` | u64? | Related case | Trace |
| `ledger_tx_id` | u64 | Ledger transaction | Cross-reference |
| `balance_after` | Amount | Fund balance after | ADL threshold, reporting |
| `ts` | ts | Time | History |

---

## 10. Clearing and settlement

### 10.1 ClearingLeg

Purpose: the per-account half of a trade (or of a liquidation, takeover or ADL pair). Applied unconditionally and idempotently.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `trade_id` | u64 | Trade | Part of the key |
| `side` | enum | buy, sell | Part of the key (trade_id, side) |
| `account_id` | u64 | Account that applies the leg | Routing to shard |
| `order_id` | u64 | Order that was filled | Update order state |
| `symbol_id` | i32 | Market | Position and book updates |
| `price` | Price | Execution price | Position, PnL, spot postings |
| `qty` | Qty | Executed quantity | Position, spot postings |
| `role` | enum | maker, taker | Fee rate |
| `fee_asset_id` | i32 | Asset the fee is charged in | Fee posting |
| `fee_amount` | Amount | Fee charged | Fee posting, revenue |
| `fee_rate_bps` | i32 | Rate used (signed, negative is rebate) | Audit |
| `kind` | enum | trade, liquidation, adl, takeover | Special handling |
| `match_seq` | seq | Matcher sequence | Ordering within the symbol |
| `status` | enum | pending, applied | Leg completeness checks |
| `applied_shard_seq` | seq? | Shard log position when applied | Trace |
| `ledger_tx_id` | u64? | Resulting ledger transaction | Cross-reference |

### 10.2 SettlementRun

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `run_id` | text | Run id and idempotency key | Prevent double runs |
| `kind` | enum | funding, expiry, netting, rebate, fee_tier, eod | Job type |
| `symbol_id` | i32? | Market, if symbol-scoped | Scope |
| `scheduled_ts` | ts | Planned time | Scheduling |
| `barrier_seq` | seq? | Marker position in the symbol stream | Consistent boundary |
| `params` | jsonb | Rate, settlement price, batch parameters | Reproduce results |
| `expected_accounts` | i64 | Accounts that should be processed | Completeness |
| `applied_accounts` | i64 | Accounts processed | Completeness |
| `sum_check` | Amount | Sum of payments (should be zero) | Zero-sum verification |
| `status` | enum | scheduled, running, completed, failed | Progress |
| `started_at` / `completed_at` | ts | Run times | SLAs |
| `error` | text? | Failure detail | Incident response |

---

## 11. Wallet and custody

### 11.1 DepositAddress

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `address_id` | u64 | Id | Management |
| `user_id` | u64 | Owner | Attribute deposits |
| `target_account_id` | u64 | Account credited by deposits (usually funding) | Crediting |
| `network_id` | i32 | Network | Address format, scanning |
| `address` | text | Deposit address | Chain watcher lookup |
| `memo_tag` | text? | Memo or tag for shared-address networks | Attribute deposits |
| `derivation_ref` | text | Key derivation path or custody reference | Sweeping, recovery |
| `status` | enum | active, retired | Address rotation |
| `created_at` | ts | Creation time | Audit |

### 11.2 Deposit

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `deposit_id` | u64 | Id | Support, tracing |
| `user_id` | u64 | Owner | Per-user history |
| `account_id` | u64 | Account credited | Ledger posting |
| `asset_id` | i32 | Asset | Amount currency |
| `network_id` | i32 | Network | Confirmation rules |
| `method` | enum | onchain, fiat_bank, card | Different rails and risk |
| `amount` | Amount | Deposited amount | Credit |
| `chain_tx_hash` | text? | Transaction hash | Idempotency key part |
| `log_index` | i32? | Event index inside the transaction | Idempotency key part, token transfers |
| `from_address` / `to_address` | text | Sender and receiver | AML screening, matching |
| `memo_tag` | text? | Memo or tag | Attribution |
| `confirmations` | i32 | Confirmations seen | Progress display |
| `required_confirmations` | i32 | Needed before crediting | Reorg safety |
| `status` | enum | detected, confirming, credited, rejected, reorged, held_for_review | State machine |
| `aml_status` | enum | cleared, review, blocked | Compliance gate |
| `credit_tx_id` | u64? | Ledger transaction | Cross-reference |
| `detected_at` / `credited_at` | ts | Lifecycle times | Latency, SLAs |

Uniqueness: `(network_id, chain_tx_hash, log_index)` is kept forever.

### 11.3 Withdrawal

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `withdrawal_id` | u64 | Id and idempotency key | Dedupe, tracing |
| `user_id` | u64 | Owner | Limits, history |
| `account_id` | u64 | Account debited | Freeze and ledger posting |
| `asset_id` | i32 | Asset | Amount currency |
| `network_id` | i32 | Network | Fees, rules |
| `method` | enum | onchain, fiat_bank | Rail |
| `amount` | Amount | Amount requested | Debit |
| `fee_amount` | Amount | Network or service fee | Net amount |
| `fee_asset_id` | i32 | Fee asset | Fee posting |
| `to_address` | text | Destination | Whitelist check, broadcast |
| `memo_tag` | text? | Memo or tag | Delivery |
| `status` | enum | requested, risk_review, approved, signing, broadcast, confirming, completed, failed, canceled, rejected | State machine |
| `risk_decision` | enum | auto_approved, manual_review, rejected | Controls, audit |
| `approver_id` | u64? | Reviewer for manual approvals | Four-eyes audit |
| `freeze_tx_id` | u64? | Ledger transaction that locked funds | Reconciliation |
| `completion_tx_id` | u64? | Ledger transaction that finalized | Reconciliation |
| `chain_tx_hash` | text? | Broadcast transaction hash | Tracking, rebroadcast checks |
| `nonce_or_utxo_ref` | text? | Account nonce or UTXO set used | Deterministic rebroadcast |
| `confirmations` | i32 | Confirmations seen | Completion |
| `requested_at` / `broadcast_at` / `completed_at` | ts | Lifecycle times | SLAs |
| `failure_reason` | text? | Why it failed | Support |

### 11.4 CustodyWallet

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `wallet_id` | u64 | Id | Reference |
| `network_id` | i32 | Network | Chain connection |
| `asset_id` | i32? | Asset, null for multi-asset wallets | Per-asset limits |
| `tier` | enum | hot, warm, cold | Security policy |
| `address` | text | Wallet address | Balance queries |
| `custody_ref` | text | HSM, MPC or key-management reference | Signing requests |
| `min_balance` / `max_balance` | Amount | Rebalance thresholds | Sweeps, refills |
| `status` | enum | active, draining, retired | Key rotation |

### 11.5 CustodySnapshot

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `snapshot_ts` | ts | Time of the observation | Reconciliation timeline |
| `wallet_id` | u64 | Wallet | Per-wallet balances |
| `asset_id` | i32 | Asset | Per-asset totals |
| `onchain_balance` | Amount | Balance read from the chain or bank | Solvency checks |
| `pending_in` / `pending_out` | Amount | Unconfirmed movements | Timing differences |
| `block_height` | i64? | Height observed | Reproducibility |

### 11.6 SolvencyReport

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `report_ts` | ts | Report time | History |
| `asset_id` | i32 | Asset | Key |
| `custody_total` | Amount | Total held in custody | Assets side |
| `user_liabilities` | Amount | Sum of user balances from the ledger | Liabilities side |
| `ratio_bps` | i64 | Custody divided by liabilities | Alerts |
| `merkle_root` | bytes? | Root of the balance tree | Proof of reserves |

---

## 12. Platform and integrity

### 12.1 EventEnvelope

Purpose: the wrapper on every message in the sequenced log.

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `msg_id` | u128 | Unique message id | Idempotency |
| `producer_id` | text | Component that produced it | Fencing, tracing |
| `epoch` | u32 | Producer incarnation | Reject zombie producers |
| `shard_key` | bytes | Account or symbol key | Partition routing |
| `shard_id` | i16 | Logical shard | Replay |
| `seq` | seq | Position in the partition | Watermark dedupe, gaps |
| `causation_id` | u128? | Message that caused this one | Audit |
| `correlation_id` | u128? | Request that started the chain | End-to-end tracing |
| `type` | text | Event type name | Dispatch |
| `schema_version` | i16 | Payload version | Schema evolution |
| `event_time` | ts | Time carried in the event | Deterministic time |
| `payload` | bytes | Encoded body | Processing |

### 12.2 ProjectorOffset

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `shard_id` | i16 | Shard | Key |
| `last_shard_seq` | seq | Last event applied to the database | Exactly-once projection, resume |
| `updated_at` | ts | Last update | Lag monitoring |

### 12.3 DedupeKey

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `idempotency_key` | text | External or business key | Global uniqueness |
| `result_ref` | text | Id of the stored result (tx_id, order id) | Return the original result on retry |
| `posted_date` | date | Date of the result | Locate the row |
| `created_at` | ts | Creation time | TTL pruning for short-lived keys |

### 12.4 ShardCheckpoint

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `shard_id` | i16 | Shard | Key |
| `snapshot_id` | text | Snapshot id | Selection on recovery |
| `last_applied_seq` | seq | Last event included | Replay start |
| `state_hash` | bytes | Hash of the state | Cross-replica verification |
| `storage_uri` | text | Location in object storage | Load on recovery |
| `size_bytes` | i64 | Snapshot size | Capacity planning |
| `schema_version` | i16 | State layout version | Compatibility |
| `created_at` | ts | Creation time | Retention |

### 12.5 ReconciliationBreak

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `break_id` | u64 | Id | Tracking |
| `check_type` | enum | leg_missing, clearing_sum, funding_sum, oi_imbalance, ledger_drift, fund_balance, solvency | Which check failed |
| `scope` | text | Asset, symbol or account affected | Targeting |
| `expected` / `actual` | Amount | Values compared | Explain the difference |
| `diff` | Amount | Difference | Severity |
| `severity` | enum | info, warning, critical | Response |
| `status` | enum | open, auto_repaired, acknowledged, resolved | Workflow |
| `action_taken` | text? | Repair or escalation | Audit |
| `detected_at` / `resolved_at` | ts | Lifecycle | MTTR |

### 12.6 AdminAuditLog

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `audit_id` | u64 | Id | Reference |
| `actor_id` | u64 | Operator or service | Accountability |
| `actor_role` | text | Role at the time | Access reviews |
| `action` | text | freeze_account, change_param, force_cancel, and so on | Filter by action |
| `target_type` | text | Entity affected | Locate objects |
| `target_id` | text | Id of the object | Locate objects |
| `before` / `after` | jsonb | State around the change | Investigations |
| `reason` | text | Justification | Compliance |
| `approvals` | jsonb | Second approver or ticket reference | Four-eyes control |
| `source_ip` | text | Origin | Security review |
| `ts` | ts | Time | Timeline |

### 12.7 ManualAdjustment

| Field | Type | Meaning | Use cases |
|---|---|---|---|
| `adjustment_id` | u64 | Id and idempotency key | Dedupe |
| `account_id` | u64 | Account adjusted | Targeting |
| `asset_id` | i32 | Asset | Amount currency |
| `amount` | Amount | Signed amount | Posting |
| `reason_code` | enum | airdrop, correction, compensation, fork, other | Reporting |
| `requester_id` / `approver_id` | u64 | Two distinct people | Four-eyes control |
| `ledger_tx_id` | u64? | Resulting ledger transaction | Reconciliation |
| `ts` | ts | Time | Audit |

---

## 13. Analytics projections (columnar)

These are copies shaped for scans, fed from the log with dedupe on natural keys. They hold no information the entities above lack.

| Fact table | Grain | Source entity | Partition and ordering |
|---|---|---|---|
| `trades_fact` | one row per trade | Trade, ClearingLeg | date, order by symbol and time |
| `order_events_fact` | one row per order event | OrderEvent | date, order by account and time |
| `ledger_entries_fact` | one row per ledger line | LedgerTx, LedgerEntry | date, order by account and time |
| `balance_snapshots_fact` | per account, asset, bucket, day | BalanceSnapshot | snapshot date |
| `position_events_fact` | one row per position event | PositionEvent | date, order by account and symbol |
| `borrow_events_fact` | one row per loan event | BorrowEvent, RateIndex | date, order by asset |
| `liquidation_facts` | per case, per ADL fill | LiquidationCase, AdlRun, AdlFill | date |
| `wallet_events_fact` | per deposit or withdrawal event | Deposit, Withdrawal | date, order by asset |
| `market_series_fact` | per tick or candle | MarkIndexPrice, FundingRate, Kline, sampled depth | date, order by symbol |
| `dim_user`, `dim_instrument`, `dim_asset`, `dim_fee_tier` | slowly changing dimensions | User (pseudonymized), Instrument, Asset, FeeSchedule | none |

---

## 14. Notes and gaps

**Design choices reflected here**

- The order's reservation is a field on `Order` (`reserved_remaining`), not a separate table. Perpetual orders store quantities and limit prices, and margin is derived from aggregates plus the current mark price.
- OMS responsibilities (order ids, dedupe, state machine) live in the account shard, so there is no separate OMS entity.
- Funding is modeled with a cumulative index (`FundingRate.cumulative_index`, `Position.funding_snapshot`). If you post funding explicitly instead, drop `funding_snapshot`.
- Loan interest uses `RateIndex` plus `BorrowBalance.index_snapshot`, so there are no hourly per-account writes.
- Stripes on `Balance` and `LedgerEntry` apply only to hot system accounts.

**Not covered**

- Earn and staking products, referral trees and rebate payout records, notifications, support cases, options, OTC or RFQ desks, copy trading, sub-account permission matrices, and fiat banking details beyond the `method` flag.
- Physical DDL for all entities. The ledger tables have DDL in `ledger_schema.sql`. The rest are logical definitions to be turned into DDL per store.
- Retention periods, encryption key management and regulatory field requirements, which depend on jurisdiction.
- Inverse (coin-margined) contract specifics: PnL, margin and funding are coin-denominated, and fields such as `contract_size` and `margin_asset_id` would need careful treatment.
