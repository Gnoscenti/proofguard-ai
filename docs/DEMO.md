# Ten-minute demonstration

Goal: demonstrate what the repository does today without presenting synthetic records as customer evidence.

## Preparation

```bash
corepack enable
pnpm install --frozen-lockfile
cp .env.example .env
pnpm check
pnpm test
pnpm build
```

Use a local MySQL database and synthetic seed data only. Display “DEMO / SYNTHETIC DATA” in the environment or narration.

## Run of show

| Time | Demonstration | Evidence |
|---|---|---|
| 0:00–1:00 | State the problem and current prototype boundary | README status table |
| 1:00–2:30 | Show architecture and trust boundaries | Threat-model diagram |
| 2:30–4:30 | Browse attestation records and filters | tRPC router plus synthetic database rows |
| 4:30–6:00 | Show guardrails and control views | Schema, router, and control matrix |
| 6:00–7:30 | Export the current compliance summary | `compliance.exportData` response; label as self-generated mapping |
| 7:30–9:00 | Run typecheck and tests | `pnpm check && pnpm test` |
| 9:00–10:00 | Show the proposed signed evidence contract and name open gaps | `evidence/` fixtures and threat-model priorities |

## Do not claim

- that the fixture was emitted by a production gateway;
- that records are immutable or independently verified;
- that a framework mapping constitutes compliance;
- that a blocked action was technically prevented unless target-side enforcement is running;
- that pricing-page SLA, certification, or scale claims have been validated.
