# Testing

How to run tests and quality checks.

---

## Contract tests (Hardhat)

```bash
npm test
```

Runs Hardhat tests from `scripts/test/` (e.g. market creation, bet placement, resolution, payout claiming, access control). Requires no local node if tests use the built-in Hardhat network.

---

## Backend tests (Rust)

Requires PostgreSQL (e.g. `docker compose up -d` and `DATABASE_URL` in `.env`).

```bash
npm run test:backend
```

Or from the backend directory:

```bash
cd backend-rust && cargo test
```

Covers API responses, PHPE output, cache, errors, and integration. Some tests are skipped if `DATABASE_URL` is not set.

---

## Run all tests

```bash
npm run test:all
```

Runs contract tests then backend tests.

---

## Lint and audit

| Command | Description |
|---------|-------------|
| `cd backend-rust && cargo clippy -- -D warnings` | Rust linter (CI uses this) |
| `cd backend-rust && cargo fmt` | Format Rust code |
| `cd frontend && npm run lint` | ESLint for Next.js |
| `npm run audit` | `npm audit` + `cargo audit` (optional; CI runs npm audit) |

---

## CI

GitHub Actions (`.github/workflows/deploy.yml`) on push to `main`:

- Contract tests
- Frontend install, lint, build
- Backend: Clippy, tests (with Postgres service), cargo audit

See the [repository Actions tab](https://github.com/Quantumquirkz/PraesagiumChain/actions).
