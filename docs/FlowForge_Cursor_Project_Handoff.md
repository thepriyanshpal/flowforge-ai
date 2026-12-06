# FlowForge AI — Project Handoff for Cursor

**Purpose:** This document transfers the current ChatGPT project context into the FlowForge AI repository so work can continue in Cursor without reconstructing the decisions from chat history.

**Document status:** Working handoff, December 2026  
**Project stage:** Product definition and architecture design; implementation has not started.  
**Important:** Treat decisions marked “proposed” or “initial” as design baselines, not immutable truths. Challenge them when evidence or implementation reveals a better approach.

---

# 1. Project overview

## Product definition

**FlowForge AI** is a visual, AI-enabled workflow orchestration platform that lets users design, execute, and monitor complex business processes across multiple systems using configurable components, APIs, conditional logic, and AI-powered operations.

Core promise:

> Turn complex, repetitive business processes into configurable, observable, and reliable automated workflows.

Users build workflows by connecting nodes in a visual editor. The platform validates and executes those workflows, manages state and failures, supports integrations and human approvals, and exposes execution history.

FlowForge is intended to be a general-purpose workflow platform, not a hardcoded incident-management tool.

## Primary engineering objective

Build a serious backend/SDE-oriented project demonstrating:

- Backend architecture and API design.
- Workflow orchestration and graph algorithms.
- Durable execution and recovery.
- Database modelling and transaction design.
- Concurrency and distributed-systems fundamentals.
- AI integration with structured outputs and validation.
- Integrations, security, observability, testing, and deployment.
- Clear technical reasoning and documented trade-offs.

The user wants to understand and defend every major design decision. Do not blindly generate large amounts of code. Explain the problem, alternatives, trade-offs, and implementation plan before coding.

## Product ambition versus commercial validation

FlowForge is a strong engineering project concept, but its commercial differentiation and willingness to pay have not been validated. Do not describe it as a proven startup.

Commercial validation should happen alongside engineering by investigating actual customer workflows, current tools, operational costs, failure rates, and willingness to pay.

---

# 2. Product direction and target users

## Initial target audience

- Developers.
- Automation engineers.
- Technical operations teams.

Longer-term ambition: make workflow creation accessible to non-technical business users too.

## Core problems to solve

1. Repetitive operational processes.
2. Complex automation spanning multiple systems.
3. Unreliable automation that fails, loses state, repeats side effects, or cannot recover.

Reliable execution and recovery are core product capabilities, not optional future enhancements.

## Core capabilities

1. Visual workflow builder.
2. Workflow execution engine.
3. Reliability and recovery.
4. AI processing.
5. Integrations and extensibility.
6. Execution monitoring and observability.

Build progressively. Do not attempt hundreds of integrations or a marketplace in the MVP.

## Product principles

- Simple for workflow builders, sophisticated underneath.
- Deterministic business logic controls important actions.
- AI handles tasks involving unstructured information, such as classification and extraction.
- AI output must be validated before it influences consequential operations.
- A successful API call does not necessarily mean the business process succeeded.
- Verify business outcomes before marking workflows resolved.

---

# 3. Flagship use case

## Intelligent, state-aware incident resolution

This use case is inspired by a real-world internal automation pattern the user encountered, but FlowForge must be independently designed and implemented using synthetic data and simulated systems.

Do not use employer/client proprietary code, internal ATR implementation details, credentials, confidential processes, or real production data.

### Generalized workflow

1. Receive an incident through a webhook or ticketing API.
2. Classify the incident and extract structured information, such as order ID and issue type.
3. Inspect the order's current state through a simulated order-management API.
4. Evaluate eligibility and select a compatible predefined remediation workflow.
5. Execute the selected remediation operation.
6. Verify whether the order actually progressed to the expected state.
7. Update the ticket if resolved; otherwise escalate to a human.

Key insight: this is not merely AI ticket classification. It is classification + state inspection + state-aware routing + controlled remediation + outcome verification.

## Additional demo workflows

These should run on the same reusable platform:

- Intelligent invoice processing.
- E-commerce order fulfillment.
- IT incident remediation.
- Customer support automation.

