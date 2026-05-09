# LangBoss Contracts

Contracts-first source of truth for the LangBoss MVP.

LangBoss is a gamified AI engineering learning platform focused initially on LangChain/LangGraph style agent engineering challenges. This repository defines the API, event, schema, and architecture contracts before implementation starts in the service repositories.

## Sprint 1 Scope

This repo contains only contract artifacts:

- Gateway/BFF OpenAPI contract
- RabbitMQ event payload schemas
- Domain and public API DTO JSON schemas
- Service ownership boundaries
- Versioning rules
- MVP flow and sequence diagrams

Implementation belongs in the later repositories:

- `langboss-frontend`
- `langboss-platform-api`
- `langboss-execution-platform`
- `langboss-infra`

## Structure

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
      leaderboard-entry.json
      error.json
  docs/
    event-catalog.md
    flows.md
    service-ownership.md
    versioning.md
```

## MVP Rules

- Keycloak owns authentication and passwords.
- The Gateway validates JWTs, routes requests, hides topology, and aggregates responses.
- Challenge, submission, execution, evaluation, and leaderboard data each have one owning service.
- Public API responses use DTO schemas and must not expose submitted source code or raw leaderboard user UUIDs.
- Submission execution is asynchronous through RabbitMQ.
- Read flows are synchronous.
- User code is executed only inside ephemeral, restricted Docker containers.
- Evaluation is deterministic for MVP.
