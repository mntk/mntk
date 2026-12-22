<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="mntk — Local-first AI control planes, database-enforced invariants, and systems verified in CI" src="./assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <sub>Systems Architecture · Local-First AI Control Planes · Security-by-Construction</sub>
</p>

<p align="center">
  <a href="https://github.com/mntk/faultgraft/actions/workflows/ci.yml"><img src="https://github.com/mntk/faultgraft/actions/workflows/ci.yml/badge.svg" alt="faultgraft ci"></a>
  <a href="https://github.com/mntk/synapse-OS/actions/workflows/rust-ci.yml"><img src="https://github.com/mntk/synapse-OS/actions/workflows/rust-ci.yml/badge.svg" alt="synapse-OS rust-ci"></a>
  <a href="https://github.com/mntk/slotforge/actions/workflows/ci.yml"><img src="https://github.com/mntk/slotforge/actions/workflows/ci.yml/badge.svg" alt="slotforge ci"></a>
  <a href="https://github.com/mntk/lendloop/actions/workflows/ci.yml"><img src="https://github.com/mntk/lendloop/actions/workflows/ci.yml/badge.svg" alt="lendloop ci"></a>
</p>

I build **local-first AI control planes** and **security-by-construction backends** — deterministic state, database-enforced invariants, and automated verification instead of black-box abstractions and shallow demos.

## Start here — the 5-minute tour

1. **[faultgraft](https://github.com/mntk/faultgraft)** — watch a real local Qwen model run a bounded debugging investigation with independent verification and a human approval gate: [observed results](https://github.com/mntk/faultgraft/pull/1), [evals](https://github.com/mntk/faultgraft/blob/main/docs/evaluation.md).
2. **[slotforge](https://github.com/mntk/slotforge)** — a booking platform where double-booking is structurally impossible: `FORCE RLS`, GiST exclusion, async outbox — proven by [CI proof tests and the STRIDE model](https://github.com/mntk/slotforge/blob/main/docs/architecture/security-threat-model.md).
3. **[synapse-OS](https://github.com/mntk/synapse-OS)** — deny-by-default capability grants, a human-gated task FSM, and a SHA-256 hash-chained audit log in Rust: [run it with `cargo test`](https://github.com/mntk/synapse-OS/blob/main/docs/ARCHITECTURE.md).
4. **[lendloop](https://github.com/mntk/lendloop)** — server-enforced Convex RBAC and bidirectional HMAC-SHA256 n8n automations with replay protection: [security model](https://github.com/mntk/lendloop/blob/main/SECURITY.md).

## Selected systems

| System | What it enforces | Stack | Stage |
| --- | --- | --- | --- |
| **[faultgraft](https://github.com/mntk/faultgraft)** | Typed proposal contracts, hypothesis budgets & lineage, fresh-clone verification, human approval gates | Python (stdlib-only), SQLite | [`v0.2.0-rc.2`](https://github.com/mntk/faultgraft/releases/tag/v0.2.0-rc.2) · 50 regression tests |
| **[synapse-OS](https://github.com/mntk/synapse-OS)** | Deny-by-default grants, deterministic human-gated task FSM, hash-chained audit log | Rust (Tokio, Axum, SQLx), SQLite / PostgreSQL | [`v0.1.0`](https://github.com/mntk/synapse-OS/releases/tag/v0.1.0) · M1 runtime slice |
| **[slotforge](https://github.com/mntk/slotforge)** | Modular-monolith boundaries in CI (`dependency-cruiser`), `FORCE RLS`, GiST double-booking exclusion, async outbox | TypeScript, Fastify, React, PostgreSQL 16 | [`v0.1.0`](https://github.com/mntk/slotforge/releases/tag/v0.1.0) · integration proofs |
| **[lendloop](https://github.com/mntk/lendloop)** | Server-enforced Convex RBAC, public data minimization, HMAC webhooks w/ replay protection | Next.js 15, TypeScript, Clerk, Convex, n8n | [`v0.1.0`](https://github.com/mntk/lendloop/releases/tag/v0.1.0) · complete app |

ADRs, threat models, evals and design docs for each system are linked from that repository's README.

## Operating principles

- **Enforced boundaries over convention** — architecture fitness checks in CI, strict module facades, `FORCE RLS` and least-privilege roles.
- **Bounded, transparent AI** — deterministic state and policy outside the model; explicit grants, source provenance, human approval checkpoints.
- **Security & reliability by construction** — STRIDE threat modeling, HMAC-signed webhooks with replay windows, transactional outbox, end-to-end OpenTelemetry.
- **Documentation as an engineering artifact** — C4 diagrams, ADRs, and integration tests that substantiate the claims.

## Core stack

| Layer | Technologies |
| --- | --- |
| **Languages** | Rust, TypeScript, Python, SQL |
| **Data & Backend** | PostgreSQL 16 (RLS, GiST, Outbox), SQLite, Fastify, Convex, Axum, Docker, OpenTelemetry |
| **Frontend & Automation** | React, Next.js (App Router), Vite, n8n |

## Now

**FaultGraft**: validated a real local Qwen model through a bounded semantic-merge investigation with independent verification and a human approval gate — [observed results](https://github.com/mntk/faultgraft/pull/1).

Deepening **synapse-OS**: the M1 Rust runtime slice (grants, task state machine, audit chain) is landed and green in CI; next up is the CLI surface and durable job leases ([roadmap](https://github.com/mntk/synapse-OS/blob/main/docs/ROADMAP.md)).

## Contact

**Ivan Turcinov** · [LinkedIn](https://www.linkedin.com/in/ivan-turcinov-303-acid/) — open to opportunities in AI systems, backend/full-stack engineering, and technical collaboration. For repository-specific feedback, open an issue in the relevant project.