# ADR 0002: Financial source-of-truth principle

- **Status:** Accepted as a design constraint; detailed ledger design remains open
- **Date:** 2026-12-10

## Context

Caches, search indexes, and read models can improve performance and discovery, but their update timing and failure modes make them unsuitable as the sole authority for financial value.

## Decision

The authoritative representation of financial transactions and balances must be durable, transactional, auditable, and reconciliable. PostgreSQL is the leading relational-database candidate for this role, but its final adoption and the exact ledger model require a separate technology and domain decision. Redis and search indexes, if adopted, are derived/non-authoritative components and must not become the sole source of truth for money.

## Consequences

- Define ledger and balance invariants before schema implementation.
- Document how derived views are rebuilt and reconciled.
- Design idempotency and concurrency rules around authoritative persistence.
- Search and analytics may be eventually consistent and must be labeled accordingly.
