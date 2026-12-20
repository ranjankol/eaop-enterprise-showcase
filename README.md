# EAOP Enterprise Showcase
 
EAOP is a synthetic incident-operations demo. It brings together logs, metrics, deployment history, and operational knowledge so an operator can investigate an incident and request a remediation plan. A separate approver reviews the request before the action can run against the simulator.
 
## Demo workflow
 
1. Create a synthetic incident in the React dashboard.
2. Investigate it using evidence from MCP tools and the knowledge base.
3. Review and approve the proposed action with a separate approver account.
4. Execute a simulated rollback, restart, or bounded scaling action.
5. Inspect the recorded decision, execution result, and audit history.
 
## Architecture
 
| Component | Role |
| --- | --- |
| Java and Spring Boot | Incident lifecycle, access control, approvals, execution grants, and audit history |
| Python, FastAPI, and LangGraph | Investigation workflow and persistent human-review checkpoints |
| TypeScript MCP services | Evidence tools and simulated remediation |
| PostgreSQL and Qdrant | Incident and workflow persistence, and knowledge retrieval |
| React, Jaeger, Prometheus, and Grafana | Operator dashboard and local observability |
 
## Milestone 3 verification
 
- Java unit tests passed 70 cases, with 96.4% line coverage and an enforced 80% minimum.
- The local Helm acceptance run verified the browser workflow, all three simulated actions, and 12 read-only MCP contracts.
- A pending approval survived an AI service restart. An unused grant expired during a simulator outage, and the simulator recovered.
 
The demonstration uses synthetic data and ran locally. Implementation source is kept local.
