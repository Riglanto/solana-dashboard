# Solana Ecosystem Report

_Generated 2026-12-04 04:34:16 UTC · [dashboard](dashboard.html) · [machine-readable JSON](latest.json)_

## Executive summary

As of the latest cycle, the network was in **epoch 1,104** (72.48% through); processing ~**1,493.4 tx/s**; at **216 ms** average slot time; SOL traded at **$67.91**; DeFi: TVL **$4.47B**, 24h DEX volume **$3.20B**, stablecoin supply **$12.01B**; validators: **639 active**, 34 delinquent (0.09% of stake).

## What changed

### Metrics — since 2026-12-03 02:41:21 UTC

| Metric | Before | After | Δ |
| --- | --- | --- | --- |
| TPS (latest) | 1,472.3 | 1,493.4 | +1.4% |
| TPS (5-sample avg) | 1,306.4 | 1,692.9 | +29.6% |
| Avg slot time | 218 ms | 216 ms | -1.1% |
| Epoch | 1,103 | 1,104 | +1 |
| Current slot | 476,806,939 | 477,241,116 | +434,177 |
| Epoch progress | 71.98% | 72.48% | +0.50 pp |
| Active validators | 644 | 639 | -5 |
| Delinquent validators | 29 | 34 | +5 |
| Solana TVL | $4.65B | $4.47B | -4.0% |
| DEX volume (24h) | $1.76B | $3.20B | +81.7% |
| Stablecoin supply | $12.71B | $12.01B | -5.5% |
| SOL price | $70.97 | $67.91 | -4.3% |

### Governance — since 2026-12-03 02:41:21 UTC

- **simd 0525 status**: `Activated` → `unavailable`

- **alpenglow**: `Active development (open source)` → `status unavailable`

## Network

| Metric | Value | Unit | Source |
| --- | --- | --- | --- |
| **Current slot** | 477,241,116 | — | solana-rpc |
| **Epoch** | 1,104 | — | solana-rpc |
| **Epoch progress** | 72.48% | % | solana-rpc |
| **TPS (latest)** | 1,493.4 | — | solana-rpc |
| **TPS (5-sample avg)** | 1,692.9 | — | solana-rpc |
| **Avg slot time** | 216 ms | ms | solana-rpc |

## Validators

| Metric | Value | Unit | Source |
| --- | --- | --- | --- |
| **Active validators** | 639 | — | solana-rpc |
| **Delinquent validators** | 34 | — | solana-rpc |
| **Total stake** | 422.59M SOL | SOL | solana-rpc |
| **Delinquent stake** | 0.09% | % | solana-rpc |

## Market

| Metric | Value | Unit | Source |
| --- | --- | --- | --- |
| **SOL price** | $67.91 | USD | coingecko |

## DeFi

| Metric | Value | Unit | Source |
| --- | --- | --- | --- |
| **Solana TVL** | $4.47B | USD | defillama |
| **DEX volume (24h)** | $3.20B | USD | defillama |
| **Stablecoin supply** | $12.01B | USD | defillama |

## On-chain

| Metric | Value | Unit | Source |
| --- | --- | --- | --- |
| **Active wallets (24h)** | — | — | unavailable |
| **Fee revenue (24h)** | — | USD | unavailable |

## Upgrades

| Metric | Value | Unit | Source |
| --- | --- | --- | --- |
| **Alpenglow repo stars** | — | — | unavailable |

## Upgrades & governance

| Item | Status | Tracked from |
| --- | --- | --- |
| SIMD-0525 status | unavailable | state snapshot |
| Alpenglow (consensus) | status unavailable | state snapshot |

## Sources & methodology

- **Solana RPC** (public mainnet `api.mainnet-beta.solana.com`): `getSlot`,
  `getEpochInfo`, `getVoteAccounts`, `getRecentPerformanceSamples`. TPS =
  `numTransactions / samplePeriodSecs`; slot time = `samplePeriodSecs /
  numSlots`; epoch progress = `slotIndex / slotsInEpoch`.
- **DeFiLlama**: `/v2/chains` (TVL), `/overview/dexs` (DEX volume, protocols
  listing Solana), `stablecoins` (chain circulating supply).
- **CoinGecko**: `simple/price` (SOL spot), `market_chart` (90-day history).
- **GitHub API**: SIMD proposals frontmatter; `anza-xyz/alpenglow` metadata.
- **Dune Analytics** (optional): on-chain activity metrics (active wallets,
  fee revenue) from user-configured queries. Requires a free Dune API key
  (`DUNE_API_KEY`) and a query map (`DUNE_QUERIES`); rows stay unavailable
  while unconfigured. See the README for activation.
- **Cadence**: nightly at 03:23 UTC via GitHub Actions; the repo commits
  regenerated artifacts every cycle. Every metric's definition, source, and
  collection time is embedded in `latest.json`.

## Metric definitions (appendix)

| Key | Metric | Definition | Category |
| --- | --- | --- | --- |
| network.current_slot | Current slot | Latest confirmed slot from getSlot (RPC). | Network |
| network.epoch | Epoch | Current epoch number from getEpochInfo. | Network |
| network.epoch_progress_pct | Epoch progress | slotIndex / slotsInEpoch * 100 from getEpochInfo. | Network |
| network.tps | TPS (latest) | numTransactions / samplePeriodSecs of the most recent getRecentPerformanceSamples entry. | Network |
| network.tps_avg_5 | TPS (5-sample avg) | Sum of numTransactions over sum of samplePeriodSecs across the last 5 performance samples. | Network |
| network.avg_slot_time_ms | Avg slot time | samplePeriodSecs / numSlots * 1000 from the most recent performance sample. | Network |
| validators.active_count | Active validators | Count of active vote accounts from getVoteAccounts. | Validators |
| validators.delinquent_count | Delinquent validators | Count of delinquent vote accounts from getVoteAccounts. | Validators |
| validators.total_stake_sol | Total stake | Sum of stake (active + delinquent) in SOL from getVoteAccounts. | Validators |
| validators.delinquent_stake_pct | Delinquent stake | Delinquent stake / total stake * 100. | Validators |
| market.sol_price_usd | SOL price | USD spot price from CoinGecko simple/price. | Market |
| defi.solana_tvl_usd | Solana TVL | Total value locked on Solana from DefiLlama /v2/chains. | DeFi |
| defi.dex_volume_24h_usd | DEX volume (24h) | Sum of totalVolume24h across Solana DEXes from DefiLlama /overview/dexs. | DeFi |
| defi.stablecoin_supply_usd | Stablecoin supply | Sum of peggedUSD balances on Solana from DefiLlama stablecoins. | DeFi |
| dune.active_wallets_24h | Active wallets (24h) | Distinct wallet addresses active on Solana in the last 24h, from a Dune Analytics query. Requires DUNE_API_KEY + DUNE_QUERIES; unavailable while unconfigured. | On-chain |
| dune.fee_revenue_24h_usd | Fee revenue (24h) | Total user fees paid on Solana in the last 24h in USD, from a Dune Analytics query. Requires DUNE_API_KEY + DUNE_QUERIES; unavailable while unconfigured. | On-chain |
| upgrade.alpenglow_stars | Alpenglow repo stars | Stargazer count of github.com/anza-xyz/alpenglow — a proxy for interest in the Alpenglow consensus initiative. | Upgrades |
