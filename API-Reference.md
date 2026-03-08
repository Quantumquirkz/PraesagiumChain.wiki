# API Reference

Backend base URL: `http://localhost:4000` (local) or your deployed URL. All POST/PATCH requests use `Content-Type: application/json`.

---

## Health and metrics

| Method | Path | Description |
|--------|------|--------------|
| GET | `/health` | Liveness — `{ "ok": true }` |
| GET | `/api/metrics` | Prometheus-style metrics |

---

## Markets

| Method | Path | Query / Body | Description |
|--------|------|--------------|-------------|
| GET | `/api/markets` | `page`, `limit`, `status` | List markets (paginated) |
| GET | `/api/markets/stats` | — | Global stats (total, open, resolved) |
| GET | `/api/markets/:id` | — | Single market by ID |
| POST | `/api/markets` | CreateMarketRequest | Create market (mirror to DB) |
| PATCH | `/api/markets/:id/status` | `{ "status": "..." }` | Update status |
| POST | `/api/markets/:id/prediction` | PredictionView | Store prediction |
| GET | `/api/markets/:id/predictions` | `limit` | List predictions |
| POST | `/api/markets/:id/ai/predict` | `{ "text": "..." }` | AI prediction for market |
| POST | `/api/markets/conditional` | ConditionalMarketRequest | Create conditional market |
| GET | `/api/markets/:id/conditions` | — | List conditions |
| GET | `/api/markets/chain/:on_chain_id` | — | Market by on-chain ID |
| GET | `/api/markets/:id/stream` | — | SSE stream for market updates |

---

## AI and prediction

| Method | Path | Body | Description |
|--------|------|------|--------------|
| POST | `/api/ai/sentiment` | `{ "text": "..." }` | Sentiment → probability, sentiment_score, provider |
| POST | `/api/predict` | `{ "time_series": [...] }` | PHPE time-series prediction |
| POST | `/api/predict/hybrid` | Hybrid body (time_series, sentiment_text, binance_symbol, etc.) | Fused PHPE + sentiment + price |
| POST | `/api/markets/:id/ai/analysis` | Optional sentimentText, binanceSymbol | AI analysis + description for market |

---

## Resolution (for CRE)

| Method | Path | Query | Description |
|--------|------|-------|-------------|
| GET | `/api/price/above` | `symbol`, `threshold`, `source` | Outcome 0/1 if price ≥ threshold |
| GET | `/api/weather/rained` | `lat`, `lon`, `date` | Outcome 0/1 precipitation |
| GET | `/api/sports/winner` | `fixture_id`, `winner_team` | Outcome 0/1 match winner |
| POST | `/api/resolve/evaluate` | — | CRE resolution evaluation |

---

## Reputation and data

| Method | Path | Description |
|--------|------|--------------|
| GET | `/api/reputation` | List reputation entries |
| GET | `/api/reputation/:address` | Creator reputation by address |
| GET | `/api/sources` | List data sources |
| GET | `/api/sources/fetch` | `source`, `symbol?`, etc. | Fetch live data |
| GET | `/api/feeds/price` | `feed` | Chainlink feed price |

---

## Private markets

| Method | Path | Description |
|--------|------|--------------|
| POST | `/api/markets/private/register` | Register private market (body: access key request) |
| GET | `/api/markets/private/access` | Validate access key (query: `key`) |

---

## Auth (SIWE)

| Method | Path | Description |
|--------|------|--------------|
| POST | `/api/auth/challenge` | Get SIWE challenge (nonce) |
| POST | `/api/auth/verify` | Verify signature, return JWT |

---

## Admin

| Method | Path | Description |
|--------|------|--------------|
| DELETE | `/api/admin/clear-markets` | Clear all markets (dev only) |

---

## Example: sentiment

```bash
curl -X POST http://localhost:4000/api/ai/sentiment \
  -H "Content-Type: application/json" \
  -d '{"text":"Bitcoin is going to reach 100k this year"}'
```

## Example: hybrid prediction

```bash
curl -X POST http://localhost:4000/api/predict/hybrid \
  -H "Content-Type: application/json" \
  -d '{"sentiment_text":"ETH bullish","binance_symbol":"ETHUSDT","use_chainlink_price":true}'
```

Full request/response shapes are in the repo [README API Reference](https://github.com/Quantumquirkz/PraesagiumChain#api-reference).
