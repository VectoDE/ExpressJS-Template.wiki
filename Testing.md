# Testing

```bash
npm test              # unit and integration tests, in-memory SQLite
npm run test:coverage # with coverage thresholds
npm run test:e2e      # Playwright browser tests (install once with npm run test:e2e:install)
npm run test:perf     # load test of every endpoint with latency budgets
npm run check         # lint, format check, tests and audit, as in CI
```

Details: [docs/testing.md](https://github.com/VectoDE/ExpressJS-Template/blob/main/docs/testing.md) and
[docs/performance.md](https://github.com/VectoDE/ExpressJS-Template/blob/main/docs/performance.md).

CI runs the Jest suite on Node.js 22, 24 and 26 and against MongoDB, PostgreSQL, MySQL, MariaDB, SQL Server and
Oracle, plus browser tests, a Docker build and the security scans.
