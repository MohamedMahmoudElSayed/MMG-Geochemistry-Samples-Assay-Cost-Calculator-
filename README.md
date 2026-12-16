# MMG V4 (Stage 1 technical preparation)

This is the V4 tree prepared ahead of repository access. It is **not deployed, not
published, and not connected to any service**. It holds the parts of Stage 1 that can
be written and proved without provisioning anything: the tenant authorisation model,
password and token handling, session cookies, the three price states with RFQ
handling, the CSV candidate mapper with source references, the database schema with
row-level security, and the service and worker entry points.

What is here is a scaffold, and it says so. Routes other than `/healthz` answer 501.
OCR adapters throw until Tesseract is in the worker image and cloud credentials are
configured. The integration layers that need Postgres, object storage or a browser
are not executed in this environment and are not reported as passing.

## Layout

- `src/auth/` password hashing (scrypt), single-use tokens, session cookies
- `src/tenant/guard.ts` deny-by-default authorisation, including support grants
- `src/catalogue/price-state.ts` the three price states; a missing price is RFQ, never zero
- `src/ingest/csv-map.ts` CSV mapping with sheet and row references, flags, activation gate
- `src/index.ts` API entry point and `/healthz`
- `src/worker.ts` extraction worker entry point and OCR adapters
- `db/migrations/0001_init.sql` schema, append-only audit table, row-level security
- `docker-compose.yml`, `Caddyfile`, `Dockerfile` the intended single-host topology

## Run the checks

```bash
npm install
npm run typecheck
npm test
```

`npm test` compiles with `tsc` and runs the unit layer with `node --test`.

## What is deliberately not here yet

API routes, database access, the extraction pipeline, OCR, the comparison engine, the
customer and co-branded export variants, and every browser test. They arrive with
Stage 1 to Stage 6 once the owner has reviewed the package and the repository exists.

## Security notes

- No secret is in this tree; `.env.example` names the variables and nothing else.
- Sessions are opaque random tokens in HttpOnly, SameSite cookies; nothing about the
  user travels in the cookie.
- Authorisation is deny-by-default, and an administrator needs a live, scoped grant
  from the customer to read their data.
- The audit table refuses UPDATE and DELETE.
- Tenant isolation is enforced twice: by the API and by row-level security.

## Manifest

`MANIFEST.sha256` lists every file with its SHA-256, so the tree can be compared
against what was reviewed before it is committed anywhere.
