# YieldRoutes — Architecture Deep Dive

## Protocol Primitives

YieldRoutes combines two DeFi primitives that are complementary:

```
RouteAggregator          YieldVault
─────────────────        ─────────────────
Finds best price    →    Earns yield on idle assets
for immediate swap        while waiting to swap

Users who swap           Users who hold
benefit from             benefit from
better execution         auto-compounding
```

## Inter-Contract Communication Architecture

The four Soroban contracts interact with each other, registered AMM pools, and off-chain backend services as shown below:

```mermaid
flowchart TB
    User([User / Trader / LP])
    Backend([Backend Cron & Relayer<br/>stellar.service.ts])
    Reporter([Authorized Price Reporters])

    subgraph Soroban["YieldRoutes Soroban Contracts"]
        RA[RouteAggregator]
        YV[YieldVault<br/>SEP-56 / yrUSDC]
        FD[FeeDistributor]
        PO[PriceOracle<br/>1h TWAP]
    end

    AMM[Registered AMM Pools<br/>StableSwap]
    Treasury([Treasury])
    LPRewards([LP Rewards Pool])

    User -->|get_best_route / execute_route| RA
    User -->|deposit / mint / withdraw / redeem| YV
    RA -->|swap_a_for_b / quote_a_for_b| AMM
    RA -->|protocol fee| FD
    FD -->|50% fee| Treasury
    FD -->|30% fee via harvest| YV
    FD -->|20% fee| LPRewards
    Reporter -->|submit_price| PO
    Backend -->|harvestVault / submit_price| YV
    Backend -->|submit_price| PO
    YV -.->|reads TWAP / latest price| PO
    RA -.->|future slippage guard| PO
```

## Contract Roles & Responsibilities

