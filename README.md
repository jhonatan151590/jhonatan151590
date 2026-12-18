# Jhonatan Ruiz Valencia

**Backend Engineer · Go · PostgreSQL · AWS**

I build financial back-office systems where a wrong write means a wrong bill: tax assessment,
accrued interest, payment allocation, payment plans and bulk operations on live money records.

Based in Bogotá, Colombia (UTC−5) · open to remote roles.

---

### Tech I work with

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Camunda](https://img.shields.io/badge/Camunda-BPMN-FC5D0D?style=flat-square)

---

### Featured project

**[tax-collection-service](https://github.com/jhonatan151590/tax-collection-service)** — municipal tax
collection backend in Go + PostgreSQL.

- Money as `int64` cents; simple daily interest with a lifetime cap; payments allocated to
  **interest first, then principal**.
- **Idempotent payments** (`Idempotency-Key` + `UNIQUE` constraint, race-safe replay).
- Every mutation locks the row (`SELECT … FOR UPDATE`), runs in one transaction and appends an
  audit event. The payments ledger is append-only.
- Payment plans with rounding-safe schedules and one active plan per assessment, enforced by a
  partial unique index.
- `net/http` only on the transport layer, `pgx/v5` with hand-written SQL, embedded migrations,
  Docker + docker compose, GitHub Actions CI (unit, race and PostgreSQL integration tests).
- Read the write-up: [the 504 that came from a materialized view](https://github.com/jhonatan151590/tax-collection-service/blob/main/docs/case-study.md).

**[catalogo-limpio](https://github.com/jhonatan151590/catalogo-limpio)** ([live demo](https://jhonatan151590.github.io/catalogo-limpio/)) — free,
100% client-side CSV catalogue cleaner (vanilla JS, no backend): removes duplicate products,
normalises Latin-format prices, trims whitespace and exports UTF-8 with BOM.

---

### How I like to work

- **Invariants first, endpoints second.** If the rule can be enforced by the database, it is.
- **Plans over guesses.** If a query is slow, `EXPLAIN (ANALYZE, BUFFERS)` before touching it.
- **Writes on money need a way back.** Transaction-scoped scripts, pre-flight assertions and
  rollback runbooks for bulk operations.
- **Boring, testable code.** Small packages, explicit dependencies, tests that run without a
  network.

---

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jhonatan15-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jhonatan15/)
[![Email](https://img.shields.io/badge/Email-jhonatan15.15@hotmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jhonatan15.15@hotmail.com)
