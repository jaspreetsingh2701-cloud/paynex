# Paynex

Paynex is a learning-oriented banking and payment platform built as a practical software-engineering capstone. It is intended to evolve through exercises in Bytewise, the companion learning platform.

## Product purpose

Paynex provides a realistic domain for learning backend engineering, transactional data modeling, API design, security, asynchronous processing, distributed systems, testing, observability, and deployment.

## Learning and safety boundary

Paynex is an educational project. It must not be represented as production banking infrastructure or connected to real customer funds, live payment rails, or real financial credentials. Use synthetic data and sandbox integrations only.

Financial correctness and security are central learning goals. In particular, balances and financial history must be designed around explicit transaction records and consistency rules; search indexes and caches must not become the source of truth for money.

## Documentation-first workflow

No application implementation should begin until domain requirements, architecture, data integrity rules, security model, technology choices, and delivery milestones have been reviewed and recorded in `docs/`.

## Repository map

- `docs/`: product scope, domain model, architecture, decision records, security, testing, and operations.
- `AGENTS.md`: repository-wide instructions for contributors and AI coding agents.
- `README.md`: project overview and contributor entry point.

## Status

Domain discovery and architecture definition. The service boundaries, technology versions, messaging platform, orchestration strategy, and deployment model are not final until reviewed and recorded.
