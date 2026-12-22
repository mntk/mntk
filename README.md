<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="mntk — Local-first AI control planes, database-enforced invariants, and systems verified in CI" src="./assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <sub>Systems Architecture · Local-First AI Control Planes · Security-by-Construction · Est. 2016</sub>
</p>

<p align="center">
  <a href="https://github.com/mntk/faultgraft/actions/workflows/ci.yml"><img src="https://github.com/mntk/faultgraft/actions/workflows/ci.yml/badge.svg" alt="faultgraft ci"></a>
  <a href="https://github.com/mntk/synapse-OS/actions/workflows/rust-ci.yml"><img src="https://github.com/mntk/synapse-OS/actions/workflows/rust-ci.yml/badge.svg" alt="synapse-OS rust-ci"></a>
  <a href="https://github.com/mntk/slotforge/actions/workflows/ci.yml"><img src="https://github.com/mntk/slotforge/actions/workflows/ci.yml/badge.svg" alt="slotforge ci"></a>
  <a href="https://github.com/mntk/lendloop/actions/workflows/ci.yml"><img src="https://github.com/mntk/lendloop/actions/workflows/ci.yml/badge.svg" alt="lendloop ci"></a>
</p>

I build **local-first AI control planes**, **enforced domain boundaries**, and **security-by-construction backends** — favoring deterministic state, database-enforced invariants, and automated verification over black-box abstractions and shallow demos. I document architectural decisions and verification evidence through CI runs, integration tests, ADRs, and explicitly scoped evaluations.

## Selected Systems

| System | Scope &amp; Architecture | Stack | Artifacts | Stage |
| --- | --- | --- | --- | --- |
| **[faultgraft](https://github.com/mntk/faultgraft)** | Agentic engineering control plane for bounded debugging — typed proposal contracts, hypothesis budgets &amp; lineage, independent fresh-clone verification, human approval gates, fenced-lease durable orchestration, engineered memory with separate approval | Python (zero-dependency stdlib), SQLite | [Architecture](https://github.com/mntk/faultgraft/blob/main/docs/architecture.md) · [6 ADRs](https://github.com/mntk/faultgraft/tree/main/docs/adr) · [Evals](https://github.com/mntk/faultgraft/blob/main/docs/evaluation.md) · [Local LLM validation](https://github.com/mntk/faultgraft/pull/1) | `v0.2.0-rc.2` + main hardening — 50 regression tests; live local-model verification 6/6 |
| **[synapse-OS](https://github.com/mntk/synapse-OS)** | Personal intelligence &amp; bounded AI agent control plane — local-first, model-agnostic. Deny-by-default capability grants, deterministic human-gated task FSM, SHA-256 hash-chained audit log | Rust (Tokio, Axum, SQLx), SQLite / PostgreSQL | [Architecture](https://github.com/mntk/synapse-OS/blob/main/docs/ARCHITECTURE.md) · [Security](https://github.com/mntk/synapse-OS/blob/main/SECURITY.md) | `v0.1.0` — Architecture + executable M1 runtime slice |
| **[slotforge](https://github.com/mntk/slotforge)** | Multi-tenant resource &amp; appointment booking platform — enforced Modular Monolith (`dependency-cruiser`), PostgreSQL 16 `FORCE RLS` + GiST exclusion, Async Outbox, OpenTelemetry, STRIDE &amp; ADRs | TypeScript, Fastify, React, PostgreSQL 16 | [C4 &amp; STRIDE](https://github.com/mntk/slotforge/blob/main/docs/architecture/security-threat-model.md) · [6 ADRs](https://github.com/mntk/slotforge/tree/main/docs/adr) | `v0.1.0` — Architecture showcase with integration proofs |
| **[lendloop](https://github.com/mntk/lendloop)** | Neighborhood tool-lending board — server-enforced Convex RBAC, public data minimization, bidirectional HMAC-SHA256 n8n automations with replay protection &amp; idempotency | Next.js 15, TypeScript, Clerk, Convex, n8n | [Security Model](https://github.com/mntk/lendloop/blob/main/SECURITY.md) · [n8n Workflows](https://github.com/mntk/lendloop/tree/main/n8n/workflows) | `v0.1.0` — Complete app |

## Operating Principles

- **Enforced boundaries over convention** — CI architecture fitness checks (`dependency-cruiser`), strict module facades, and database-enforced invariants (`FORCE RLS`, `EXCLUDE USING gist`, least-privilege roles).
- **Bounded, transparent AI systems** — deterministic task state and policy outside the model, explicit capability grants, source provenance, and human approval checkpoints.
- **Security &amp; reliability built in** — STRIDE threat modeling, HMAC-SHA256 signed webhooks with replay windows, idempotency keys, transactional outbox workers, and end-to-end OpenTelemetry tracing.
- **Documentation as engineering artifact** — C4 diagrams, Architecture Decision Records (ADRs), and integration tests that substantiate implemented behavior.

## Core Stack

| Layer | Technologies |
| --- | --- |
| **Languages** | Rust, TypeScript, Python, SQL |
| **Data &amp; Backend** | PostgreSQL 16 (RLS, GiST, Outbox), SQLite, Fastify, Convex, Axum, Docker, OpenTelemetry |
| **Frontend &amp; Automation** | React, Next.js (App Router), Vite, n8n, CI Fitness Testing |

## Now

**FaultGraft**: validated a real local Qwen model through a bounded semantic-merge investigation with independent verification and a human approval gate. [Observed results](https://github.com/mntk/faultgraft/pull/1).

Currently deepening **synapse-OS**: the M1 Rust runtime slice (grants, task state machine, audit chain) is landed and green in CI — next up is the CLI surface and durable job leases (M1→M2 gates in the [roadmap](https://github.com/mntk/synapse-OS/blob/main/docs/ROADMAP.md)).

## Contact

**Ivan Turcinov** · [LinkedIn](https://www.linkedin.com/in/ivan-turcinov-303-acid/) — open to opportunities in AI systems, backend/full-stack engineering, and technical collaboration. For repository-specific technical feedback, open an issue in the relevant project.