| Contract | Role | Key Responsibilities | Source & Reference |
|----------|------|----------------------|--------------------|
| **RouteAggregator** | Swap Router | Discovers optimal routes across registered Soroban AMM pools, generates time-bounded quotes (`QUOTE_TTL_SECONDS = 60`), deducts protocol fees (capped at 100 bps), and enforces `min_out` slippage protection. | [`route-aggregator/src/lib.rs`](https://github.com/Yield-routes/yield-routes-contracts/blob/main/contracts/route-aggregator/src/lib.rs) · [Contract Ref](./contracts.md#routeaggregator) |
| **YieldVault** | SEP-56 Tokenized Vault | Accepts underlying asset deposits (e.g., USDC), mints `yrUSDC` share tokens (SEP-41), accrues yield via `harvest()` without diluting shares, and protects against inflation attacks using a `10^7` virtual shares offset. | [`yield-vault/src/lib.rs`](https://github.com/Yield-routes/yield-routes-contracts/blob/main/contracts/yield-vault/src/lib.rs) · [Contract Ref](./contracts.md#yieldvault-sep-56-tokenized-vault-standard) |
| **FeeDistributor** | Protocol Fee Splitter | Accumulates protocol fees and distributes them once per 24-hour epoch: 50% to Treasury, 30% to `YieldVault` (compounded as yield), and 20% to the LP Rewards pool. | [`fee-distributor/src/lib.rs`](https://github.com/Yield-routes/yield-routes-contracts/blob/main/contracts/fee-distributor/src/lib.rs) · [Contract Ref](./contracts.md#feedistributor) |
| **PriceOracle** | TWAP Price Feed | Maintains a whitelist of authorized reporters, ingests `10^9`-scaled price samples, prunes samples older than `TWAP_WINDOW_SECONDS = 3600` (max 20 samples), and exposes rolling 1-hour TWAP and latest spot prices. | [`price-oracle/src/lib.rs`](https://github.com/Yield-routes/yield-routes-contracts/blob/main/contracts/price-oracle/src/lib.rs) · [Contract Ref](./contracts.md#priceoracle) |

**Backend Integration**: Off-chain scheduling and Soroban transaction submission are handled in [`yield-routes-backend/src/services/stellar.service.ts`](https://github.com/Yield-routes/yield-routes-backend/blob/main/src/services/stellar.service.ts).

## Full Swap Lifecycle (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant RA as RouteAggregator
    participant AMM as Registered AMM Pool
    participant FD as FeeDistributor / Fee Collector

    User->>RA: get_best_route(token_in, token_out, amount_in, max_hops)
    RA->>AMM: quote_a_for_b(amount_in)
    AMM-->>RA: expected_out
    RA-->>User: RouteQuote { quote_id, expected_out, valid_until: now + 60s }

    User->>RA: execute_route(sender, quote_id, min_out)
    Note over RA: Verify block.timestamp <= valid_until
    RA->>User: Pull amount_in (token_in)
    RA->>FD: Transfer protocol_fee (amount_in * protocol_fee_bps / 10000)
    RA->>AMM: swap_a_for_b(net_amount_in, min_out)
    AMM-->>RA: actual_out (token_out)
    Note over RA: Enforce actual_out >= min_out (SlippageExceeded otherwise)
    RA->>User: Transfer actual_out (token_out)
    RA-->>User: SwapResult { amount_in, amount_out, fee_paid }
```

## Token Flows

1. **Swap Flow**: `User` → `RouteAggregator` (pulls `amount_in`, deducts `protocol_fee_bps` → `FeeDistributor`) → `Registered AMM Pool` (`swap_a_for_b`) → `User` (receives `token_out` ≥ `min_out`).
2. **Deposit Flow**: `User` → `YieldVault.deposit(assets, receiver, from)` → transfers underlying asset into vault → mints `yrUSDC` shares to `receiver` using `assets * (total_supply + 10^7) / (total_assets + 1)`.
3. **Harvest Flow**: `Admin / Backend` → `YieldVault.harvest(gross_yield)` → deducts performance fee → adds net yield to `total_assets` (share supply unchanged, increasing `share_price` for all `yrUSDC` holders).
4. **Fee Distribution Flow**: `Anyone` → `FeeDistributor.distribute(amount)` (once per 24h epoch) → splits accumulated fees: **50%** → `Treasury`, **30%** → `YieldVault.harvest()`, **20%** → `LP Rewards Pool`.

## Route Aggregation: How Quotes Work

```
User requests: swap 1000 USDC → XLM

RouteAggregator.get_best_route(USDC, XLM, 1000, max_hops=3)
  │
  ├─ Check direct path: USDC → XLM
  │   ├─ Stellar DEX order book:  995 XLM (estimated)
  │   └─ AMM pool if registered:  993 XLM (after 0.3% fee)
  │
  ├─ Check 2-hop paths (if pool registered):
  │   └─ USDC → USDT → XLM:  997 XLM
  │
  └─ Returns best: direct DEX at 995 XLM
     with quote_id=42, valid_until=now+60s

User calls: RouteAggregator.execute_route(sender, quote_id=42, min_out=990)
  │
  ├─ Checks timestamp: still within 60s window ✓
  ├─ Transfers 1000 USDC from user to contract
  ├─ Deducts protocol fee (0.1% = 1 USDC) → fee_collector
  ├─ Executes swap via DEX or AMM
  ├─ Checks actual_out (995) ≥ min_out (990) ✓
  └─ Transfers 995 XLM to user
```

## Vault Share Price Mechanics

Share price grows as yield accrues:

```
Initial state:
  total_assets = 1,000,000 USDC
  total_shares = 1,000,000,000 (1e9 precision)
  share_price  = 1,000,000,000 / 1,000,000,000 = 1.000000 USDC/share

After harvest (+50,000 USDC yield):
  total_assets = 1,050,000 USDC
  total_shares = 1,000,000,000 (unchanged — harvest doesn't mint shares)
  share_price  = 1,050,000,000 / 1,000,000,000 = 1.050000 USDC/share

New depositor joins (deposits 100,000 USDC):
  shares_minted = 100,000 * 1,000,000,000 / 1,050,000 = 95,238,095 shares
  total_assets = 1,150,000 USDC
  total_shares = 1,095,238,095
  share_price  = 1,150,000,000 / 1,095,238,095 ≈ 1.050000 USDC/share ✓

→ new depositor gets proportionally fewer shares at the higher price
→ existing depositors' shares are worth more
→ no dilution
```

## Fee Distribution Cycle

```
Protocol fees accumulate in FeeDistributor contract
  │
  │ (anyone calls distribute() once per 24h)
  │
  ├─ 50% → Treasury (covers dev, audits, operations)
  │
  ├─ 30% → YieldVault (deposited as yield — increases share price)
  │          → YieldVault.harvest(amount) called automatically
  │
  └─ 20% → LP Rewards pool (distributed to AMM liquidity providers)
```

## Price Oracle: TWAP Calculation

```
Hour 1 samples (10 submissions by authorized reporters):
  prices: [1.05, 1.051, 1.049, 1.052, 1.048, 1.053, 1.047, 1.054, 1.046, 1.055]
  TWAP = sum(prices) / count = 10.503 / 10 = 1.0503

Hour 2 samples (older samples pruned when window = 1h):
  → Only samples from last 3600 seconds kept
  → Max 20 samples retained (oldest pruned first)

Why TWAP instead of spot:
  → Spot price can be manipulated in a single block (flash loan attack)
  → TWAP requires sustaining the manipulation for 30-60 minutes
  → Cost of TWAP manipulation = holding position × time × opportunity cost
```

## Cron Job Architecture

```
node-cron scheduler (in backend process)
  │
  ├─ Harvest job (every 6 hours: "0 */6 * * *")
  │   1. Call stellar.harvestVault() → builds/submits Soroban tx
  │   2. On success: insert HarvestEvent in PostgreSQL
  │   3. Log yield amount and new share price
  │
  └─ Price feed job (every 5 minutes: "*/5 * * * *")
      1. For each tracked token pair:
      2. Read Stellar DEX best bid/ask via Horizon API
      3. Compute mid-price
      4. Submit to PriceOracle.submit_price()
      5. Insert PriceSnapshot in PostgreSQL
```
