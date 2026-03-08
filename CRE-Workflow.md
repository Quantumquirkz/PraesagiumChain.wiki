# CRE Workflow

Chainlink Runtime Environment (CRE) is used to resolve prediction markets: the workflow runs off-chain, calls the backend for data (sentiment, price, weather, sports), then sends the outcome on-chain via OracleConsumer.

---

## Workflows in this repo

| Workflow | Path | Use case |
|----------|------|----------|
| **Standard** | `cre/praesagium-resolver/` | Resolve public markets (CRON → HTTP → outcome → oracleCallback) |
| **Confidential** | `cre/praesagium-resolver-confidential/` | Resolve private commit-reveal markets (TEE) |

Both use the backend HTTP API (e.g. `/api/ai/sentiment`, `/api/price/above`). The standard workflow is the main path for Yes/No resolution.

---

## Simulate with Node (quick)

Backend must be running (`npm run backend`).

```bash
node scripts/simulateCRE.js
```

Runs a local simulation of the CRE flow without the CRE CLI.

---

## Simulate with CRE CLI

1. Install CRE CLI: `curl -sSL https://cre.chain.link/install.sh | bash`
2. Install deps in CRE dir: `cd cre/praesagium-resolver && bun install` (or `npm install`)
3. Copy env: `cp cre/.env.example cre/.env` and set `CRE_ETH_PRIVATE_KEY` if needed.
4. Simulate standard resolver:
   ```bash
   cd cre && cre workflow simulate praesagium-resolver --target staging-settings
   ```
   When prompted, choose the cron-trigger option. Backend must be running.
5. Simulate confidential resolver (private markets):
   ```bash
   cd cre && cre workflow simulate praesagium-resolver-confidential --target staging-settings
   ```

---

## Broadcast (production)

To run the workflow on-chain with real CRE infrastructure:

```bash
cd cre && cre workflow simulate praesagium-resolver --target production-settings --broadcast
```

Use only with production config and proper authorization.

---

## Flow summary

1. **Compute:** User creates market on-chain; closeTime and resolveTime are stored.
2. **Report:** At resolveTime, CRE triggers (e.g. CRON). Workflow calls backend (e.g. `/api/ai/sentiment` with market question or config). Backend returns probability; workflow maps to outcome 0 (No) or 1 (Yes).
3. **Evaluate:** CRE calls `OracleConsumer.oracleCallback(marketId, outcome)` → CREWorkflow.resolveFromOracle → PredictionMarket.resolveMarket. Winners can then call claimPayout.

---

## ABI sync

After changing the contract or recompiling, sync the OracleConsumer ABI to the CRE workflow directory:

```bash
npm run sync:cre-abi
```

This writes `cre/contracts/evm/src/abi/OracleConsumer.abi` (used by the CRE workflow). Contract tests live only in `scripts/test/`.

---

## References

- [Chainlink CRE docs](https://docs.chain.link/cre/getting-started/part-1-project-setup-ts)
- [CRE Simulating Workflows](https://docs.chain.link/cre/guides/operations/simulating-workflows)
- Repo [CRE README](https://github.com/Quantumquirkz/PraesagiumChain/blob/main/cre/README.md)
