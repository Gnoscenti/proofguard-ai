# Security policy

## Supported versions

ProofGuard is an active prototype. Security fixes are applied to the default branch; no production-support or SLA claim is made by this repository.

## Report privately

Do not open a public issue containing a vulnerability, credential, private record, or exploitable configuration. Use GitHub private vulnerability reporting when available, or establish a private channel with the repository owner through their GitHub profile.

Include the affected commit, component, preconditions, minimal reproduction, impact, and proposed mitigation. Remove real secrets and personal data.

## Security invariants

- Policy evaluation for a consequential action must fail closed.
- Authentication and authorization are required for writes, approvals, exports containing sensitive data, and administrative operations.
- Attestation identifiers are not authorization tokens.
- Approval decisions must be bound to one action digest and expire.
- Secrets are loaded from the environment or an approved secret manager, never committed.
- Logs and fixtures must not contain credentials, tokens, personal data, or customer payloads.

See [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md) for current gaps and required controls.