Do not build separate hardcoded products for each use case. Build reusable engine capabilities and demonstrate them through a small number of workflows.

---

# 4. Technology direction

Initial technology preferences:

| Area | Initial choice |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS |
| Visual workflow editor | React Flow |
| Core backend | Java 21, Spring Boot |
| API | REST |
| Database | PostgreSQL, JSONB where appropriate |
| AI service | Python, FastAPI |
| AI provider | OpenAI API initially |
| Worker execution | Background worker pool |
| Messaging | Kafka later, only when justified |
| Cache | Redis later, only when justified |
| Containers | Docker, Docker Compose |
| Local Kubernetes | Kind or Minikube |
| Cloud | AWS later, if justified |
| CI/CD | GitHub Actions |
| Observability | OpenTelemetry, Prometheus, Grafana |
| Testing | JUnit, Testcontainers, k6 |

## Architecture style

Use a **modular monolith** for the core backend initially.

Potential logical modules:

- Identity and Access.
- Workspace Management.
- Workflow Management.
- Workflow Validation.
- Execution Orchestration.
- Execution State.
- Integration Management.
- AI Integration.
- Observability.

A separate AI service may be appropriate. Workers can initially run as a separate process/deployment while sharing the core codebase and domain modules.

Avoid premature microservices. Extract services only when scaling, isolation, deployment, or ownership needs justify it.

---

# 5. Multi-tenancy

Basic multi-tenancy is included from the beginning.

Initial requirements:

- User registration and authentication.
- Multiple workspaces.
- Workspace membership.
- Owner and Member roles.
- Workflows and executions associated with a workspace.
- Server-side authorization for every workspace-scoped operation.
- Cross-workspace isolation tests.

Defer enterprise SSO, complex organizational hierarchies, and granular permission systems.

---

# 6. Workflow graph and node model

## Graph model

Use a Directed Acyclic Graph (DAG) initially.

- Node: individual operation.
- Edge: directed dependency/connection.
- Workflow: graph of nodes and edges.
- Workflow version: immutable published graph definition.

Arbitrary cycles are prohibited initially. Controlled loops can be added later with explicit iteration limits and well-defined semantics.

## Node categories

Potential future categories:

- Triggers: manual, webhook, schedule, email, database event.
- AI: LLM, classification, extraction, RAG, summarization.
- Integrations: HTTP, PostgreSQL, Slack, Gmail, Salesforce, GitHub.
- Logic: if/else, switch, loop, filter, merge, parallel.
- Human interaction: approval, form input, review, assignment.
- Data operations: transform, validate, parse JSON, map fields, store.

Do not hardcode the engine around a fixed set of four nodes. The engine should be independent of node capabilities.

## Initial candidate node types

1. Webhook Trigger.
2. Manual Trigger.
3. HTTP Request.
4. LLM / AI Processing.
5. Condition.
6. Data Transformation.
7. Database Operation.
8. Human Approval.
9. Output.

A generic node executor interface is a conceptual starting point:

```java
public interface NodeExecutor {
    NodeType getType();
    NodeResult execute(NodeInput input);
}
```

The orchestrator controls execution and resolves executors through a Node Registry. Node executors perform their operation and return structured results; they do not independently schedule successors.

---

# 7. Decisions already established

## ADR-001: Architecture style

**Decision:** Modular monolith for the core backend initially.

Rationale:
- Clear internal module boundaries.
- Easier local development and testing.
- Avoids premature distributed-system complexity.
- Allows later extraction of workers or services when justified.

## ADR-002: Database choice

**Initial direction:** PostgreSQL.

Rationale:
- Relational integrity and transactions.
- JSONB for workflow definitions and flexible node configuration.
- Mature indexing, locking, and concurrency features.
- Suitable for durable execution state.

Detailed database design is not yet finalized.

## ADR-003: Workflow execution model

**Status:** Accepted as the initial architectural direction; implementation details remain to be validated.

