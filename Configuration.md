# Configuration

Environment variables and API keys. The project uses a **single `.env` file** at the repository root for backend and frontend.

Template: [config/env.example](https://github.com/Quantumquirkz/PraesagiumChain/blob/main/config/env.example).

---

## Backend (root `.env`)

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PostgreSQL URL. Docker: `postgresql://praesagium:praesagium@localhost:5433/praesagium` |
| `RPC_URL` | Yes (indexer) | Local or Sepolia RPC (e.g. `http://127.0.0.1:8545`) |
| `PREDICTION_MARKET_ADDRESS` | Yes (indexer) | Deployed PredictionMarket address |
| `PORT` | No | Backend port (default `4000`) |
| `REDIS_URL` | No | e.g. `redis://localhost:6380` (Docker maps Redis to 6380) |
| `CLICKHOUSE_URL` | No | Optional analytics |
| `AI_PROVIDER` | No | `gemini`, `huggingface`, or `mock` (default) |
| `GEMINI_API_KEY` | If gemini | From [Google AI Studio](https://aistudio.google.com/api-keys) |
| `HF_API_KEY` | No | Alternative for sentiment |
| `PRIVATE_KEY` | Yes (deploy) | Wallet key, no `0x`. **Never commit.** |
| `API_BASE_URL` | No | Backend URL for scripts (default `http://localhost:4000`) |
| `ETHERSCAN_API_KEY` | No | For contract verification |

---

## Frontend (`NEXT_PUBLIC_*` in same `.env`)

| Variable | Required | Description |
|----------|----------|-------------|
| `NEXT_PUBLIC_CHAIN_ID` | Yes | `31337` (local) or `11155111` (Sepolia) |
| `NEXT_PUBLIC_RPC_URL` | Yes | RPC for wallet |
| `NEXT_PUBLIC_PREDICTION_MARKET_ADDRESS` | Yes | Same as `PREDICTION_MARKET_ADDRESS` |
| `NEXT_PUBLIC_BLOCK_EXPLORER_URL` | No | e.g. `https://sepolia.etherscan.io` |
| `NEXT_PUBLIC_API_BASE_URL` | No | Leave unset in local dev (Next.js proxies to backend) |

---

## CRE (`cre/.env`)

For CRE workflow simulation only:

| Variable | Description |
|----------|-------------|
| `CRE_ETH_PRIVATE_KEY` | Wallet key for CRE (64 hex chars). |

---

## API keys (optional)

| Key | Purpose | Required? |
|-----|---------|-----------|
| `GEMINI_API_KEY` | AI sentiment | No; use `AI_PROVIDER=mock` to skip |
| `HF_API_KEY` | Hugging Face sentiment | No |
| `API_FOOTBALL_KEY` | Sports resolution | No |
| `FINNHUB_API_KEY` | Finnhub source | No |
| `ETHERSCAN_API_KEY` | Contract verification | No |

---

## Quick reference

**Local (Hardhat):**

```env
DATABASE_URL=postgresql://praesagium:praesagium@localhost:5433/praesagium
RPC_URL=http://127.0.0.1:8545
AI_PROVIDER=mock
PRIVATE_KEY=<key>
NEXT_PUBLIC_CHAIN_ID=31337
NEXT_PUBLIC_RPC_URL=http://127.0.0.1:8545
NEXT_PUBLIC_PREDICTION_MARKET_ADDRESS=<from_deploy>
```

**Sepolia:** Set `SEPOLIA_RPC_URL`, `NEXT_PUBLIC_CHAIN_ID=11155111`, and matching RPC/addresses. See [docs/configuration.md](https://github.com/Quantumquirkz/PraesagiumChain/blob/main/docs/configuration.md).
