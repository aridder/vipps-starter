# Vipps Starter repository guide

This is the canonical repository guide for humans, Codex, and Claude Code.
Read it before changing behavior. `AGENTS.md` is intentionally only a pointer
to this file.

## Development contract

Use Node 26. A clean checkout becomes runnable with:

```bash
./scripts/dev setup
```

The command creates a local-only `.env` when missing, reuses a warm PostgreSQL
on an automatically assigned loopback port, installs the exact lockfile,
migrates, and seeds. It is idempotent and refuses to migrate when an existing
`.env` points anywhere except the repository-owned local database.
`./scripts/dev` selects the pinned Node runtime before it starts npm, so the
caller's global Node version is irrelevant.

Use the smallest reliable signal:

1. `./scripts/dev test -- path/to/file.test.ts` for one unit surface.
2. `./scripts/dev check` for typecheck, lint, and all unit tests.
3. `./scripts/dev e2e` for UI and user flows; inspect `screenshots/`.
4. `./scripts/dev verify` for the CI-equivalent core gate: check,
   and build.

CI runs `verify` and e2e as separate profiles. Tests must not
depend on public provider endpoints; stub them or point them at a closed local
address.

Development and e2e reuse the repository's warm Docker PostgreSQL service on
an automatically assigned loopback port. Normal test loops never install host
PostgreSQL, stop the server, remove its container, or delete its image.

`npm run review:ui` is the human-review alias for the Playwright profile. Pull
requests publish its screenshots inline and retain the HTML report as an
artifact for 14 days. Its default server port is derived from the package name
so generated apps can run visual review concurrently; `E2E_PORT` overrides it.

## Architecture map

```text
src/
  app/                 Next.js App Router pages (client components use `api`)
    api/
      trpc/…           tRPC HTTP handler
      vipps/webhook/   Vipps webhook, HMAC-checked
      cron/charges/    subscription renewal, CRON_SECRET-protected
  server/
    auth.ts            Auth.js: Vipps Login and development login
    db.ts              Prisma client singleton
    vipps.ts           ePayment and shared token/headers/MSN
    vipps-recurring.ts recurring agreements and charges
    vipps-webhooks.ts  webhook registration/deletion/signature verification
    payments.ts        authoritative payment status sync
    agreements.ts      subscription status sync and charge engine
    notify/            in-app plus email/SMS/push provider stubs
    api/
      trpc.ts          context, roles, public/protected/admin procedures
      root.ts          router registry
      routers/         product routers
  lib/
    features.ts        environment-driven feature flags
    labels.ts          enum-to-UI label maps
```

The Prisma model lives in `prisma/schema.prisma`. `app.yaml` is the read-only
product-module contract used by `app-plattform`; keep it aligned with installed
capabilities and runtime defaults. It must remain cloud-neutral and contain no
secrets or deployed resource identifiers. See `docs/MODULES.md`.

## Conventions

- Add application API surface as tRPC procedures, not REST routes.
- `protectedProcedure` adds `ctx.userId`; `adminProcedure` requires ADMIN or
  OWNER for the active `ctx.orgId`.
- Gate optional capability through `src/lib/features.ts`; clients read
  `api.meta.features`.
- Payment truth comes from authenticated Vipps status fetches
  (`syncPaymentStatus` / `syncAgreementStatus`). Webhooks and redirects are
  triggers, never proof of payment.
- Use the pinned local Prisma v6 binary through `npx prisma`. To regenerate an
  initial migration offline, use `prisma migrate diff --from-empty
  --to-schema-datamodel prisma/schema.prisma --script`.
- Match surrounding style: two-space indentation, named exports, English UI.

## Common recipes

- New API procedure: add it to the relevant `src/server/api/routers/*.ts` and
  register a new router in `root.ts` when needed.
- New page: add `src/app/<name>/page.tsx`, call `api.*`, and add a role/flag
  aware link to `src/components/Nav.tsx`.
- Product illustration: use `ProductIllustration` from
  `src/components/illustrations`. Choose a semantic scene and replace its
  labels; do not introduce decorative AI-generated raster art when the
  code-native engine can explain the same relationship.
- New model: edit `prisma/schema.prisma`, create a migration, and regenerate
  Prisma. Keep tenant-optional relations optional.
- Remove the demo: delete `Item`, its router, and `/items`, then migrate.

## Guardrails

- Never commit secrets. `.env` stays ignored.
- Never bypass authenticated payment status or webhook signature checks.
- Do not hand-edit `.next/` or generated Prisma output.
- Keep changes scoped. Work on a branch; commit and push only when asked.
- Authentication, payment, tenant, role, and migration changes require
  focused regression tests.

## Review rules

- Flag `app.yaml` entries that disagree with installed code or feature
  defaults.
- Flag paths that trust payment, subscription, tenant, or role state from
  client input, redirects, or webhooks.
- Flag high-severity production dependency vulnerabilities and changes that
  weaken authentication, webhook verification, or tenant isolation.

## References

- `docs/AGENT_WORKFLOW.md` — feedback-loop rationale
- `docs/VIPPS.md` — payments, subscriptions, onboarding, and webhooks
- `docs/MODULES.md` — product-module contract
- `docs/ILLUSTRATIONS.md` — shared code-native illustration language
- `README.md` — stack and product overview

## GitHub CI cost policy (2026-11-29)

Heavy pull-request checks are opt-in: set repository variable `CI_AUTOMATIC=true`
to restore them. Choose local checks by risk; see the testing and publication policy below.
A skipped GitHub check is not evidence that tests passed. Main-branch deployment
checks and deployment dependencies remain in place. Manual workflow dispatch can
run checks; existing deployment conditions still apply and may deploy on main.
Scheduled app verification is removed. Visual and persona reviews in the main
workflow require manual dispatch or the opt-in variable; explicit visual-review
label workflows remain available. This policy supersedes earlier automatic PR
CI cadence descriptions in this guide.

## Testing and publication policy (2026-11-29)

Use the smallest reliable check after a meaningful batch of changes. Run targeted
tests first; use `./scripts/dev check` when shared code or type boundaries need it.
Full `./scripts/dev verify` is reserved for broad runtime, build/dependency,
database, authentication/payment changes or insufficient targeted coverage.
Do not repeat full testing after every commit, push or review correction. Pure
documentation/configuration corrections need their relevant checks, not the whole
application suite. Report exactly what ran, failed or was skipped; local checks
and a light PR status are not full CI evidence. Keep focused regression tests and
review for security and data boundaries.

Merge does not publish. Publication is requested manually and runs the full gate
on the same commit before deployment; do not dispatch a duplicate full CI run
first. Existing environment, identity, migration and health gates still apply.

<!-- execution-policy:start -->
Read [the shared execution policy](docs/EXECUTION-POLICY.md) before choosing
checks or publishing. It supersedes older test-frequency and automatic-publication
instructions; local safety invariants and release gates still apply.
<!-- execution-policy:end -->
