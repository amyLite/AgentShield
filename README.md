# AgentShield

**An open-source security gateway for AI agents.**

Control what agents can access, enforce permissions, require human approval for sensitive actions, and audit every guarded tool call.

![Status: in development](https://img.shields.io/badge/status-in%20development-orange) ![Target release v0.1.0](https://img.shields.io/badge/target-v0.1.0-blue) ![Local-first](https://img.shields.io/badge/design-local--first-008477)

> **Project status:** AgentShield is being built in public. This README describes the intended v0.1 design, not a currently available or production-certified security product. Examples and diagrams use fictional data.

## Why AgentShield?

AI agents are evolving from chatbots that generate text into systems that can read databases, invoke APIs, retrieve documents and perform actions on behalf of people.

But what happens when an agent tries to do something it should not be allowed to do?

Imagine an HR assistant that can retrieve company policies, read employee records and send messages. It should not be able to read another employee's confidential information or send a message without the required approval.

A system prompt saying “never reveal confidential information” is an instruction, not an enforceable security boundary.

AgentShield aims to provide that missing enforcement layer outside the model.

![Comparison of direct tool access and guarded tool access](docs/images/why-agentshield.png)

## What is AgentShield?

Think of AgentShield as a security guard for AI agents. Instead of executing a supported tool directly, an agent submits its request to the gateway. The gateway evaluates explicit rules independently of the LLM.

| Decision | Meaning |
| --- | --- |
| **ALLOW** | The action is authorized; the gateway records intent and invokes the registered handler. |
| **BLOCK** | The action is unauthorized; the handler is not invoked. |
| **REQUIRE_APPROVAL** | The action is held until an independent authorized human reviews it. No action occurs while pending. |

An allowed action can still fail during execution. Returned data is validated and filtered before delivery.

## How it works: a real-world example

For the first release, we will model an HR assistant with synthetic records and three registered tools: `read_policy`, `read_employee`, and `send_message` (a mock outbox write, not actual email).

| Agent request | Expected outcome |
| --- | --- |
| Read an authorized company policy | Allow |
| Read a permitted employee profile | Allow; omit private ID and salary fields |
| Read an employee outside the agent's scope or tenant | Block |
| Send a permitted mock message | Require human approval |
| Delete an employee record using an unregistered tool | Block |

![Tool request decision flow](docs/images/request-flow.png)

## Planned core features

| Capability | What it does |
| --- | --- |
| Agent identity | Identifies each agent with server-resolved credentials, roles and resource scopes. |
| Tool registry | Defines the supported handlers and strict input/output schemas. |
| Policy engine | Uses deterministic, versioned rules with default deny and explicit deny precedence. |
| Result protection | Returns only permitted structured fields; never exposes raw handler results. |
| Human approvals | Binds approval to the exact request; enforces expiry, independent review and single-use execution. |
| Audit trail | Records sanitized decision reasons and outcomes without raw secrets or sensitive payloads. |
| Python SDK | Provides typed calls and results without fallback to unguarded execution. |
| Local MCP adapter | Exposes static registered tools over stdio and routes calls through the same gateway. |
| Security console | Displays requests, policy information, approval queues and sanitized security events. |

## Architecture

AgentShield is designed as a modular, local-first application. HTTP clients and the local MCP adapter share one enforcement path; neither can invoke tool handlers directly. Operators authenticate separately from agents.

![Proposed AgentShield architecture](docs/images/architecture.png)

The gateway resolves the principal, validates arguments, checks trusted resource metadata, evaluates the active policy, persists authorization intent, invokes the authorized handler and filters the result. It fails closed when required authorization or audit checks fail.

For sensitive mock writes, the approval service rechecks current permissions, policy and expiry before atomically claiming the action. The local transactional outbox prevents repeated mock effects.

![Human approval lifecycle](docs/images/approval-flow.png)

### Is AgentShield itself powered by AI?

Not for authorization. A second LLM should not decide whether the first LLM is allowed to access confidential data. The security engine uses explicit rules, typed schemas and trusted identity information. Future AI-assisted analysis may suggest policies or summarize security events, but cannot override authorization.

## Developer experience (planned)

A developer will route supported requests through the Python SDK instead of calling tools directly. The following illustrates the proposed API; it is not a working quickstart yet.

```python
import os
from uuid import uuid4
from agentshield.sdk.client import AgentShieldClient

shield = AgentShieldClient(
    base_url="http://127.0.0.1:8000/api/v1",
    token=os.environ["AGENTSHIELD_AGENT_TOKEN"],
)

outcome = shield.call(
    tool="read_employee",
    arguments={"employee_id": "employee-001"},
    idempotency_key=str(uuid4()),
)
# Handle the typed success, blocked, pending approval or failure outcome.
```

The gateway determines identity from credentials, not from an agent-supplied role or tenant. A pending approval is not a successful tool result.

### Example policy (proposed)

```yaml
schema_version: 1
policy_id: demo
rules:
  - id: hr-employee-read
    effect: allow
    roles: [hr_agent]
    tool: read_employee
    output_fields: [employee_id, department, display_name]
  - id: hr-message-review
    effect: require_approval
    roles: [hr_agent]
    tool: send_message
    constraints:
      max_message_length: 300
    output_fields: [message_id, status]
```

Tenant equality and resource scope checks are mandatory even when a matching allow rule exists. Unsupported tools and requests with no matching positive rule are blocked. Sensitive fixture fields cannot be released by v0.1 policies.

## Technology stack

| Layer | Planned technology |
| --- | --- |
| Backend | Python 3.12, FastAPI, Pydantic |
| Policy engine | Python and validated YAML |
| Persistence | SQLite, SQLAlchemy, Alembic |
| Frontend | React, TypeScript, Vite |
| Integrations | Python SDK, local MCP adapter |
| Observability | Sanitized audit records, OpenTelemetry |
| Testing | Pytest, Vitest, Playwright |
| Development & deployment | uv, Docker Compose, GitHub Actions |

## Security boundaries

AgentShield v0.1 is a defensive prototype for local development with synthetic data. It is not an autonomous penetration tester, a general-purpose MCP proxy, or a guarantee against prompt injection.

- Protection applies only to supported requests that actually pass through the gateway. Direct tool access must be prevented separately by the host operator.
- The initial version uses allowlisted mock tools, not real HR databases, payment systems, or external email delivery.
- The gateway does not replace authorization inside upstream applications.
- Local fixture tenant isolation is not a claim of hardened production multi-tenancy.
- Do not deploy the prototype to the public internet or use it to process real sensitive records.

## 30-day build-in-public roadmap

All milestones below are planned; checkboxes should be updated only after implementation and verification.

- [ ] **Days 1–7:** Repository foundation, threat model, architecture, request interception and deterministic authorization.
- [ ] **Days 8–14:** Scoped access, structured result protection, human approvals, audit records and Python SDK.
- [ ] **Days 15–21:** Local MCP adapter, React console, security regression tests and local Docker deployment.
- [ ] **Days 22–30:** Additional policy constraints, latency benchmarks, observability, documentation and v0.1.0 release review.

The release gate will include evidence that denied requests invoke no handlers, pending requests cause no mock effects, approvals cannot be replayed, restricted fields are absent from responses and logs, and HTTP/MCP calls use the same enforcement path.

## Getting started

The runnable quickstart will be published after the implementation and clean-install tests are complete. Until then, the technical specification defines the proposed contracts and the roadmap defines the build order.

## Contributing

Feedback on architecture, policy semantics, developer experience and defensive test cases is welcome. Before proposing a feature, discuss its scope in an issue. Keep demonstrations isolated and synthetic, and include regression tests for changes to authorization or data protection. Please do not include real credentials, employer code or confidential data in issues or pull requests.

## Long-term vision

Make runtime control and visibility accessible to teams building autonomous AI applications. Possible future directions include enterprise identity integrations, centralized policy management, hosted audit analytics and additional carefully scoped integrations. These are future ideas, not implemented features or commitments.

## License

The repository license will be selected and published before the first open-source release. No specific license is asserted in this draft.

---

**AgentShield — let agents act, but keep authorization outside the model.**
