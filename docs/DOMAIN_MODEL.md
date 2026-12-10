# Paynex — Domain Model Exploration

**Status:** Concept draft; not an approved schema

This document names candidate concepts to guide discussion. It does not define final tables, entities, service boundaries, or APIs.

## Candidate concepts

- **Customer:** synthetic person or organization using the simulated platform.
- **Account:** container for a currency-denominated financial relationship.
- **Ledger account:** accounting record used to represent value held or owed.
- **Journal entry:** balanced accounting event containing one or more postings.
- **Posting:** debit or credit line associated with a journal entry and ledger account.
- **Transfer:** business intent to move value between internal accounts.
- **Payment:** simulated payment workflow that may involve an external provider sandbox.
- **Idempotency record:** durable record that prevents a retried request from applying the same command twice.
- **Audit event:** append-oriented record of significant security or business actions.
- **Outbox event:** event awaiting reliable publication after a database transaction commits.
- **Notification:** user-facing or operational message derived from a business event.

## Financial modeling principles to evaluate

- Double-entry bookkeeping provides a strong foundation for representing movement of value.
- Journal entries should balance per currency.
- Posted financial records should be immutable; corrections should be represented by compensating entries rather than silently rewriting history.
- A displayed balance may be derived from posted entries or maintained as a carefully controlled projection. The source of truth and reconciliation mechanism must be explicit.
- Currency precision, rounding, and supported operations must be documented.
- Idempotency keys need defined scope, retention, request fingerprinting, and conflict behavior.
- Concurrency control must prevent two simultaneous operations from violating account rules.

## Illustrative transfer lifecycle

1. Receive and validate a transfer command.
2. Resolve the idempotency key and detect duplicates or conflicts.
3. Validate source and destination accounts, currency, and available funds.
4. Record a balanced journal transaction atomically.
5. Persist any event-outbox record in the same database transaction if an event must be published.
6. Return the accepted outcome and stable transaction reference.
7. Publish events asynchronously and update non-authoritative projections.
8. Reconcile projections and expose failures for operational review.

This is a conceptual flow, not a final implementation prescription. Reservation/authorization/capture, holds, reversals, and asynchronous provider workflows may require different lifecycles.

## Not yet decided

- Single-ledger versus multiple-ledger boundaries.
- Account balance representation.
- Journal and posting schema.
- Currency and precision policy.
- Service ownership and deployment boundaries.
- Event names, schemas, and compatibility strategy.
