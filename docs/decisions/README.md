# Architecture and product decisions

This directory contains numbered Architecture Decision Records (ADRs) and material product/domain decisions.

## Conventions

- Number ADRs sequentially: `0001-short-title.md`.
- Use the [ADR template](ADR-TEMPLATE.md) when creating a new decision.
- Keep each ADR focused on one material decision.
- Record status, date, context, options considered, decision, rationale and consequences.
- Accepted ADRs are historical records. Supersede them rather than silently rewriting the decision.
- Link related requirements and domain documents.

## Decisions

| ADR | Decision | Status |
|---|---|---|
| [0001 — Educational safety boundary](0001-educational-safety-boundary.md) | Paynex is a simulation-only educational application | Accepted |
| [0002 — Financial source of truth](0002-financial-source-of-truth.md) | Authoritative financial records are durable and transactional; derived views are non-authoritative | Accepted as a design constraint |
