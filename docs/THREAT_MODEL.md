# Threat model

Status: living design document for an active prototype. Items marked **required** are not implied to be implemented.

## Scope

ProofGuard aims to sit between an agent's proposed side effect and the system that can execute it. That position makes the policy gateway, approval channel, evidence store, identity layer, and policy-distribution path primary trust boundaries.

```mermaid
flowchart LR
  Agent["Agent / caller"] --> Gate["Policy gateway"]
  Gate --> Target["Side-effecting target"]
  Gate --> Ledger["Evidence store"]
  Reviewer["Human reviewer"] --> Gate
  Policy["Policy publisher"] --> Gate
```

## Assets

- authority to approve, block, or escalate an action;
- agent, user, tenant, and reviewer identities;
- policy definitions and version history;
- action inputs, outputs, hashes, and decision evidence;
- signing, session, billing, and provider credentials;
- customer data contained in plans, traces, and exports.

## Threats and required mitigations

| Threat | Example | Required mitigation | Current evidence |
|---|---|---|---|
| Gateway bypass | Agent calls Stripe directly | Egress restriction plus target-side proof verification | Planned |
| Fail-open outage | Timeout treated as approval | Deny on timeout/error; explicit non-production override only | Planned for enforcement path |
| Verdict replay | Reuse old approval for a new payment | Nonce, action digest, audience, expiry, one-time consumption | Proposed schema fixture |
| Policy rollback | Attacker selects an older permissive policy | Signed versions, monotonic activation, rollback authorization | Planned |
| Reviewer impersonation | Stolen session approves critical action | Strong authentication, role checks, step-up auth, scoped approval | Partial auth foundation only |
| Evidence tampering | Database row edited after execution | Append-only storage, hash chaining/signatures, external anchoring | Planned |
| Cross-tenant read | One customer sees another's traces | Tenant key on every row and query; isolation tests | Not implemented |
| Prompt/payload exfiltration | Secrets written into action plan | Schema minimization, redaction, encryption, retention limits | Planned |
| Synthetic evidence confusion | Seed data presented as live history | Visible labels and separate environments | Documentation control added |
| Billing abuse | User changes checkout plan/amount | Server-owned price identifiers, webhook verification, idempotency | Checkout is server-priced; webhook evidence must be verified |
| Dependency compromise | Malicious package in build | Lockfile, least-privilege CI, dependency review, provenance | Lockfile and CI baseline |
| Denial of service | Expensive export or query flood | Authentication, rate limits, pagination, budgets | Pagination partial; rate limits planned |

## Highest-priority gaps

1. Implement and test a versioned agent-facing decision endpoint.
2. Require authorization for attestation, control, guardrail, and export reads when real customer data is introduced.
3. Add tenant ownership to persisted records before multi-customer use.
4. Bind verdicts to canonical action digests and enforce them at the side-effecting target.
5. Replace ordinary mutable records with tamper-evident evidence before using “immutable” in product claims.
6. Implement durable, expiring, attributable human-review decisions.

## Security test cases

- unavailable gateway returns no executable approval;
- modified action payload invalidates a verdict;
- expired or consumed verdict cannot be reused;
- reviewer cannot approve outside their tenant or role;
- old policy version cannot be selected by a caller;
- export omits data outside the caller's scope;
- seed fixtures are never loaded into a production environment automatically.
