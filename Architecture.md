# Architecture

High-level architecture of PraesagiumChain: smart contracts, backend, CRE, and frontend.

---

## System Overview

- **Clients:** Browser (Next.js) and wallet (MetaMask / wagmi) connect to the backend and the blockchain.
- **Backend (Rust, port 4000):** REST API, PHPE engine, AI service (Gemini/Hugging Face), hybrid predictor, event indexer, TTL cache, 7 data sources (Binance, Chainlink, CryptoCompare, Kraken, ExchangeRate, Finnhub, Open-Meteo).
- **Blockchain (Sepolia / local):** PredictionMarket, CREWorkflow, OracleConsumer, ReputationSystem. CRE calls OracleConsumer → CREWorkflow → resolveMarket.
- **External:** Gemini, Hugging Face, Binance, Chainlink Data Feeds, Finnhub (optional).

**Flow:** UI talks to backend over HTTP; wallet signs transactions on-chain. Indexer syncs chain events into PostgreSQL. CRE runs on a schedule and calls backend for sentiment/price/weather/sports, then sends outcome to OracleConsumer.

---

## Smart Contracts

| Contract | Role |
|----------|------|
| **PredictionMarket** | Core: createMarket, placeBet, resolveMarket, claimPayout. Binary Yes/No markets. |
| **CREWorkflow** | Bridge: receives outcome from oracle, calls resolveMarket. |
| **OracleConsumer** | Receives oracleCallback(marketId, outcome) from Chainlink CRE; only authorizedCallback. |
| **ReputationSystem** | Creator reputation (created, resolved, score). |
| **PrivatePredictionMarket** | Commit-reveal; TEE/Confidential Compute resolution. |
| **ConditionalMarket** | Markets depending on other markets' outcomes. |
| **TokenizedMarket** | ERC-721 per market. |

**Lifecycle:** Open → Betting (placeBet) → Locked (closeTime) → Resolved (CRE) → claimPayout.

---

## CRE Flow (Compute · Report · Evaluate)

1. **Compute:** User creates market on-chain (closeTime, resolveTime).
2. **Report:** At resolveTime, CRE workflow runs (e.g. CRON). It calls backend `/api/ai/sentiment` (or price/weather/sports), gets probability, maps to outcome 0 or 1.
3. **Evaluate:** CRE calls OracleConsumer.oracleCallback(marketId, outcome) → CREWorkflow.resolveFromOracle → PredictionMarket.resolveMarket. Winners call claimPayout.

---

## PHPE Pipeline

PHPE (Praesagium Hybrid Predictive Engine) is a Rust crate in `backend-rust/phpe/`:

- **Input:** Time series data.
- **Steps:** Normalize → Causal DAG inference → Temporal encoder (sliding window, regime detection) → Bayesian head (MC dropout) → Isotonic / temperature calibration.
- **Output:** Probability plus uncertainty band (e.g. 65% ±12%).

**Hybrid API:** `/api/predict/hybrid` combines PHPE (35%), AI sentiment (40%), and live price (25%) into one calibrated probability.

---

## Database and Indexer

- **PostgreSQL:** markets, predictions, conditional_conditions, creator_reputation, market_resolutions, private_market_access_keys. Migrations in `backend-rust/migrations_pg/`.
- **Event indexer:** Polls RPC for MarketCreated, MarketResolved, BetPlaced; keeps DB in sync. Requires RPC_URL and PREDICTION_MARKET_ADDRESS.
- **Optional:** Redis (sessions/cache), ClickHouse (analytics).

---

## Frontend

- **Next.js 14** (App Router), TypeScript, wagmi v2, viem, Tailwind, shadcn/ui, React Query, lightweight-charts.
- **Pages:** Dashboard, market detail, create market, positions, signals, about.
- **Backend:** Next.js rewrites `/api/*` and `/health` to backend (e.g. localhost:4000).

---

## Tech Stack Summary

| Layer | Technology |
|-------|------------|
| Contracts | Solidity 0.8.24, OpenZeppelin, Chainlink |
| Tooling | Hardhat 2.x |
| Backend | Rust, Axum, Tokio, SQLx (PostgreSQL), ethers-rs, Redis, ClickHouse |
| PHPE | ndarray, serde, Bayesian + calibration |
| CRE | TypeScript, @chainlink/cre-sdk |
| Frontend | Next.js 14, wagmi v2, viem, Tailwind, lightweight-charts |

See [Quick Start](Quick-Start) to run the stack, and the main repo [docs/architecture.md](https://github.com/Quantumquirkz/PraesagiumChain/blob/main/docs/architecture.md) for more detail.
