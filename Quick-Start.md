# Quick Start

Minimal steps to run PraesagiumChain locally.

---

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Node.js | 18+ | [nodejs.org](https://nodejs.org) or nvm |
| npm | 9+ | Bundled with Node |
| Rust | 1.70+ | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` |
| Docker | 20+ | For PostgreSQL (and optional Redis, ClickHouse) |
| Git | any | [git-scm.com](https://git-scm.com) |

**Optional (CRE):** Bun 1.2+, [CRE CLI](https://docs.chain.link/cre/getting-started/part-1-project-setup-ts).

**Windows:** Use WSL2 (Ubuntu). Do not use CMD/PowerShell.

---

## 1. Clone and install

```bash
git clone https://github.com/Quantumquirkz/PraesagiumChain.git
cd PraesagiumChain

npm install
cd frontend && npm install && cd ..
```

---

## 2. Configure environment

```bash
cp config/env.example .env
```

Edit `.env`. **Minimum for local dev:**

| Variable | Example |
|----------|---------|
| `DATABASE_URL` | `postgresql://praesagium:praesagium@localhost:5433/praesagium` |
| `RPC_URL` | `http://127.0.0.1:8545` |
| `AI_PROVIDER` | `mock` (or `gemini` if you set `GEMINI_API_KEY`) |
| `PRIVATE_KEY` | Your wallet key (no `0x`) |
| `API_BASE_URL` | `http://localhost:4000` |
| `NEXT_PUBLIC_CHAIN_ID` | `31337` |
| `NEXT_PUBLIC_RPC_URL` | `http://127.0.0.1:8545` |
| `NEXT_PUBLIC_PREDICTION_MARKET_ADDRESS` | (fill after deploy) |
| `NEXT_PUBLIC_BLOCK_EXPLORER_URL` | `https://sepolia.etherscan.io` |

See [Configuration](Configuration) for all options.

---

## 3. Start PostgreSQL

```bash
./scripts/docker-up.sh
# or: docker compose up -d
```

PostgreSQL runs on host port **5433** (user `praesagium`, db `praesagium`).

---

## 4. Compile contracts

```bash
npm run compile
```

---

## 5. Start local blockchain (terminal 1)

```bash
npm run node
```

Leave running. Hardhat node at `http://127.0.0.1:8545`.

---

## 6. Deploy contracts (terminal 2)

After the node is up:

```bash
npm run deploy
```

Copy the printed addresses into `.env` (e.g. `PREDICTION_MARKET_ADDRESS`, `ORACLE_CONSUMER_ADDRESS`, `CRE_WORKFLOW_ADDRESS`, and `NEXT_PUBLIC_PREDICTION_MARKET_ADDRESS`).

---

## 7. Start backend (terminal 3)

```bash
npm run backend
```

Backend at `http://localhost:4000`. Check: `curl http://localhost:4000/health`.

---

## 8. Start frontend (terminal 4)

```bash
cd frontend && npm run dev
```

Open **http://localhost:3000**. Connect MetaMask to the Hardhat local network (Chain ID 31337, RPC `http://127.0.0.1:8545`).

---

## E2E demo

```bash
npm run demo
```

Creates a market, places a bet, advances time, resolves via AI, claims payout.

---

## Troubleshooting

- **"next" not found:** Use WSL and ensure Node is installed inside WSL (`which node`).
- **Port 4000 in use:** Kill process or set `PORT` in `.env`.
- **DB connection failed:** Ensure Docker is up and `DATABASE_URL` matches (port 5433 for Docker).
- **Wallet can't connect:** Add Hardhat network in MetaMask (RPC `http://127.0.0.1:8545`, Chain ID 31337).

Full guide: [docs/setup.md](https://github.com/Quantumquirkz/PraesagiumChain/blob/main/docs/setup.md).