Decision:
- Asynchronous workflow triggering.
- Sequential node scheduling initially.
- DAG-based workflow structure.
- PostgreSQL-backed durable task scheduling initially.
- Background workers.
- Persisted execution state and node outputs.
- Configurable retries.
- Idempotency and reconciliation safeguards.
- Kafka deferred until justified.

### Important distinction

These are separate dimensions:

1. Client interaction: synchronous versus asynchronous.
2. Node scheduling: sequential versus parallel.

Initial choice: asynchronous trigger + sequential node execution.

The client receives HTTP 202 Accepted and an execution ID. It does not wait for the entire workflow to finish.

Workflow CRUD, validation, and status reads remain synchronous HTTP operations. An approval command is synchronous, followed by asynchronous workflow continuation.

### Why asynchronous triggering?

Long-running workflows may take seconds or minutes, include external APIs, or wait for human approval. Keeping the client HTTP request open is unsuitable.

Asynchronous execution does not automatically make a system reliable. Durability, transaction boundaries, recovery, idempotency, and worker coordination provide reliability.

---

# 8. Execution engine design v0.1

This is the current component-design baseline. It should be refined before implementation.

## Responsibilities

| Component | Responsibility |
|---|---|
| Execution API | Accept execution requests and expose status |
| Workflow Validator | Validate graph and node configuration |
| Execution Orchestrator | Coordinate workflow lifecycle |
| Dependency Resolver | Determine node readiness |
| Task Scheduler | Identify and schedule eligible tasks |
| Worker | Execute individual node operations |
| Node Registry | Resolve registered node executors |
| State Manager | Persist execution and node states |
| Retry Manager | Determine retry eligibility |
| Recovery Manager | Recover abandoned tasks |
| Execution Context | Provide trigger data and node outputs |

These are logical modules, not necessarily separate services.

## High-level execution algorithm

```text
START EXECUTION

1. Load immutable published workflow version.
2. Create execution record and initial tasks in one DB transaction.
3. Identify starting node(s).
4. Mark eligible starting tasks READY.

WHILE execution is not finished:

    5. Find READY tasks.
    6. Atomically claim an eligible task.
    7. Resolve node input data from execution context.
    8. Resolve the executor from Node Registry.
    9. Execute the node outside DB transaction.
   10. Persist result and state.
   11. Evaluate outgoing edges.
   12. Resolve downstream dependencies.
   13. Mark selected eligible nodes READY.
   14. Mark unselected branches SKIPPED.
   15. Repeat.

16. Mark workflow COMPLETED, FAILED, WAITING, or CANCELLED.

END EXECUTION
```

This is conceptual pseudocode, not finalized production code.

## Execution context

The execution context provides access to trigger data and persisted node outputs.

Example:

```json
{
  "trigger": {
    "incidentId": "INC-1001"
  },
  "nodes": {
    "classify_incident": {
      "orderId": "ORD-1001",
      "issueType": "PAYMENT_PENDING",
      "confidence": 0.96
    },
    "inspect_order": {
      "orderStatus": "PAYMENT_PENDING",
      "processingStage": "PAYMENT"
    }
  }
}
```

Example expression:

```text
{{nodes.classify_incident.orderId}}
```

Persist node outputs independently. Treat the execution context as a logical view, not necessarily one giant JSON document rewritten after each operation.

## Dependency-resolution rules

A downstream node must not execute until all its incoming edges have been evaluated.

Initial join policy:

`ALL_SELECTED_SUCCESS`

Rules:
1. All incoming edges must be resolved.
2. Selected branches must complete successfully.
3. Unselected branches become SKIPPED.
4. At least one applicable incoming path must exist for the node to execute.
5. If a selected required dependency fails, downstream execution is blocked unless an explicit error-handling path handles the failure.

Example:

```text
          A
          |
          B
          |
          C
         / \
        D   E
         \ /
          F
```

If C selects D and excludes E:
- D executes.
- E becomes SKIPPED.
- F waits until both incoming paths are resolved.
- F can execute after D succeeds and E is marked SKIPPED.

A skipped branch is not a failed branch.

Future join policies such as `ANY_SUCCESS` may be considered later.

## Workflow execution states

