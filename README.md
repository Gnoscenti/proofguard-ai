# ProofGuard AI

[![CI](https://github.com/Gnoscenti/proofguard-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Gnoscenti/proofguard-ai/actions/workflows/ci.yml)

ProofGuard AI is an active prototype for making agent behavior inspectable: attestation records, risk tiers, guardrail definitions, human-oversight concepts, and control-mapping views in one TypeScript application.

The repository is intentionally explicit about what exists today and what remains target architecture. It does **not** claim regulatory certification, a completed enforcement gateway, an immutable ledger, or production readiness.

## Current capability

| Capability | Evidence | Status |
|---|---|---|
| React control-plane UI | `client/` | Implemented |
| Typed tRPC queries for attestations, guardrails, controls, and compliance export | `server/routers.ts` | Implemented and unit tested |
| MySQL schema for users, attestations, guardrails, and controls | `drizzle/schema.ts` | Implemented |
| Synthetic seed data for interface development | `server/routers.ts`, `seed-db.mjs` | Implemented; illustrative data only |
| Authenticated Stripe checkout for configured plans | `stripe.createCheckout` in `server/routers.ts` | Implemented; requires provider configuration |
| Agent-facing write/enforcement API | Target architecture | Planned |
| Cryptographic signing and verification of attestations | Target architecture | Planned |
| Durable human-in-the-loop decision workflow | Target architecture | Planned |
| Independently audited compliance evidence | External assurance work | Not available |

## Product boundary

- **ProofGuard** is the governance engine and evidence model.
- **Aegis** is the buyer-facing governance-assurance offer powered by ProofGuard: assessment, control mapping, implementation, and evidence delivery. It is not a second copy of the engine.

See [`docs/PRODUCT.md`](docs/PRODUCT.md) for buyer, offer, pricing, and claim boundaries.

## Architecture

```mermaid
flowchart TD
  UI["React control plane"] --> API["Express + tRPC"]
  API --> DB["Drizzle + MySQL"]
  API --> Billing["Stripe checkout"]
  Agent["Agent enforcement client"] -. planned .-> Gate["Policy decision gateway"]
  Gate -. planned .-> DB
  Gate -. planned .-> HITL["Durable human review"]
```

Solid lines are implemented in this repository. Dotted lines are accepted target architecture.

## Quick start

### Prerequisites

- Node.js 20.19 or newer
- Corepack with pnpm 10.4.1
- MySQL 8 when exercising persistence

```bash
git clone https://github.com/Gnoscenti/proofguard-ai.git
cd proofguard-ai
corepack enable
pnpm install --frozen-lockfile
cp .env.example .env
pnpm check
pnpm test
pnpm build
```

For database-backed development, set `DATABASE_URL`, then run:

```bash
pnpm db:push
pnpm dev
```

The development server prints its bound address at startup. Do not assume the example database, auth, or billing values are suitable for production.

## Repository map

```text
client/                 React control plane
server/                 Express/tRPC application and tests
shared/                 Shared types and error contracts
drizzle/                MySQL schema and generated migrations
evidence/               Illustrative contract fixtures
docs/                   Product, threat-model, control, and demo documentation
.github/workflows/      Reproducible CI checks
```

## Trust documentation

- [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md) — assets, boundaries, threats, and required mitigations
- [`docs/CONTROL_MATRIX.md`](docs/CONTROL_MATRIX.md) — engineering controls and evidence status
- [`evidence/attestation.schema.json`](evidence/attestation.schema.json) — proposed versioned evidence contract
- [`evidence/sample-attestation.json`](evidence/sample-attestation.json) — illustrative fixture, not a production record
- [`docs/DEMO.md`](docs/DEMO.md) — ten-minute reproducible demo
- [`SECURITY.md`](SECURITY.md) — private vulnerability reporting and supported versions

## Engineering rules

- Consequential actions must fail closed when policy evaluation is unavailable.
- A policy verdict must bind to the exact actor, action, inputs, policy version, and time window.
- Human approval must be authenticated, attributable, scoped, and non-replayable.
- Evidence must be append-only or tamper-evident before it is described as immutable.
- Framework mappings are implementation aids, not certifications or legal conclusions.
- Synthetic, mocked, and illustrative evidence is labeled at the point of use.

## License

MIT. See [`LICENSE`](LICENSE).
