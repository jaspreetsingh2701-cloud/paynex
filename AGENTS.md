# AGENTS.md — Paynex

## Mission

Build Paynex as an educational banking and payment system that demonstrates sound backend and distributed-systems engineering. This is a learning capstone, not a real banking product.

## Mandatory workflow

1. Read this file, README, and all relevant documents under `docs/` before making changes.
2. Read accepted ADRs before selecting dependencies, communication patterns, service boundaries, persistence, or infrastructure.
3. Propose and document material decisions before implementation. Include alternatives, trade-offs, security, cost, licensing, operations, and migration implications.
4. Do not silently expand scope or convert a proposed design into an accepted decision.
5. Do not start application scaffolding or business-logic implementation during the documentation/discovery phase.
6. Keep changes small, testable, reviewable, and documented.

## Financial safety and correctness

- Use synthetic accounts, identities, and transactions only.
- Never connect to real customer accounts or production payment rails.
- Never store card verification values, full payment credentials, passwords in plaintext, or secrets in source control.
- Treat money as a precise domain value; never use binary floating-point for monetary arithmetic.
- Define currency, scale, rounding, and validation rules explicitly.
- Design financial history as durable, auditable records. Do not treat a mutable cached balance as the only record of value.
- Consider double-entry accounting, atomicity, idempotency, concurrency, reconciliation, and auditability before implementing transfers or payments.
- Avoid claiming PCI DSS, banking-regulatory, or production compliance. Document that the project is educational.

## Distributed-systems expectations

- Do not introduce microservices merely for fashion. First document domain boundaries and the educational reasons for distribution.
- For every remote interaction, consider timeouts, retries, idempotency, failure handling, and observability.
- Distinguish synchronous request/response from asynchronous event processing.
- For multi-step business processes, compare saga, orchestration, choreography, and simpler alternatives.
- For event publication consistency, evaluate an outbox approach before implementation.
- Assume messages may be duplicated, delayed, or delivered out of order unless the chosen technology guarantees otherwise.
- Define ownership of data and avoid shared-database coupling between independently deployed services unless explicitly justified.

## Engineering and operations

- Prefer open-source/free tooling where feasible and verify current licences and terms before adoption.
- Use supported runtime versions and pin dependency versions deliberately.
- Apply least privilege, secure defaults, input validation, and safe error handling.
- Add automated tests at appropriate unit, integration, contract, and end-to-end boundaries.
- Make services observable through structured logs, metrics, traces, and correlation identifiers where appropriate.
- Never commit secrets, credentials, personal data, or generated build artifacts.

## Required completion report

Summarize changed files, behavior, architecture implications, tests/checks actually run, skipped checks, and known limitations. Never state that code was tested when it was not.
