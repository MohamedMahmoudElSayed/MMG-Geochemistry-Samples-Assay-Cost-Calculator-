# MMG V4 Stage 1: architecture package (handoff copy)

Prepared 15 December 2026 against the owner's direction of the same date ("Option A, no Supabase").
Hosted package: https://files.instinct.com/u4m62pcg7un1-mmg-v4-stage-1-architecture-and
Prepared tree: mmg-v4-stage1-tree.zip (24 files, manifest hash below)

Nothing provisioned, subscribed, published or deployed. The five Stage 1 questions are closed and are not repeated anywhere in this package.

## 1. What replaces Stage 0

- Hosting: Option A, no Supabase. No Supabase component remains: not database, not auth, not storage, not functions. Every component is independent, with a named alternative and a price.
- Accounts: owner-approved, no open sign-up, private workspaces, separated roles.
- Auth: email and password with verification, reset, magic-link fallback, secure sessions, role-based authorisation, built into the API.
- Domain: deferred; only email delivery and the customer address wait on it.
- Repository: separate private V4 repo; V1.1.2 kept as reference baseline. Cannot be created without a credential (section 6).

## 2. Architecture

- Edge and TLS: Caddy on the host, automatic certificates, HTTPS only, security headers, size and rate limits on sign-in.
- Frontend: the existing V1.1.2 app served as static files by the same host.
- API: one Node 22 TypeScript service; tenant from the session, never the request body.
- Database: PostgreSQL 16 on the host; tenant column on every tenant-owned table; row-level security behind API checks; append-only audit table.
- Object storage: Cloudflare R2, per-tenant prefixes, immutable originals with SHA-256, short-lived signed links, no public bucket; also holds backups.
- Queue and worker: Postgres-backed queue plus a separate worker process for extraction and OCR.
- Auth: scrypt hashes, opaque session tokens in HttpOnly/Secure/SameSite cookies, single-use tokens with purpose and expiry, roles checked per request.
- Email: transactional provider once a domain exists; local outbox until then.
- OCR: Tesseract in the worker; cloud adapter behind a per-tenant monthly page cap, off by default.
- Backups: nightly dump plus WAL archiving to R2, 30-day retention, restore rehearsed before customer data.
- Monitoring: uptime check, error log on host, daily summary. Secrets: one environment file, nothing in the repo.

## 3. Options and unit prices (read from provider pages, 15 December 2026)

- Server: DigitalOcean 1 GB $6, 2 GB $12, 4 GB/2 vCPU $24, 8 GB/4 vCPU $48 per month. Hetzner cheaper at entry (about EUR 5.49), fewer regions.
- Frontend: same host (included); Cloudflare Pages or Netlify free tiers as alternatives.
- API runtime: container on the host (included); platform services typically $7-25 per service per month with sleep on free tiers.
- Database: on the host (included) with backups; Neon Launch about $16/month at low load ($0.106/compute-hour, $0.35/GB-month); free tier suspends when idle.
- Storage: R2 $0.015/GB-month, 10 GB free, no egress, rising to $0.0185 for new subscriptions from 1 Jan 2027; Backblaze B2 alternative, first 10 GB free, free egress up to 3x stored.
- Worker: second container on the host (included); second $6 server for isolation.
- Email: free tier at low volume, about $20/month when volume grows; needs an approved domain.
- OCR: Tesseract free on the worker; cloud tables $0.015/page; cloud text OCR $1.50 per 1,000 pages.

## 4. Monthly operating cost, three sizes

1. Staging, internal only: about $12/month (2 GB server; storage inside free allowance; local outbox; OCR on worker).
2. First customers, ~20 customers and 2,000 pages/month: about $25-52/month ($24 server, ~$0.25 storage, $0-20 email, $0-7.50 cloud OCR).
3. Growth, ~100 customers and 20,000 pages/month: about $71-371/month ($48 server, ~$2.85 storage, $20 email, $0-300 OCR; managed database adds $16-70 if taken).

OCR is the only cost that can surprise: 20,000 table pages in the cloud is about $300/month, 100,000 is about $1,500. Hence the cap is an acceptance criterion, not a setting.

## 5. Acceptance criteria and test baseline

44 acceptance criteria (AC-01 to AC-44) covering accounts and isolation, catalogues and editions, ingestion and approval, optional comparison, quotation engine, branding and exports, and access and layout.

Test layers with targets: L1 unit 120+, L2 API and authorisation 80+, L3 tenant isolation 40+, L4 ingestion fixtures 60+, L5 export integrity 20+, L6 browser end to end 60+, L7 security 25+, L8 V1.1.2 regression (the existing 98 assertions unchanged). Total target 400+ assertions, each layer reported separately. No figure from the other repository appears anywhere.

Gates: Gate 1 L1-L3 green with auth end to end and isolation proven; Gate 2 catalogue and editions; Gate 3 ingestion and approval with OCR measured; Gate 4 comparison and calculation parity; Gate 5 branding and exports including Arabic; Gate 6 full suite and staging readiness.

Evidence rules: every run writes a result file with layer, counts, fixture hashes and tree hash; every claim quotes a run; a failing test is reported, never deleted or weakened; a layer that could not run is listed as not executed with the reason.

## 6. What must be authorised, and what I cannot do

- Monthly ceiling: pick a number from section 4.
- Host and region: DigitalOcean Frankfurt or Hetzner Nuremberg (EU data residency).
- Paid accounts: a server and an R2 bucket are the only two places money starts.
- Private repository and one credential: owner creates the private repo and adds a deploy key I generate, or issues a fine-grained token limited to that repository. Until then the change record is the manifest (hash per file), not commit history.
- Domain: when ready; needed before real verification email.

## 7. Where the direction cannot be met as written

1. Private V4 repository: no credential exists to create it, add a deploy key or push.
2. One HTTPS customer link with public deployment blocked and the domain deferred: staging needs an address. Options are IP with self-signed certificate, SSH tunnel only, or a temporary host-provided hostname with an IP allowlist. Each touches a public address; owner's ruling required.
3. Email verification and reset without a domain: tokens can be issued and captured locally, but no real customer can receive mail until a domain with sender authentication exists. Those criteria will be reported as not executed, not passed.
4. No paid infrastructure and free tiers: free tiers suspend, sleep or expire; they are staging conveniences, not a production promise.
5. ALS, SGS, Intertek and Bureau Veritas catalogues: still no authorised brochures; the architecture can import, store and review them, and will not invent prices.
6. "Preserve the existing V4 baseline": no V4 code exists yet. Read as the V1.1.2 suite becoming the regression layer, with the V4 baseline starting at zero.
7. Change and audit records in the repository: assumes a reachable repository (see item 1).

## 8. The tree prepared today

24 files, no secret, `MANIFEST.sha256` = 026b9f20ef79a6006595316366b13ec090cf826cd0f1b384c86a278eaa2c871d.

Executed here: `npx tsc --noEmit` clean in strict mode; `node --test` 26 tests, 26 passed, 0 failed, 75 assertions. Covers deny-by-default authorisation with time-limited support grants, scrypt hashing and timing-safe verification, single-use tokens with purpose and expiry, session cookie attributes, the three price states with RFQ handling, CSV candidate mapping with source references and the activation gate, the health route and security headers, and the cloud OCR page cap.

Written and not executed here (no Postgres, no containers in this environment): the schema with row-level security, the compose topology, the Caddy configuration, and every route other than `/healthz`. They are reported as not executed.

Run it: `npm install && npm run typecheck && npm test`.
