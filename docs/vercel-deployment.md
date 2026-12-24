# Vercel deployment assessment and runbook

## Current decision

**Do not deploy the complete scanner workflow to Vercel as-is.** The current implementation is a persistent-process design, not a stateless serverless design.

The repository's existing deployment guide recommends a persistent Railway service for Next.js plus Git/static analysis. This document records what would be required to introduce Vercel safely.

### Why a direct Vercel deployment is not production-ready

1. `src/scanner/session.ts` stores scan sessions in a process-local `Map`. Rescan, explain, and patch routes require that session to exist in the same process.
2. `src/scanner/repo/clone.ts` starts a system `git` process and clones repositories into the operating system temporary directory.
3. `src/scanner/repo/walk.ts` and the scanner read those local cloned files after the initial request. Vercel instances are not a durable shared workspace; later requests can execute in another instance.
4. `src/ai/cache.ts` writes to a local `.shipcheck-cache` directory. That cache is an optimization only and must not be treated as durable storage.
5. A serverless request may be terminated while a clone/scan is still running. A timeout response alone does not provide a durable job lifecycle or safe retry semantics.

A successful `next build` would prove that the Next.js application compiles; it would **not** prove that clone → scan → explain → patch → rescan works reliably across serverless instances.

## Recommended production topology

- **Vercel:** Next.js UI, authentication callback, dashboard, report pages, and short request/response APIs that do not require a live cloned workspace.
- **Persistent worker service:** Git clone, static analysis, AI explanation/patch orchestration, and deterministic rescans. Use a durable job queue and explicit job states.
- **Supabase:** Auth and PostgreSQL report/job metadata. Keep service-role credentials server-only.
- **Object storage or worker-local short-lived workspace:** only if required for source snapshots; enforce TTL and deletion. Do not persist cloned source repositories by default.

The worker must expose authenticated, narrowly scoped operations. Verify caller identity, validate scan/job ownership, rate-limit public scan submission, and never accept arbitrary shell commands or execute cloned repository code.

## Required engineering work before Vercel is production-safe

- Replace process-local scan sessions with durable scan/job records. Persist ownership, status, timestamps, report data, and worker workspace references.
- Move clone/scan/rescan operations to a persistent worker. A queue should support retries, cancellation, concurrency limits, and stale-job cleanup.
- Replace direct filesystem dependencies in explain/patch/rescan with worker operations or a securely managed workspace abstraction.
- Make cache optional and non-authoritative; use a shared cache only if its operational cost is justified.
- Add request rate limits and abuse controls for unauthenticated public scans. Add repository size, file count, source byte, timeout, and per-user concurrency limits at the worker boundary.
- Verify Supabase migrations `001_init.sql` and `002_auth_hardening.sql` against a fresh production project. Test RLS and service-role access independently.
- Configure production Supabase Site URL and exact redirect URL: `https://YOUR_VERCEL_DOMAIN/auth/callback`.
- Configure Vercel environment variables for Preview and Production separately:
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
  - `SUPABASE_URL` (server-only)
  - `SUPABASE_SERVICE_ROLE_KEY` (server-only; never prefix with `NEXT_PUBLIC_`)
  - AI provider and key only if AI explanations are enabled.
- Add a server-only worker base URL and service-to-service authentication secret when the worker integration is implemented.
- Verify the production build, auth flows, API health, ownership isolation, report sharing/expiry, and all scan lifecycle operations in a real deployed environment.

## Safe deployment sequence

1. Create a Supabase production project and apply both migrations.
2. Deploy the worker to a persistent container platform and configure its secrets, resource limits, health check, and job queue.
3. Implement and test the Next.js-to-worker integration before exposing scan/rescan/explain/patch actions.
4. Import this repository into Vercel; set the root directory to the repository root and use the standard Next.js build command `npm run build`.
5. Add environment variables separately for Preview and Production. Do not commit secrets or put service-role keys in client-exposed variables.
6. Set Supabase Auth Site URL and callback allowlist to the exact Vercel production domain.
7. Deploy a Preview first. Verify sign-up, sign-in, sign-out, password reset, MFA (if enabled), report access isolation, and all worker-backed scan flows.
8. Promote to Production only after those checks pass. Verify `/api/health` and run a controlled scan against a public test repository.

## Current repo checks

A GitHub Actions workflow is being added on a separate branch to run:

- `npm ci`
- `npm run lint`
- `npx tsc --noEmit`
- `npm test`
- `npm run build`

The workflow is a CI gate, not a deployment. Its first run must be reviewed for actual results. No production credentials are needed for the static build step; placeholder values are used only in the CI environment.

## Go/no-go

- **Vercel UI-only preview:** reasonable after CI passes and Supabase preview configuration is available, provided scan lifecycle actions are disabled or clearly routed to a worker.
- **Full public scanner on Vercel alone:** no-go until the process-local session and filesystem architecture is removed.
- **Full production scanner with Vercel + worker + Supabase:** viable after the integration and end-to-end tests above pass.