- PENDING
- RUNNING
- WAITING
- COMPLETED
- FAILED
- CANCELLED

## Node task states

- PENDING
- READY
- RUNNING
- RETRY_WAIT
- WAITING
- SUCCEEDED
- FAILED
- SKIPPED
- BLOCKED
- CANCELLED

Workflow state and node state are independent.

## Worker coordination

Multiple workers may process different workflow instances simultaneously.

Use PostgreSQL atomic task claiming. `SELECT ... FOR UPDATE SKIP LOCKED` is an initial candidate.

A worker:
1. Claims a READY task.
2. Records worker ID.
3. Assigns a lease expiry.
4. Increments attempt count.
5. Marks task RUNNING.
6. Commits the short claim transaction.
7. Executes the node outside the transaction.
8. Persists the result after verifying current lease ownership.

A worker periodically renews its lease through a heartbeat.

Use a unique lease token or generation number to fence stale workers from overwriting a newer claim's database state.

Do not hold database row locks while executing long HTTP calls or LLM operations.

## Crash recovery and idempotency

Critical failure window:

1. Worker sends external request.
2. External operation succeeds.
3. Worker crashes before persisting SUCCEEDED.
4. Lease expires.
5. Another worker recovers task.

Blind retry may duplicate an external side effect.

Initial strategy:
- Stable idempotency key per logical node operation.
- Same key across retries.
- Query external operation status where possible.
- Reconcile uncertain outcomes before repeating non-idempotent operations.
- Manual intervention when outcome cannot be established safely.
- Do not claim exactly-once side effects across arbitrary external APIs.

Pragmatic delivery model: at-least-once execution attempts with idempotency and reconciliation safeguards.

A lease protects database state from stale workers; it does not by itself prevent external duplicate side effects.

## Transaction boundaries

**Transaction A: Execution creation**
- Create execution.
- Create initial tasks.
- Commit atomically.

**Transaction B: Task claim**
- Lock eligible task.
- Assign worker and lease.
- Mark RUNNING.
- Commit quickly.

**External operation**
- Execute outside the database transaction.

**Transaction C: Node completion**
- Verify lease ownership.
- Persist output.
- Update node status.
- Evaluate outgoing edges.
- Update downstream task readiness.
- Update execution status.
- Commit atomically.

Persisting output and scheduling downstream work must be atomic. Otherwise, a crash can leave a successful node without its successor being scheduled.

## Human approval

Do not occupy a worker thread while waiting for human input.

1. Approval node creates a persisted approval request.
2. Task transitions to WAITING.
3. Execution transitions to WAITING if no other work can progress.
4. Worker releases resources.
5. Authorized user submits approval/rejection.
6. FlowForge validates and records decision.
7. Scheduler resumes execution.

## Initial database entities

- `workflows`
- `workflow_versions`
- `executions`
- `execution_tasks`
- `execution_edge_states`
- `execution_node_outputs`
- `execution_logs`
- `approval_requests`

Potential task fields:

```text
task_id
execution_id
node_id
status
attempt_count
max_attempts
worker_id
lease_token
lease_expires_at
next_attempt_at
started_at
completed_at
error_details
```

Potential execution fields:

```text
id
workflow_version_id
workspace_id
status
input_data
started_at
completed_at
created_at
```

Potential node output fields:

```text
id
execution_id
node_id
output_data
created_at
```

Detailed schema, foreign keys, uniqueness constraints, indexes, tenant isolation, and retention are not finalized.

## Initial failure scenarios to test

- Worker crashes before execution.
- Worker crashes after external success.
- Duplicate trigger received.
- Node returns invalid output.
- AI returns malformed structured output.
- Conditional branch not selected.
- Selected branch fails.
- Human approval pending.
- Workflow edited during execution.
- HTTP 200 but business operation fails.
- Two workers claim tasks concurrently.
- Stale worker attempts completion.

---

# 9. MVP acceptance criteria

## Workflow management

- Create and edit workflows.
- Add, configure, and connect nodes.
- Validate graph structure.
- Publish immutable workflow versions.

## Execution

