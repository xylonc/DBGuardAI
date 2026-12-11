# DBGuardAI

**AI-assisted PostgreSQL hardening against the CIS Benchmark: every fix is trialled in a sandbox and risk-reviewed before a DBA applies it.**

> Built by **Xylon Chan** and **Melvin** ([@melvinloo091](https://github.com/melvinloo091)) during our internships at **PCS Security** (Jun–Nov 2026).
> Shared with PCS Security's permission. PCS owns the project and continues to develop it internally.
> This repository is a portfolio snapshot of the code at handover (tag [`internship-handover`](../../tree/internship-handover)).

<!-- TODO: add Melvin's surname if he's happy to be named in full -->

---

## The problem

Hardening a PostgreSQL server against the CIS Benchmark was a manual job for the DBA team. Each check had to be read, compared with the server's actual configuration, turned into a fix, and then judged for risk. Would changing `listen_addresses` cut off live clients? Does this setting need a restart? Could this role change lock someone out?

That took about **three working days per server**. Most of it was not difficult work, but it was slow, repetitive and easy to get wrong.

## What DBGuardAI does

DBGuardAI automates everything up to the decision and leaves the decision with the DBA:

```mermaid
flowchart LR
    A[CIS Benchmark<br/>checks] --> B[Ingest &<br/>version checks]
    T[(Target<br/>PostgreSQL)] -->|read-only| C[Collector<br/>redacted snapshot]
    B --> D[Evaluate checks<br/>vs snapshot]
    C --> D
    D --> E[Candidate fixes<br/>typed apply + rollback]
    E --> F[Sandbox trial]
    F --> G[AI risk review<br/>what breaks?]
    G --> H[DBA review<br/>package]
    H -->|human approves| T
```

1. **Ingest the benchmark.** CIS checks are loaded into versioned, immutable templates, and only one approved version is active at a time.
2. **Collect, read-only.** A collector runs next to the target database and takes a configuration snapshot. Credentials, hostnames and connection strings are redacted before anything leaves the target environment.
3. **Generate candidate fixes.** Each failing check becomes a *typed* action with an explicit apply step and a rollback derived from the captured prior state, not hand-written SQL strings.
4. **Trial in a sandbox.** Fixes are applied to an isolated PostgreSQL instance first, to confirm they work and to catch side effects such as required restarts.
5. **AI risk review.** An LLM agent reasons about the risk of each fix, for example estimating how many client connections a `listen_addresses` change would affect.
6. **DBA review package.** Fixes that passed are bundled together with their evidence, rollback and risk notes, so the DBA can review and approve them in one place.

**Nothing is applied automatically.** Every generated command is a proposal that a qualified engineer must verify before it touches a real server.

**Result:** in our internal trial, the hardening work dropped from about **3 working days to 1**.

## Design decisions worth noting

- **Fixes are data, not strings.** The validator compares structured fields instead of parsing generated SQL, which removes a whole class of injection and quoting bugs.
- **Rollback is derived, not written.** Each rollback is computed from the server's captured prior state, so it restores what was actually there rather than what someone assumed was there.
- **Immutable, versioned templates.** Approving a template is atomic, and a unique index guarantees that only one version is active, so a fix can always be traced to the exact template version that produced it.
- **Secrets never leave the target.** Redaction is covered by tests that feed in hostile inputs, such as shell metacharacters, newline injection and SQL-style quoting in DSNs, and assert that nothing sensitive appears in snapshots or evidence.
- **The model is replaceable.** The agent talks to any OpenAI-compatible `/v1` endpoint whose model supports tool calls.

## Architecture

A Docker Compose stack with:

- **PostgreSQL 16 + pgvector:** DBGuardAI's own state and the benchmark catalogue
- **FastAPI backend:** ingestion, evaluation, fix generation and the review package
- **Restricted MCP adapter:** the only path the agent can use to reach tools
- **HERMES agent + dashboard:** the AI risk reviewer and the DBA-facing UI

Two components sit outside the stack: the **read-only collector**, which runs near the target database, and the **sandbox service**, which trials approved candidates.

## Running it

Full setup instructions are in [`docs/HANDOVER.md`](docs/HANDOVER.md). You will need **your own LLM provider**: the endpoint used during the internship is no longer available.

```bash
cp .env.demo.example .env.demo
```

```
HERMES_MODEL=<a model from your provider that supports tool calls>
HERMES_MODEL_BASE_URL=<your provider's OpenAI-compatible /v1 endpoint>
OLLAMA_API_KEY=<your provider's key>
```

Never commit `.env.demo`.

## Status

This is a **proof of concept**. The following were deliberately left for later phases: production authentication and audit logging, production network hardening, and the twin-runner boundary. See [`docs/ROADMAP.md`](docs/ROADMAP.md) for details.

<!-- TODO: check the ROADMAP path; change or remove the link if it lives elsewhere -->

## Who built what

<!-- TODO: check every bullet against `git log --author=...` before publishing. Only claim what the history shows. -->

**Xylon Chan**
- Proposed the project and the original design
- Fix-execution contract layer (Phase 0): typed apply/rollback actions, derived rollback, immutable template versions, atomic approval
- Benchmark collector manifest (Phase 1)
- <!-- TODO: add collector / redaction / sandbox work if it's yours -->
- Presented the POC to PCS Security's C-suite

**Melvin**
- One-click end-to-end run and DBA review package
- Review UI (steps 6–7) and client-impact warnings
- Live demo package and handover documentation
- <!-- TODO: add Melvin's other areas -->

---

*Built with AI coding assistants: some commits are co-authored by Claude or made through a local Hermes agent. All design decisions and reviews were ours.*
