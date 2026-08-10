# Engineering control matrix

This matrix maps product risks to engineering controls and repository evidence. It is not a certification, legal opinion, SOC 2 report, IMDA assessment, or CSA assessment.

| Control | Objective | Implementation | Evidence | Status |
|---|---|---|---|---|
| PG-01 Secure configuration | No committed secrets; explicit runtime contract | `.env.example`, `.gitignore` | CI and repository review | Baseline implemented |
| PG-02 Reproducible verification | Every change typechecks, tests, and builds | GitHub Actions with pinned package manager | `.github/workflows/ci.yml` | Implemented by this change |
| PG-03 Typed persistence | Attestations, controls, and guardrails use defined fields | Drizzle MySQL schema | `drizzle/schema.ts` | Implemented |
| PG-04 Read pagination | Bound attestation list responses | Input validation and max limit | Router unit tests | Implemented |
| PG-05 Write authorization | Only authorized principals create or change evidence | Protected write procedures and role checks | Negative authorization tests | Not implemented |
| PG-06 Tenant isolation | Every record and query is tenant-scoped | Tenant identifiers and database constraints | Cross-tenant tests | Not implemented |
| PG-07 Fail-closed enforcement | No side effect when decision service fails | Deny on timeout/error at gateway and target | Integration/chaos test | Not implemented |
| PG-08 Verdict integrity | Verdict binds actor, action, payload, policy, audience, expiry | Canonical digest and signature | Verification tests and key-rotation runbook | Proposed |
| PG-09 Human accountability | Critical actions require attributable review | Durable approval state, RBAC, step-up auth | Approval audit tests | Not implemented |
| PG-10 Tamper evidence | Post-decision modification is detectable | Append-only log plus chained/signature digest | Independent verification command | Not implemented |
| PG-11 Evidence labeling | Synthetic data cannot be mistaken for live evidence | Labels in README, fixtures, and UI | Documentation review | Partial |
| PG-12 Vulnerability handling | Researchers have a private reporting path | Security policy | `SECURITY.md` | Implemented by this change |

## Framework crosswalk method

When mapping to an external framework:

1. cite the framework version and exact control text in a licensed working paper;
2. map each requirement to one or more internal controls;
3. attach repository, configuration, test, or operational evidence;
4. assign an owner and review date;
5. record gaps without converting partial evidence into a pass;
6. obtain qualified independent review before publishing assurance claims.
