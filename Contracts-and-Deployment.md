# Contracts and Deployment

Deployed contract addresses and how to deploy or verify.

---

## Sepolia testnet

| Contract | Address | Explorer |
|----------|---------|----------|
| PredictionMarket | `0xf2397b5827860b361427240d1D1F6F89e9bF197f` | [Etherscan](https://sepolia.etherscan.io/address/0xf2397b5827860b361427240d1D1F6F89e9bF197f) |
| CREWorkflow | `0x3724BD048C11f50e01900061D8D50022A7c890c7` | [Etherscan](https://sepolia.etherscan.io/address/0x3724BD048C11f50e01900061D8D50022A7c890c7) |
| OracleConsumer | `0x153D088Eabb57b021503Aa1192F511B14e8819D8` | [Etherscan](https://sepolia.etherscan.io/address/0x153D088Eabb57b021503Aa1192F511B14e8819D8) |

Copy these into `.env` as `PREDICTION_MARKET_ADDRESS`, `CRE_WORKFLOW_ADDRESS`, `ORACLE_CONSUMER_ADDRESS`, and set `NEXT_PUBLIC_PREDICTION_MARKET_ADDRESS` to the PredictionMarket address for the frontend.

---

## Deploy to localhost (Hardhat node)

1. Start the node: `npm run node`
2. In another terminal: `npm run deploy`
3. Copy printed addresses to `.env`

---

## Deploy to Sepolia

1. Get Sepolia ETH from a [faucet](https://sepoliafaucet.com).
2. Set in `.env`:
   - `SEPOLIA_RPC_URL` (e.g. Alchemy or `https://ethereum-sepolia-rpc.publicnode.com`)
   - `PRIVATE_KEY` (no `0x`)
   - `ETHERSCAN_API_KEY` (for verification)
3. Run:
   ```bash
   npm run deploy:sepolia
   ```
4. Copy addresses to `.env` and frontend vars (`NEXT_PUBLIC_CHAIN_ID=11155111`, `NEXT_PUBLIC_RPC_URL`, `NEXT_PUBLIC_PREDICTION_MARKET_ADDRESS`).
5. Verify on Etherscan:
   ```bash
   npm run verify:sepolia
   ```

---

## Other commands

| Command | Description |
|---------|-------------|
| `npm run deploy:private` | Deploy PrivatePredictionMarket to localhost |
| `npm run deploy:polygon` | Deploy to Polygon Amoy |
| `npm run verify:polygon` | Verify on Polygonscan |

---

## Contract roles

- **PredictionMarket:** Core markets; set resolver to OracleConsumer.
- **OracleConsumer:** Receives CRE callback; `authorizedCallback` must be CRE executor or Functions Router.
- **CREWorkflow:** Bridges oracle result to `resolveMarket`.

See [Architecture](Architecture) and [CRE Workflow](CRE-Workflow). Full deploy guide: [docs/deploy.md](https://github.com/Quantumquirkz/PraesagiumChain/blob/main/docs/deploy.md).
