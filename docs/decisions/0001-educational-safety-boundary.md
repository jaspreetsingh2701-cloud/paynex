# ADR 0001: Educational financial-system boundary

- **Status:** Accepted
- **Date:** 2026-12-10

## Context

A banking/payment capstone can look like a real financial product. Connecting it to real funds or credentials would introduce safety, legal, security, and compliance risks that are outside the purpose of the learning project.

## Decision

Paynex is an educational simulation only. Use synthetic identities, synthetic account data, and simulated or sandbox provider interactions. Do not connect real customer funds, real payment rails, or production financial credentials. Do not claim production banking or regulatory compliance.

## Consequences

- Tests and demos must use synthetic data.
- External integrations must be sandboxed or simulated.
- Documentation and UI must make the educational scope clear.
- Security and financial correctness remain important learning objectives even though real funds are excluded.
