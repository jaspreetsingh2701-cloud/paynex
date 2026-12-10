# Paynex documentation

**Status:** Active documentation baseline  
**Source of truth:** This directory for product requirements, domain rules, architecture, data contracts and delivery decisions.

## Documentation principles

- Keep documents focused, readable and useful to product, design and engineering.
- Maintain one authoritative document per subject; link to it rather than duplicating content.
- Distinguish proposed direction from approved decisions and verified implementation.
- Record material technical decisions as numbered ADRs.
- Paynex is an educational simulation. It must not connect to real funds, production payment rails, real banking credentials or real customer data.
- Never claim regulatory, PCI or production-banking compliance.
- Do not begin application implementation until product requirements, domain rules, architecture and engineering foundations have been reviewed and explicitly approved.

## Current documentation

| Document | Purpose | Lifecycle |
|---|---|---|
| [Product requirements](PRODUCT_REQUIREMENTS.md) | Product purpose, educational boundary, candidate capabilities and scope | Proposed |
| [Domain model](DOMAIN_MODEL.md) | Candidate banking/payment concepts and domain invariants | Proposed |
| [ADR 0001 — Educational safety boundary](decisions/0001-educational-safety-boundary.md) | Simulation-only product boundary | Accepted |
| [ADR 0002 — Financial source of truth](decisions/0002-financial-source-of-truth.md) | Durable authoritative financial records; derived views are non-authoritative | Accepted |

## Planned documentation map

Documents will be added as the relevant decisions are explored and approved. We will not create empty placeholder files merely to fill a directory tree.

| Area | Planned authoritative documents |
|---|---|
| Product | PRD, MVP scope, roadmap, user personas, glossary |
| Design | Design principles, information architecture, user flows, wireframes, accessibility |
| Architecture | System architecture, service/module boundaries, integration design, security architecture |
| Technology | Tech stack, engineering standards, coding conventions, technology evaluations |
| Domain and data | Domain model, ledger/accounting rules, database schema, data dictionary, transaction lifecycle |
| API | API documentation, API conventions, authentication/authorization, error model, event contracts |
| Quality | Acceptance criteria, testing strategy, contract tests, quality gates |
| Delivery | Task breakdown, development workflow, CI/CD, versioning and releases |
| Operations | Docker/local development, configuration, observability, deployment, rollback, backup and recovery |
| Financial correctness | Idempotency, concurrency, reconciliation, audit trail, corrections and compensating transactions |
| Learning integration | Paynex assignment map, learner setup, exercise validation and synthetic-data fixtures |

## Reading order

1. [Product requirements](PRODUCT_REQUIREMENTS.md) and [domain model](DOMAIN_MODEL.md).
2. Product and safety decisions in [decisions](decisions/README.md).
3. Financial invariants and transaction lifecycle.
4. User flows and system architecture.
5. Technology evaluation, database schema and API/event contracts.
6. Acceptance criteria, testing and delivery planning.
7. Operations and deployment planning.

## Document lifecycle

Use the lifecycle and metadata conventions in [documentation conventions](documentation-conventions.md). A document being Approved does not mean the feature it describes has been implemented or verified.

## Change control

- Material product, domain or architecture changes must update the relevant source-of-truth document.
- Significant technical decisions require a numbered ADR.
- Keep assumptions, open questions, risks and deferred scope visible.
- Update related documentation in the same PR as the change it describes.
- All changes go through a feature branch and PR targeting `main`; direct commits to `main` are not part of our workflow.