- Manual and webhook triggers.
- Dependency ordering.
- Node output passing.
- Runtime conditional branching.
- Sequential execution.
- Subworkflow invocation can be considered after core semantics are stable.

## Reliability

- Persist execution state in PostgreSQL.
- Configurable retries.
- Duplicate trigger handling.
- Safe recovery after interruption.
- Avoid blindly repeating completed external operations.
- Traceable execution status and history.

## AI

- Incident classification.
- Structured extraction.
- Schema validation.
- Fallback for uncertain or invalid results.
- AI must not execute arbitrary infrastructure actions.

## Integrations and human interaction

- HTTP API calls.
- Supported database operations.
- Human approval pause/resume.
- Secure credential storage.
- Secret redaction in logs.

## Monitoring

- Inspect execution history.
- Inspect node inputs/outputs with redaction.
- Inspect failures and durations.
- Inspect retry count and final status.

## Important acceptance tests

- Worker crash after two successful nodes.
- Duplicate trigger.
- External side effect succeeds but worker crashes before recording success.
- HTTP 200 response but business problem remains unresolved.
- One branch selected and another skipped before a join node.
- Workflow edited while an older version is executing.

---

# 10. Roadmap

1. Finalize PRD v1.0.
2. Finalize MVP scope and acceptance criteria.
3. Complete system architecture.
4. Complete execution engine component design.
5. Design PostgreSQL schema and constraints.
6. Define API contracts.
7. Define expression language and validation.
8. Create repository structure and development environment.
9. Implement workflow CRUD and versioning.
10. Implement graph validation.
11. Implement sequential execution engine.
12. Implement persistence, worker claims, leases, retries, and recovery.
13. Build visual workflow editor.
14. Integrate AI service.
15. Add integrations and human approval.
16. Add observability and security.
17. Containerize and deploy.
18. Test failure scenarios and performance.
19. Build flagship and additional demo workflows.
20. Conduct commercial validation.

Do not begin implementation until the key execution semantics and database design are reviewed.

---

# 11. How the AI coding assistant should work with this project

The user wants to learn and understand the engineering, not just receive generated code.

Follow this working agreement:

1. Do not generate large codebases in one response.
2. Explain the engineering problem before proposing implementation.
3. Present alternatives and trade-offs for significant decisions.
4. Separate confirmed decisions from assumptions and open questions.
5. Prefer small, reviewable implementation steps.
6. Explain important classes, methods, transactions, and data structures.
7. Write tests alongside features.
8. Ask the user to reason through important design scenarios where useful, but do not turn every step into a quiz.
9. Do not claim production readiness without evidence.
10. Update documentation when implementation changes a decision.
11. Never introduce Kafka, Redis, microservices, Kubernetes, or other infrastructure merely because they look impressive.
12. Keep the code understandable to the user. Never merge code the user cannot explain.

For every feature, use this loop:

**Problem → Concepts → Alternatives → Design → Implementation plan → Code → Tests → Review → Documentation.**

The user is an Associate Software Engineer with experience in Java, Python, Kubernetes, AWS EKS, Kafka, production support, Linux, Grafana, and automation. Explain unfamiliar concepts thoroughly without assuming expertise in distributed workflow orchestration.

---

# 12. Immediate next task

Continue with:

**Database Design v0.1**

Design and review:
- Entity relationships.
- Table definitions.
- Primary and foreign keys.
- Unique constraints.
- Indexes.
- JSONB usage.
- Workspace isolation.
- Workflow version immutability.
- Execution task uniqueness.
- Edge state persistence.
- Node output storage.
- Worker lease and claim fields.
- Transaction boundaries.
- Retention and cleanup.

Before implementation, inspect the execution model for unresolved edge cases, especially:
- Multiple incoming edges and join semantics.
- Failure propagation.
- Retry versus reconciliation.
- Worker lease expiry and stale workers.
- Idempotency-key scope.
- Human approval resumption.
- Atomic persistence of node completion and successor scheduling.

**Do not assume this document is a substitute for the full original chat history.** It is a curated project handoff containing the current decisions and context needed to continue product and architecture work.
