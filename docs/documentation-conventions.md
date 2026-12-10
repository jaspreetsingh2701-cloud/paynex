# Documentation conventions

**Status:** Proposed baseline  
**Applies to:** All Paynex documentation

## General rules

- Use Markdown and concise, direct language.
- Use sentence case headings and descriptive filenames in lowercase kebab-case for new documents.
- Prefer one authoritative document per subject; link rather than duplicate.
- Separate requirements, proposed designs, approved decisions and observed implementation.
- Use diagrams for meaningful transaction, system, component and data flows.
- Include examples and verification methods where they make a document more actionable.
- Label all sample data as synthetic.
- Never document or commit real customer information, banking credentials, payment credentials, secrets or production payloads.
- Avoid empty placeholder documents. Add a document when there is enough substance to make it useful.

## Metadata

Substantive design and engineering documents should begin with:

```yaml
---
title: Document title
status: Proposed
version: 0.1
last_updated: YYYY-MM-DD
source_of_truth: true
related_adrs: []
---
```

Use `source_of_truth: false` for explanatory notes that defer to another authoritative document. Update `last_updated` when substantive content changes.

## Document lifecycle

- **Proposed:** candidate direction; not approved.
- **Approved:** reviewed and accepted direction.
- **Superseded:** replaced by a newer document or ADR.

## Feature delivery status

Keep implementation status separate from document lifecycle:

- Not started
- In progress
- Blocked by dependency
- Implemented, not verified
- Verified
- Deferred

Do not mark a feature Verified merely because its design or acceptance criteria are documented.

## Requirements and acceptance criteria

- Give requirements stable identifiers (for example, FR-001 and NFR-001).
- State observable behavior and constraints, not implementation assumptions, unless the requirement is specifically technical.
- Write acceptance criteria so that a reviewer or test can determine pass/fail.
- Include financial, security, consistency and failure-path requirements where relevant.
- Link each implementation task to the relevant requirement and acceptance criteria.

## Financial and domain documentation

- Define money representation, currency, scale, rounding and validation rules explicitly.
- Never use binary floating-point for authoritative monetary calculations.
- Document ledger invariants, transaction boundaries, posting rules and correction mechanisms.
- Treat posted financial records as immutable; corrections should be represented through explicit compensating records where the domain model requires them.
- Define idempotency, concurrency, retry, duplicate/out-of-order message and reconciliation behavior.
- Clearly identify the authoritative financial source of truth. Caches, search indexes and read models are derived and non-authoritative.
- Label eventual consistency and explain how derived views are rebuilt and reconciled.

## Technical decisions

- Use numbered ADRs for material decisions.
- Record context, considered options, decision, rationale, consequences and status.
- Do not silently rewrite accepted decision history. Supersede an ADR when a decision changes.
- Treat technology comparisons as evaluations until a choice is explicitly approved.

## Links and diagrams

- Use relative links within this documentation tree.
- Use fenced code blocks with language identifiers.
- Give diagrams a title and explain non-obvious decisions.
- Review links, diagrams, examples and terminology when changing a document.
