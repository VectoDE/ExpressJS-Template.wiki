# Configuration

Settings come from environment variables; `npm run setup` writes a `.env` with random secrets and never
overwrites an existing one.

- Full list and defaults:
  [docs/configuration.md](https://github.com/VectoDE/ExpressJS-Template/blob/main/docs/configuration.md)
- Example file:
  [.env.example](https://github.com/VectoDE/ExpressJS-Template/blob/main/.env.example)
- Database: `DATABASE_URL` (`sqlite:...` by default, or `mongodb://`, `postgres://`, `mysql://`,
  `mariadb://`, `mssql://`, `oracle://`). `MIGRATION_DATABASE_URL` is optional for a separate migration account.
- Production refuses placeholder secrets and requires `APP_URL`, `SMTP_URL` with TLS, and real secrets.

Keep `.env` out of git; it is ignored already.
