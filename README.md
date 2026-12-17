<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="mntk — Systems Architecture, AI Infrastructure & Full-Stack" src="./assets/banner-dark.svg" width="100%">
</picture>

Systems architect and full-stack builder focused on **local-first AI control planes**, **enforced domain boundaries**, and **security-by-construction backends**. I favor deterministic state, database-enforced invariants, and automated verification over black-box abstractions and shallow demos.

## Featured Work

| Project | Focus & Architecture | Stack | Deep Links | Status |
| --- | --- | --- | --- | --- |
| **[synapse-OS](https://github.com/mntk/synapse-OS)** | Personal intelligence & bounded AI agent control plane — local-first, model-agnostic blueprint with scoped grants and audit trails | Rust (Tokio, Axum, SQLx), SQLite / PostgreSQL | [Architecture](https://github.com/mntk/synapse-OS/blob/main/docs/ARCHITECTURE.md) · [Security](https://github.com/mntk/synapse-OS/blob/main/SECURITY.md) | Architecture & Blueprint |
| **[slotforge](https://github.com/mntk/slotforge)** | Multi-tenant resource & appointment booking platform — enforced Modular Monolith (`dependency-cruiser`), PostgreSQL 16 `FORCE RLS` + GiST exclusion, Async Outbox, OpenTelemetry, STRIDE & ADRs | TypeScript, Fastify, React, PostgreSQL | [C4 & STRIDE](https://github.com/mntk/slotforge/blob/main/docs/architecture/security-threat-model.md) · [6 ADRs](https://github.com/mntk/slotforge/tree/main/docs/adr) | Architecture Showcase |
| **[lendloop](https://github.com/mntk/lendloop)** | Neighborhood tool-lending board — server-enforced Convex RBAC, public data minimization, bidirectional HMAC-SHA256 n8n automations with replay protection & idempotency | Next.js, TypeScript, Clerk, Convex, n8n | [Security Model](https://github.com/mntk/lendloop/blob/main/SECURITY.md) · [n8n Workflows](https://github.com/mntk/lendloop/tree/main/n8n/workflows) | Complete App |

## Engineering Principles

- **Enforced boundaries over convention** — CI architecture fitness checks (`dependency-cruiser`), strict module facades, and database-enforced invariants (`FORCE RLS`, `EXCLUDE USING gist`, least-privilege roles).
- **Bounded, transparent AI systems** — deterministic task state and policy outside the model, explicit capability grants, source provenance, and human approval checkpoints.
- **Security & reliability built in** — STRIDE threat modeling, HMAC-SHA256 signed webhooks with replay windows, idempotency keys, transactional outbox workers, and end-to-end OpenTelemetry tracing.
- **Documentation as engineering artifact** — C4 diagrams, Architecture Decision Records (ADRs), and live integration tests proving every architectural claim.

## Core Stack

| Area | Technologies |
| --- | --- |
| **Languages** | TypeScript, Rust, Python, SQL |
| **Backend & Data** | PostgreSQL (RLS, GiST, Outbox), SQLite, Fastify, Convex, Docker, OpenTelemetry |
| **Frontend & Automation** | React, Next.js (App Router), Vite, n8n, CI Fitness Testing |
