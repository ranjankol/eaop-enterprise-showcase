![EAOP Enterprise. AI investigates, people approve. Local verification includes 96.4% Java line coverage, 12 read-only MCP contracts, and three simulated actions.](assets/eaop-social-card.png)

# EAOP Enterprise

**An AI-assisted incident response project with independent human approval and an auditable execution trail.**

EAOP turns logs, metrics, deployment history, and operational knowledge into an investigation a responder can review. A separate approver must authorize the proposed action. Java owns the approval decision and records the result of the simulated execution.

[See the demo](#see-the-demo) · [Explore the architecture](#architecture) · [Review the verification](#what-i-verified)

## See the demo

A synthetic payments incident starts with ledger timeouts. EAOP correlates connection-pool errors and saturation with a recent configuration change, then proposes a rollback to the prior fixture revision. An independent approver reviews the plan. The operator executes the simulated rollback, and the dashboard records the approval, grant consumption, and result.

[![EAOP dashboard showing a synthetic payments investigation, evidence, proposed rollback, and execution history](assets/eaop-dashboard-demo.png)](assets/eaop-dashboard-demo.png)

*Actual capture from the local browser acceptance workflow. Click the image to inspect the evidence and timeline at full size.*

## Architecture

```mermaid
flowchart LR
    UI["React dashboard"] --> API["Spring Boot<br/>Incidents, approvals, audit"]
    API -->|Investigation request| Graph["FastAPI + LangGraph"]
    Graph --> Read["Read-only MCP tools<br/>Logs, metrics, deployments"]
    Graph --> Knowledge["Qdrant<br/>Operational knowledge"]
    Graph --> Checkpoints["Workflow PostgreSQL<br/>Review checkpoints"]
    API --> Business["Business PostgreSQL<br/>Evidence, decisions, outcomes"]
    API -->|Scoped grant via FastAPI| Simulator["Remediation MCP<br/>Synthetic actions"]
    Simulator -->|Consume grant and persist result| API
```

| Engineering decision | What it enabled |
| --- | --- |
| Independent approval and scoped, one-use grants | The reviewer and operator have separate roles. Java checks eligibility, commits the simulator mutation once, and records its outcome. |
| Durable checkpoints and a transactional outbox | A pending review can survive an AI service restart and resume from Java’s recorded decision. |
| Reconciliation after an unconfirmed response | The application consults the persisted execution record. An unused grant can expire without a second mutation. |
| Cross-service observability | OpenTelemetry connects requests across Java, FastAPI, and the evidence services. Jaeger, Prometheus, and Grafana expose the local evidence. |

## What I verified

| Evidence | Result |
| --- | --- |
| Java unit suite | **70 tests passed**. JaCoCo measured **96.4% line coverage** (451 of 468 lines). Maven enforces an 80% minimum. |
| Local Helm acceptance | Chrome completed the two-role workflow over HTTPS. All **12 read-only MCP contracts** and **3 simulated actions** passed. |
| Failure recovery | A pending review resumed after an AI restart. During a simulator outage, an unused grant expired and repeat execution was denied. |
| Synthetic performance sample | **12 of 12** expected plans, at concurrency 3 with inference disabled. The investigation median was **265.58 ms** and p95 was **341.87 ms**. |

The benchmark covers a small local fixture workload. The demonstration uses synthetic data and runs remediation against simulator state. The implementation repository is private.

**Stack:** Java 21 · Spring Boot · Python · FastAPI · LangGraph · TypeScript · MCP · React · PostgreSQL · Qdrant · Docker Compose · Kubernetes · Helm
