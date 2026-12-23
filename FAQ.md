# FAQ

**Which databases are supported?**
SQLite out of the box, plus MongoDB, PostgreSQL, MySQL, MariaDB, SQL Server and Oracle through `DATABASE_URL`.
CI runs the tests against every one of them.

**Which Node.js version do I need?**
22.12 or newer; `.nvmrc` pins 26.

**How do I start?**

```bash
npm ci
npm run setup
npm run create-admin
npm run dev
```

**Where is the documentation?**
In [docs/](https://github.com/VectoDE/ExpressJS-Template/tree/main/docs): configuration, API, security,
deployment, testing and upgrading.

**Is there a live demo?**
Yes: <https://expressjs-template-demo.vectode.workers.dev/> - its data resets every hour.

**How do I report a security issue?**
Privately through <https://github.com/VectoDE/ExpressJS-Template/security/advisories/new>, not in a public issue.

Ask anything else in [Discussions](https://github.com/VectoDE/ExpressJS-Template/discussions).
