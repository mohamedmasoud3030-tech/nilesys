# Trial quickstart (first client, local or staging, no real data)

Every command below was run on main f240ee8 (see `docs/STATUS.md` for the verified numbers).
For production variables, backup and rollback, use `docs/COMMERCIAL_RELEASE_READINESS.md` §2-§5.

## 1. Try it with demo data (2 minutes, nothing to configure)

```bash
npm ci
PORT=3000 NILE_PGLITE_DIR=/tmp/nile-trial npm run api:dev   # demo tenant, in-process database
```

Open `http://localhost:3000/pos`. Demo accounts come from `engines/platform/src/demo-seed.ts`
and exist only in development. Use a fresh `NILE_PGLITE_DIR` for each rehearsal.

## 2. Check that everything works before showing a client

```bash
npm run typecheck
npm test            # 342 pass, 33 PostgreSQL-only tests skip without a database
npm run test:pg     # the whole suite on a disposable PostgreSQL, nothing skipped
npm run test:browser   # real-browser cashier flows; start the API first (header of tools/ui-pos.mjs)
```

## 3. Set up a real trial client (empty shop, no demo accounts)

Follow `docs/COMMERCIAL_RELEASE_READINESS.md` §2 (`npm run api:provision`) with `NODE_ENV=production`.
The server refuses to start in production if `NILE_SEED_DEMO=1` is set.
Then run once: open a shift, one sale, one refund, close the shift, check the daily report.

## 4. Before the client touches it

- Take a database backup and rehearse a restore (§5 of the readiness doc).
- Run `npm run api:audit-demo` against the target database; it only reads.
- Confirm hosting settings by hand. Nothing in this repo deploys itself except what the host is linked to.
