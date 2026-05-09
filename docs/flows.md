# MVP Flow Diagrams

The Gateway/BFF is the frontend ingress and orchestration boundary. It validates Keycloak JWTs, chooses the correct internal service based on the API call, aggregates when needed, and hides internal service topology from the browser.

## Complete System Flow

```mermaid
flowchart LR
  Browser[Next.js Frontend + Monaco] -->|Bearer JWT| Gateway[API Gateway / BFF]
  Browser -->|Login / token refresh| Keycloak[Keycloak]
  Gateway -->|Validate JWT / claims| Keycloak

  Gateway -->|GET /api/v1/challenges| ChallengeSvc[Challenge Service]
  Gateway -->|GET /api/v1/challenges/{id}| ChallengeSvc
  Gateway -->|POST /api/v1/submissions| SubmissionSvc[Submission Service]
  Gateway -->|GET /api/v1/submissions/{id}| SubmissionSvc
  Gateway -->|GET /api/v1/leaderboard| LeaderboardSvc[Leaderboard Service]

  SubmissionSvc -->|SubmissionCreated| RabbitMQ[(RabbitMQ)]
  RabbitMQ -->|SubmissionCreated| ExecutionSvc[Execution Service]
  ExecutionSvc -->|docker run restricted container| Sandbox[Ephemeral Docker Sandbox]
  ExecutionSvc -->|ExecutionStarted / ExecutionCompleted / ExecutionFailed| RabbitMQ
  RabbitMQ -->|ExecutionCompleted / ExecutionFailed| EvaluationSvc[Evaluation Service]
  EvaluationSvc -->|EvaluationCompleted / EvaluationFailed| RabbitMQ
  RabbitMQ -->|EvaluationCompleted| LeaderboardSvc
  RabbitMQ -->|status/result events| SubmissionSvc
```

## Authenticated Request Sequence

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant F as Frontend
  participant K as Keycloak
  participant G as API Gateway
  participant S as Internal Service

  U->>F: Opens LangBoss
  F->>K: Redirects to login when no valid token exists
  K-->>F: Returns access token
  F->>G: Calls API with Bearer JWT
  G->>G: Validates token signature, issuer, audience, and expiry
  G->>G: Extracts user claims
  G->>S: Routes request with trusted user context
  S-->>G: Returns service response
  G-->>F: Returns public API response
```

## Browse Challenges

```mermaid
sequenceDiagram
  autonumber
  participant F as Frontend
  participant G as API Gateway
  participant C as Challenge Service

  F->>G: GET /api/v1/challenges
  G->>G: Validate Keycloak JWT
  G->>C: List active challenges
  C-->>G: Challenge list
  G-->>F: 200 ChallengeListResponse
```

## Open Challenge Detail

```mermaid
sequenceDiagram
  autonumber
  participant F as Frontend
  participant G as API Gateway
  participant C as Challenge Service

  F->>G: GET /api/v1/challenges/{challenge_id}
  G->>G: Validate Keycloak JWT
  G->>C: Fetch challenge by ID
  alt Challenge exists and active
    C-->>G: Challenge
    G-->>F: 200 Challenge
  else Challenge missing
    C-->>G: Not found
    G-->>F: 404 CHALLENGE_NOT_FOUND
  end
```

## Submit Code and Start Async Processing

```mermaid
sequenceDiagram
  autonumber
  participant F as Frontend
  participant G as API Gateway
  participant C as Challenge Service
  participant S as Submission Service
  participant Q as RabbitMQ
  participant X as Execution Service

  F->>G: POST /api/v1/submissions
  G->>G: Validate Keycloak JWT and rate limit
  G->>C: Confirm challenge exists and is active
  C-->>G: Challenge metadata
  G->>S: Create submission with user_id from JWT
  S->>S: Persist status PENDING
  S->>Q: Publish SubmissionCreated
  S-->>G: Submission
  G-->>F: 202 Submission
  Q-->>X: Deliver SubmissionCreated
  X->>Q: Publish ExecutionStarted
```

## Execute in Sandbox

```mermaid
sequenceDiagram
  autonumber
  participant Q as RabbitMQ
  participant X as Execution Service
  participant D as Docker Sandbox
  participant S as Submission Service

  Q-->>X: SubmissionCreated
  X->>Q: Publish ExecutionStarted
  Q-->>S: ExecutionStarted
  S->>S: Mark submission RUNNING
  X->>D: Run code in restricted ephemeral container
  Note over D: memory=256m, cpus=0.5, network=none, read-only, timeout
  alt Container finishes within limits
    D-->>X: stdout, stderr, exit_code, time, memory
    X->>Q: Publish ExecutionCompleted
  else Container fails or times out
    D-->>X: failure reason
    X->>Q: Publish ExecutionFailed
  end
```

## Evaluate Result

```mermaid
sequenceDiagram
  autonumber
  participant Q as RabbitMQ
  participant E as Evaluation Service
  participant S as Submission Service

  alt Execution completed
    Q-->>E: ExecutionCompleted
    E->>E: Run deterministic validators
    E->>E: Compute passed, score, xp_awarded
    E->>Q: Publish EvaluationCompleted
    Q-->>S: EvaluationCompleted
    S->>S: Mark submission COMPLETED
  else Execution failed
    Q-->>E: ExecutionFailed
    E->>Q: Publish EvaluationFailed
    Q-->>S: EvaluationFailed
    S->>S: Mark submission FAILED or TIMEOUT
  end
```

## Award XP and Update Leaderboard

```mermaid
sequenceDiagram
  autonumber
  participant Q as RabbitMQ
  participant L as Leaderboard Service

  Q-->>L: EvaluationCompleted
  alt xp_awarded > 0
    L->>L: Add XP to user's leaderboard entry
  else xp_awarded = 0
    L->>L: No XP mutation
  end
```

## Poll Submission Status

```mermaid
sequenceDiagram
  autonumber
  participant F as Frontend
  participant G as API Gateway
  participant S as Submission Service

  F->>G: GET /api/v1/submissions/{submission_id}
  G->>G: Validate Keycloak JWT
  G->>S: Fetch submission status for caller
  alt Submission belongs to user or caller is authorized
    S-->>G: Submission status and available result projection
    G-->>F: 200 SubmissionStatusResponse
  else Missing or not visible
    S-->>G: Not found
    G-->>F: 404 SUBMISSION_NOT_FOUND
  end
```

## Fetch Leaderboard

```mermaid
sequenceDiagram
  autonumber
  participant F as Frontend
  participant G as API Gateway
  participant L as Leaderboard Service

  F->>G: GET /api/v1/leaderboard
  G->>G: Validate Keycloak JWT
  G->>L: Fetch ranked XP entries
  L-->>G: Leaderboard entries
  G-->>F: 200 LeaderboardResponse
```

## Common Gateway Rejections

```mermaid
sequenceDiagram
  autonumber
  participant F as Frontend
  participant G as API Gateway

  alt Missing or invalid JWT
    F->>G: API request without valid Bearer token
    G-->>F: 401 AUTH_UNAUTHORIZED
  else Authenticated but not allowed
    F->>G: API request for unauthorized resource
    G-->>F: 403 AUTH_FORBIDDEN
  else Rate limit exceeded
    F->>G: Too many requests
    G-->>F: 429 RATE_LIMITED
  end
```
