# PraesagiumChain Wiki

**Decentralized Prediction Markets — Trustless AI-Powered Resolution via Chainlink CRE**

PraesagiumChain is a full-stack prediction market platform: Solidity smart contracts, Rust backend with PHPE (Praesagium Hybrid Predictive Engine), Next.js frontend, and Chainlink CRE for resolution.

---

## Wiki Index

| Page | Description |
|------|--------------|
| [Architecture](Architecture) | System overview, contracts, CRE flow, PHPE pipeline, tech stack |
| [Quick Start](Quick-Start) | Prerequisites, clone, configure, run locally in a few steps |
| [Configuration](Configuration) | Environment variables, API keys, local vs Sepolia |
| [API Reference](API-Reference) | Backend REST endpoints (markets, AI, resolution, reputation) |
| [Contracts and Deployment](Contracts-and-Deployment) | Deployed addresses (Sepolia), deploy and verify commands |
| [Testing](Testing) | Contract tests, backend tests, lint, audit |
| [CRE Workflow](CRE-Workflow) | Chainlink CRE simulation, standard and confidential resolvers |

---

## What is PraesagiumChain?

- **Binary prediction markets** — Users create Yes/No markets on real-world events (price, weather, sports, sentiment), stake ETH, and get resolved trustlessly via Chainlink CRE.
- **PHPE engine** — Rust-based ML pipeline that fuses time-series, AI sentiment (Gemini/Hugging Face), and live data into a **calibrated probability with uncertainty band** (e.g. 65% ±12%).
- **Rust backend** — Axum REST API, PostgreSQL, on-chain event indexer, 7 data sources, rate limiting.
- **Modular contracts** — Base markets, private commit-reveal (TEE), conditional markets, tokenized (ERC-721), on-chain reputation.

---

## Repository and Docs

- **Source code:** [github.com/Quantumquirkz/PraesagiumChain](https://github.com/Quantumquirkz/PraesagiumChain)
- **In-repo docs:** `docs/` (setup, configuration, deploy, architecture, audit)
- **CRE workflows:** `cre/praesagium-resolver` (standard), `cre/praesagium-resolver-confidential` (private markets)

---

## Quick Links

- [Step-by-step setup](Quick-Start) — Get running locally
- [Architecture overview](Architecture) — How it all fits together
- [Environment variables](Configuration) — What to set in `.env`
