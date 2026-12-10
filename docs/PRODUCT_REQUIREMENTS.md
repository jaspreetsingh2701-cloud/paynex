# Paynex — Product Requirements (Draft)

**Status:** Draft for review  
**Purpose:** Educational banking/payment capstone

## 1. Vision

Provide a realistic but safely simulated financial domain in which learners can apply Java, Spring, data engineering, API design, messaging, security, distributed transactions, testing, and production operations.

## 2. Intended users

The initial system is a learning project operated by a developer or instructor. It may model customer-facing workflows, but it is not intended for real customers or real funds.

## 3. Candidate domain capabilities

Subject to domain discovery:
- Customer identity/profile (synthetic data).
- Customer accounts and account status.
- Account funding represented by simulated deposits.
- Transfers between internal Paynex accounts.
- Payment initiation and lifecycle simulation.
- Transaction history and statements.
- Notifications for domain events.
- Administrative audit and operational views.

The exact MVP use cases and service boundaries must be agreed before implementation.

## 4. Core business invariants to design

- Money uses exact decimal or integer minor-unit representation with explicit currency rules.
- A transfer must not create or destroy value.
- A transfer must not be applied twice when a request is retried.
- Available balance and transaction history must remain consistent according to documented rules.
- Every state transition must be valid and auditable.
- Failed and partially completed workflows must have explicit recovery behavior.
- Concurrent requests must not cause overdrafts or lost updates where the business rules prohibit them.

## 5. Learning objectives

The capstone should provide opportunities to practice:
- Java and Spring Boot fundamentals.
- REST API design, validation, error contracts, and documentation.
- PostgreSQL schema design, transactions, indexes, and query analysis.
- JDBC, JPA, and Hibernate trade-offs.
- Authentication, authorization, roles, and service identity.
- Synchronous service communication and asynchronous messaging.
- Idempotency, retries, timeouts, and resilience.
- Event-driven design and eventual consistency.
- Saga-style workflows and transactional outbox where justified.
- Search/read projections without compromising the financial source of truth.
- Automated testing, containerization, CI/CD, observability, and deployment.

## 6. Safety and non-goals

- No real funds, live payment networks, real card data, or real customer credentials.
- No production banking or regulatory compliance claims.
- No real KYC/AML decisions.
- No handling of real payment credentials; use sandbox or simulated provider responses only.
- No premature service proliferation. Service boundaries must follow domain and operational reasoning.

## 7. Candidate MVP journey

A learner should eventually be able to demonstrate:
1. Creating synthetic users and accounts.
2. Simulating account funding.
3. Transferring value between internal accounts.
4. Retrieving transaction history.
5. Handling duplicate requests safely.
6. Demonstrating a failure/retry or asynchronous notification flow.
7. Observing and testing the system.

The exact scope, API contracts, and acceptance criteria remain to be specified.

## 8. Quality attributes

- Financial data integrity and auditability.
- Secure-by-default behavior.
- Deterministic and testable business rules.
- Clear API contracts and error handling.
- Maintainable boundaries and explicit data ownership.
- Observable failures and operational state.
- Repeatable local development through documented tooling.
- Affordable development and deployment using open-source/free tooling where practical.

## 9. Open questions

- Which account types and currencies are in the initial domain?
- Are transfers the first and only money-movement use case, or is simulated merchant payment also required?
- What ledger model and balance calculation strategy should be taught?
- Which operations need synchronous responses and which should be asynchronous?
- Which boundaries deserve independent services, and which should remain modules?
- Is a web UI necessary for the capstone MVP, or are API documentation and tests sufficient initially?
- What local deployment experience is expected before cloud/Kubernetes exercises?
