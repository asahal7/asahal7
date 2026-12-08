# Hi, I'm Abdimaalik Sahal

**Backend Software Engineer · Java & Spring Boot · CS & Mathematics @ QMUL (Predicted First, graduating 2027) · Seeking Graduate SWE roles in London**

---

## About Me

I build backend systems in Java and Spring Boot with a focus on correctness under real conditions — not just the happy path.

My projects are designed around the failure modes that matter in production: idempotent job processing, ACID-correct transaction handling, concurrent booking prevention, and reliable async messaging. I think about what happens when two requests arrive simultaneously, when a message is redelivered, or when a transaction violates a portfolio invariant — and I build systems that handle those cases correctly.

---

## Experience

### Software Engineering Intern — Hertility Health
*June 2026 – July 2026 · Remote*

- Opened **154 pull requests** with a **96% merge-to-production rate** across three production microservices in a six-week placement
- Shipped **8+ full-stack features** end-to-end (Prisma/PostgreSQL → GraphQL → React/Next.js) used daily by clinicians
- Found and fixed an authorization bypass on a clinical approval gate, and remediated an SSRF vulnerability in a file-download endpoint
- Decoupled core account mutations from a third-party auth provider (Auth0) so operations complete correctly even when the external API fails
- Moved scheduled background processing out of the request path into a dedicated cron service, and built a clinician audit-logging system with field-level redaction

---

## Tech Stack

**Languages:** Java · TypeScript · Python · SQL

**Backend:** Spring Boot · REST APIs · Spring Data JPA · RabbitMQ · GraphQL

**Frontend:** React · Next.js

**Databases:** PostgreSQL · Redis · Flyway

**Infrastructure:** AWS · Docker · Docker Compose · GitHub Actions (CI/CD) · Maven · Linux

**Core Concepts:** Concurrency & Thread Safety · Idempotency · ACID Correctness · Async Messaging · System Design · OOP · Data Structures & Algorithms

---

## Projects

### Async Job Queue System
**Java · Spring Boot · RabbitMQ · PostgreSQL · Docker Compose**

Distributed job processing system built around the guarantees required for reliable async execution. Two-service architecture — an API service for job submission and a worker service for processing — communicating via RabbitMQ. Implements idempotent job processing to safely handle redelivered messages, a formal job state machine (pending → processing → complete/failed), and at-least-once delivery semantics. PostgreSQL for durable job state persistence, Docker Compose for full local orchestration of both services and infrastructure. Load-tested with 1,000 concurrent jobs across 100 competing consumers: 0 lost, 0 stuck, 0 duplicated, at 98% of the theoretical maximum throughput.

🔗 [View Repository](https://github.com/asahal7/Async-Job-Queue-Engine)

---

### Clinic Scheduling & Waitlist Engine
**Java · Spring Boot · PostgreSQL · Redis · Docker · Flyway**

Spring Boot REST API for clinic appointment scheduling, built around the concurrency and correctness problems that make booking systems hard in practice. A stress test (2,000 concurrent requests from 200 clients) exposed a race condition causing 5–16 double bookings per run; fixed with per-clinician PostgreSQL advisory locks, bringing it to 0 double bookings at ~1,300 req/s, verified with Testcontainers against real PostgreSQL. Implements a waitlist engine with automated slot promotion when cancellations occur. PostgreSQL with Spring Data JPA for persistence, Redis cache-aside pattern for read-heavy endpoints, Dockerised for local development, and CI pipeline for automated testing.

🔗 [View Repository](https://github.com/asahal7/clinic-scheduling-system)

---

### Transaction Processing & Risk Engine
**Java · PostgreSQL · JDBC · JUnit 5 · Testcontainers · GitHub Actions**

Java backend system enforcing strict correctness guarantees across concurrent financial transactions. Implements ACID transactions with row-level locking (`SELECT...FOR UPDATE`) to make invalid states such as overselling, negative balances, and invalid assets structurally unreachable. Transaction records are immutable and processing is idempotent via a persisted applied-transactions ledger, ensuring retried operations are safe by design. Stress-tested against a real PostgreSQL instance using Testcontainers: 4,000 concurrent transactions from 16 threads on a single contended row, each submitted twice to race a copy of itself, gave 0 double-applies, 0 lost updates and 0 oversells, with the final balance matching the ledger exactly. GitHub Actions CI/CD pipeline from day one.

🔗 [View Repository](https://github.com/asahal7/transaction-risk-portfolio-engine)

---

## Problem Solving

- 150+ LeetCode problems solved
- Focus areas: Arrays & Hash Maps · Sliding Window · Trees & Graphs · Dynamic Programming

---

## Connect

- LinkedIn: [abdimaalik-sahal](https://linkedin.com/in/abdimaalik-sahal-33bbab336/)
- LeetCode: [shadow73688](https://leetcode.com/u/shadow73688/)
- Email: abdimaaaalik0@gmail.com
