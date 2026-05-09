# Service Ownership

Each domain entity has exactly one owning service. Other services may cache or project data for read performance, but they do not become the source of truth.

## Repositories

| Repository | Contains |
| --- | --- |
| `langboss-frontend` | Next.js frontend, Monaco Editor, Keycloak integration |
| `langboss-platform-api` | API Gateway/BFF, Challenge Service, Submission Service, Leaderboard Service |
| `langboss-execution-platform` | Execution Service, Evaluation Service, sandbox runtime |
| `langboss-infra` | Docker Compose, later OpenShift/Kubernetes, Terraform, observability |
| `langboss-contracts` | OpenAPI, event contracts, JSON schemas, architecture docs |

Repository is not the same as microservice. Services are separated by scaling, security, and failure boundaries.

## Entity Ownership

| Entity | Owning Service | Repo | Notes |
| --- | --- | --- | --- |
| Identity | Keycloak | External | LangBoss never owns passwords. Services consume JWT claims. |
| Challenge | Challenge Service | `langboss-platform-api` | Owns metadata, starter code, XP rewards, and validator type. |
| Submission | Submission Service | `langboss-platform-api` | Owns accepted submissions, lifecycle state, user visibility checks, and the public submission polling read model. |
| ExecutionResult | Execution Service | `langboss-execution-platform` | Owns sandbox execution output, resource usage, and exit status. |
| EvaluationResult | Evaluation Service | `langboss-execution-platform` | Owns deterministic scoring outcome for a submission. |
| LeaderboardEntry | Leaderboard Service | `langboss-platform-api` | Owns XP aggregation and leaderboard reads. |

## Service Responsibilities

### API Gateway / BFF

- Frontend ingress
- Keycloak JWT validation
- Request routing
- Response aggregation
- Rate limiting
- Internal topology hiding

The Gateway orchestrates calls. It does not own challenge, submission, execution, evaluation, or leaderboard state.

For `GET /api/v1/submissions/{submission_id}`, the Gateway routes only to the Submission Service. It does not query the Execution Service or Evaluation Service directly.

### Challenge Service

- Challenge metadata
- Starter code
- XP rewards
- Challenge retrieval

### Submission Service

- Accept code submissions
- Persist submission state
- Publish `SubmissionCreated`
- Maintain the public submission polling read model
- Store execution and evaluation snapshots received through events
- Expose submission status to the Gateway

### Execution Service

- Consume `SubmissionCreated`
- Publish `ExecutionStarted`
- Create ephemeral Docker sandbox containers
- Enforce CPU, memory, network, filesystem, and timeout limits
- Capture stdout and stderr
- Publish `ExecutionCompleted` or `ExecutionFailed`

The Execution Service is compute-plane infrastructure. Public API reads must not depend on the Gateway calling execution internals.

### Evaluation Service

- Consume `ExecutionCompleted` and `ExecutionFailed`
- Run deterministic hidden validators
- Compute pass/fail, score, and XP awarded
- Publish `EvaluationCompleted` or `EvaluationFailed`

### Leaderboard Service

- Consume `EvaluationCompleted`
- Aggregate XP
- Serve leaderboard reads

## Submission Polling Read Model

The public polling response is owned by the Submission Service:

```text
Gateway -> Submission Service -> Submission polling read model
```

The read model contains:

- Submission metadata owned by Submission Service
- Latest execution snapshot projected from execution events
- Latest evaluation snapshot projected from evaluation events

Canonical ownership stays with the producing services.
Execution Service produces execution events.
Evaluation Service produces evaluation events.
Submission Service maintains a public read projection so the Gateway stays decoupled from compute-plane internals.

## Sandbox Security Contract

User code must never run directly on the host process.

Expected container constraints:

```text
docker run
  --rm
  --memory=256m
  --cpus=0.5
  --network=none
  --read-only
```

The implementation may add stricter controls, but it must not weaken these expectations for MVP.
