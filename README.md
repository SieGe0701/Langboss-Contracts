# LangBoss Contracts

Contract-first architecture repository for **LangBoss**, a gamified AI engineering learning platform.

LangBoss is designed as a distributed SaaS for hands-on AI engineering challenges—think:

**Duolingo × LeetCode × HackTheBox for AI agents**

The MVP focuses on deterministic coding challenges around agent engineering concepts (initially Python + LangChain/LangGraph-style workflows).

This repository is the **source of truth for service contracts and architecture governance** before implementation begins.

---

# Why this repository exists

LangBoss follows a **contract-first microservice architecture**.

Instead of implementing services first and discovering integration problems later, contracts are defined upfront.

This enables:

- explicit API governance
- clear service ownership boundaries
- event-driven interface stability
- independent service development
- backward compatibility planning
- safer distributed systems evolution

This repository contains **contracts only**.

No application implementation lives here.

---

# System Architecture

```text
Frontend (Next.js)
        |
        v
API Gateway / BFF
        |
        +----------------------+
        |                      |
        v                      v
Challenge Service         Submission Service
                                 |
                                 v
                             RabbitMQ
                                 |
                                 v
                         Execution Service
                                 |
                                 v
                         Evaluation Service
                                 |
                                 v
                         Leaderboard Service
```

### Architectural principles

- Authentication delegated to Keycloak
- One owning service per domain entity
- Asynchronous submission execution
- Synchronous read APIs
- DTO/public contracts separated from internal domain models
- Compute-plane isolation for code execution
- Contract-first development

---

# Repository Scope

This repository defines:

- Public REST API contracts (OpenAPI 3.1)
- JSON Schemas (Draft 2020-12)
- Domain entity contracts
- Public API DTO contracts
- Event payload contracts
- Service ownership boundaries
- Versioning rules
- Distributed system interaction flows

---

# Repository Structure

```text
langboss-contracts/
  openapi/
    gateway.yaml

  events/
    submission-created.json
    execution-started.json
    execution-completed.json
    execution-failed.json
    evaluation-completed.json
    evaluation-failed.json

  schemas/
    domain/
      challenge.json
      submission.json
      execution-result.json
      evaluation-result.json

    dto/
      challenge-summary.json
      challenge-detail.json
      create-submission-request.json
      create-submission-response.json
      submission-status-response.json
      execution-result-public.json
      evaluation-result-public.json
      leaderboard-entry.json
      error.json

  docs/
    event-catalog.md
    flows.md
    service-ownership.md
    versioning.md
```

---

# Core Technology Contracts

## API Contracts
- OpenAPI 3.1
- JWT bearer authentication
- Gateway/BFF public API

Primary endpoints:

```text
GET  /api/v1/challenges
GET  /api/v1/challenges/{challenge_id}
POST /api/v1/submissions
GET  /api/v1/submissions/{submission_id}
GET  /api/v1/leaderboard
```

---

## Event Contracts

Submission execution is asynchronous.

Core events:

```text
SubmissionCreated
ExecutionStarted
ExecutionCompleted
ExecutionFailed
EvaluationCompleted
EvaluationFailed
```

RabbitMQ is the MVP event transport.

---

## Schema Governance

Contracts use:

- JSON Schema Draft 2020-12
- strict validation (`additionalProperties: false`)
- UUID typing where applicable
- explicit enums
- versioned event schemas

DTOs and domain entities are intentionally separated.

---

# MVP Constraints

Current MVP intentionally limits scope:

- Python execution only
- deterministic evaluation only
- RabbitMQ messaging
- Docker sandbox execution
- leaderboard XP scoring
- no billing
- no AI tutor
- no adaptive difficulty
- no challenge authoring UI
- no multiplayer

---

# Security Expectations

User code must never execute directly on host infrastructure.

Execution must occur in isolated ephemeral containers with restrictions such as:

```text
docker run
  --rm
  --memory=256m
  --cpus=0.5
  --network=none
  --read-only
```

---

# Related Repositories

Implementation is split across separate repositories:

- `langboss-frontend`
- `langboss-platform-api`
- `langboss-execution-platform`
- `langboss-infra`

This repository remains the contract source of truth.

---

# Development Philosophy

LangBoss is being built with production-style engineering principles:

- contract-first design
- microservice boundaries with explicit ownership
- event-driven async workflows
- infrastructure isolation
- version-aware API evolution
- distributed tracing compatibility

---

# Status

Current phase:

**Sprint 1 — Contracts Foundation Complete**