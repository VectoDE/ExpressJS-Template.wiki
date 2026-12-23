# Getting started

Requirements: Node.js 22.12 or newer (`.nvmrc` pins 26).

```bash
git clone https://github.com/VectoDE/ExpressJS-Template.git
cd ExpressJS-Template
npm ci
npm run setup          # writes .env with fresh secrets, never overwrites
npm run create-admin   # first administrator
npm run dev
```

The app starts on <http://localhost:8080>. API docs are at `/docs` outside production.

No database server is needed: SQLite is the default. Point `DATABASE_URL` at MongoDB, PostgreSQL, MySQL,
MariaDB, SQL Server or Oracle for anything else.

To look at the UI without creating an account, `npm run preview` starts it with an in-memory database and demo
accounts. See [Configuration](Configuration) for the environment variables.
