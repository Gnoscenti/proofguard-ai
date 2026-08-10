# Contributing to ProofGuard

## Development setup

```bash
corepack enable
pnpm install --frozen-lockfile
cp .env.example .env
pnpm check
pnpm test
pnpm build
```

MySQL is required only for database-backed flows. Unit tests must not require production credentials or external services.

## Change standard

- Keep policy decisions deterministic and independently testable.
- Validate all data at the trust boundary with explicit schemas.
- Add a regression test for every defect.
- Treat new write routes, exports, approval flows, and billing changes as security-sensitive.
- Update the threat model and control matrix when a trust boundary changes.
- Label fixtures as illustrative and never use generated data as proof of production performance.

Pull requests must state the problem, root cause, security impact, validation commands, limitations, and rollback path.
