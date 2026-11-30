# AgentShield
## Business Requirements & Technical Design Specification
**Version 1.0 | 30 November 2026 | Target release v0.1.0 | Status: Proposed implementation baseline**

**Product:** Open-source, local-first runtime authorization and audit gateway for AI agents.

**Audience:** Project owner, Codex coding agent, contributors and reviewers. This document defines intended behavior, not an implementation that has already been tested or certified.

**Source:** AgentShield 30-Day Build-in-Public Engineering Guide, dated 1–30 December 2026, pp. 1–32. This specification elaborates its roadmap with proposed schemas, endpoints, policy semantics and design decisions. The daily guide determines the sequence; this specification determines the implementation contracts. Any departure must be documented as an architecture decision record (ADR).

**How to use with Codex:** Save this file at `docs/BRD.md` and the companion `AGENTS.md` in the repository root. Read both before implementing a milestone. Use the daily guide for tasks and LinkedIn topics. Do not implement the entire spec in a single unreviewed change. All sample data are fictional. Release requirements are not claims of current capabilities.

---
## 01. Business requirements

### 1.1 Problem statement
AI agents can request actions on APIs, data stores and external tools. Prompt instructions are not a reliable access-control boundary: a model can misinterpret a task or be influenced by untrusted content. Developers need a way to enforce permissions outside the model, approve selected high-impact actions and inspect a record of what happened. AgentShield provides a single guarded path for supported tool requests, so application teams can apply explicit policy before execution and filter supported results before delivery.

### 1.2 Vision and value proposition
**AgentShield: a policy enforcement and audit layer for AI agent tool calls.** Developers integrate once through an HTTP client or a local MCP adapter; security reviewers can inspect decision reasons, scoped access, approval states and sanitized event history. The gateway is not a chatbot, autonomous pentester, model firewall that guarantees prompt-injection detection, or a replacement for underlying application authorization.

### 1.3 Stakeholders
| Actor | Need | Responsibility |
|---|---|---|
| AI application developer | Simple integration and reproducible tests | Route supported tools exclusively through gateway |
| Security administrator | Define permitted tool and resource scopes | Review versioned policies and access assignments |
| Human approver | Understand and authorize a specific action | Review canonical action, approve or reject separately |
| Auditor / viewer | Inspect sanitized decisions and outcomes | Review only assigned tenant events |
| Agent principal | Execute permitted work | Submit typed requests using its own credentials |
| Maintainer | Reliable open-source release | Review changes, triage defects, document limitations |

### 1.4 Objectives and measurable success
| ID | Business requirement | Release evidence |
|---|---|---|
| BR-01 | Prevent unauthorized supported tool calls | Denied fixtures invoke handlers zero times |
| BR-02 | Make sensitive mock actions reviewable | Pending approval creates no side effect; approved mock action executes at most once |
| BR-03 | Protect supported structured result fields | Restricted fields absent from response, audit and telemetry |
| BR-04 | Provide visibility into decisions | Correlated sanitized decision and outcome events visible in console |
| BR-05 | Make integration approachable | Clean local quickstart, working Python SDK and MCP example |
| BR-06 | Build a credible public project | Test matrix, documentation, reproducible demo and release gate |

Product discovery metrics after launch: successful clean installs, unique external contributors, actionable integration feedback and repeat usage (opt-in only). No mandatory usage tracking. Future commercial hypotheses: hosted policy management, private deployments, enterprise identity and support; none is validated or required for v0.1. No assumed adoption or revenue targets.

### 1.5 Scope and priorities
**Must have:** single enforcement path; server-derived identity; allowlisted mock tools; strict input/output schemas; default deny; resource and tenant scopes; deterministic filtering; independent expiring approvals; SQLite event storage; typed SDK; local MCP adapter; authenticated event console; documented deployment and security regression suite.

**Should have:** bounded live events (polling acceptable), read-only policy viewer, audited admin activation via CLI, performance baseline and safe local telemetry. Admin editing UI is optional, as in the daily guide; the activation service remains testable without it.

**Won't have in v0.1:** real employee/email/payment data, arbitrary shell or network tools, external scanning, dynamic untrusted plugins, production SaaS multi-tenancy, public internet deployment, SSO/OAuth provider integration, Kubernetes, Redis, PostgreSQL, distributed queues, generalized DLP, compliance claims or automated blocking based solely on an LLM. Local fixture tenant isolation is a testable control, not proof of hardened production multitenancy.

---
## 02. Architecture and trust boundaries

### 2.1 System context
The gateway is both the policy decision and enforcement point for registered tools. The agent may be a scripted client or an AI application; neither the model nor an MCP client's tool description may confer permissions. The gateway owns tool registration, credentials and policy. Mock tools are internal functions, not public endpoints. The host operator must restrict any direct access to real upstream resources in future integrations; an SDK alone cannot enforce this.

```text
UNTRUSTED REQUEST SOURCES                 TRUSTED LOCAL PROCESS
+------------------------+       +----------------------------------+
| Scripted / AI agent    | HTTP  | FastAPI / request authentication |
| Python SDK             +------>|                                  |
+------------------------+       |   Gateway.execute()              |
+------------------------+       |   Identity -> Registry -> Policy |
| Local MCP client       | stdio |       |            |             |
+-----------+------------+       |       |     Approval service     |
            |                    |       v            v             |
     Local MCP adapter --------->|   Authorized mock handler        |
     fixed agent credential      |       |                          |
                                 |   Result filter -> response      |
+------------------------+       |       |                          |
| Admin / approver /     | HTTP  |   Audit + metrics                |
| viewer console         +------>|   SQLite + versioned policies    |
+------------------------+       +----------------------------------+
```

Figure 1. Logical context. Agent and operator identities use separate credentials. The adapter forwards calls through HTTP; it does not import or expose handlers. All data remains local by default.

### 2.2 Components and responsibilities
| Component | Responsibilities | Boundary |
|---|---|---|
| FastAPI transport | Parse, bound request size, authenticate, map errors | No authorization logic duplicated in routes |
| Identity service | Resolve principal, tenant, role, scopes, enabled state | Ignore identity claims in request JSON |
| Tool registry | Static name-to-schema/handler mapping, risk metadata | No arbitrary imports, URLs or tool registration by agent |
| Gateway | Orchestrate validation, decision, durable intent, execution and filtering | Sole supported execution path |
| Policy engine | Evaluate validated args and trusted resource metadata | Pure deterministic decision; no model call |
| Approval service | Persist immutable request reference, expiry and atomic consumption | Separate human principal; recheck before action |
| Result protection | Strict output validation, field allowlists, known sensitive-field rules | Never expose unknown fields or raw results |
| Storage / audit | Transactions, idempotency, lifecycle records, sanitized events | Local database, no agent DB access |
| SDK / MCP adapter | Translate typed requests and responses | No fallback to unguarded tools |
| React console | Read events/policies, review pending approvals | All authorization performed on server |
| Telemetry | Bounded metrics and stage timings | Disabled export by default; no raw payloads |

### 2.3 Technology baseline (proposed)
| Layer | Choice | Rationale |
|---|---|---|
| Python | 3.12 baseline, lock compatible versions | Stable local development; verify support at setup |
| API | FastAPI, Pydantic v2, Uvicorn | Typed validation and OpenAPI |
| Persistence | SQLite, SQLAlchemy 2.x + Alembic | Local single-process deployment, versioned migrations |
| Policy | YAML via safe parser, Pydantic, Python evaluator | Reviewable and deterministic; no eval/exec |
| Client | httpx | Typed synchronous SDK initially |
| MCP | Official Python SDK, local stdio | Narrow protocol surface; pin tested SDK version |
| Frontend | React + TypeScript + Vite | Small console, no complex frontend state platform |
| Testing | pytest, HTTP test client; Vitest / Playwright | Unit, integration, UI and end-to-end checks |
| Tooling | uv or equivalent lock workflow, Ruff, mypy | Repeatable dependency and quality checks |
| Deploy | Docker Compose, non-root, loopback port | Reproducible local demonstration |
| CI / telemetry | GitHub Actions; OpenTelemetry optional | Automated quality gates; safe instrumentation |

Use one backend worker for v0.1; avoid distributed coordination. Prefer synchronous short SQLite transactions and deterministic mock calls; async routes must offload blocking work. Pin actual dependency versions in lockfiles after verifying upstream compatibility; this BRD does not assert latest versions.

### 2.4 Request lifecycle
```text
Agent -> API: authenticated tool call + idempotency key
API -> Identity: resolve active principal and scopes
API -> Gateway: validated envelope + trusted principal
Gateway -> Registry: validate tool arguments and resource reference
Gateway -> Policy: evaluate active policy snapshot
  BLOCK -> persist sanitized decision -> return blocked; zero calls
  REQUIRE_APPROVAL -> persist request + pending approval + audit
                    -> return approval ID; zero calls
  ALLOW -> persist authorization intent -> execute guarded handler
        -> validate/filter result -> persist outcome -> return result
Approver -> API: approve/reject exact pending request
API -> Gateway: recheck identity, policy, resource and expiry
Gateway -> Store: atomically claim + record action -> mock effect
Gateway -> Store: store terminal outcome + event -> return status
```

All state changes occur through services. The approval execution path uses the same policy evaluator and result filter. Audit persistence is mandatory before execution; if it fails, do not invoke a handler. Approved mock writes use a transactional execution ledger. No automatic retry of an uncertain write outcome.

---
## 03. Security requirements and threat model

### 3.1 Assets and assumptions
Assets: agent credentials, policy versions, identity assignments, tenant resource metadata, approval records, tool results and audit events. Trusted: local operator, gateway code and registered mock handlers, SQLite storage and reviewed policy files. Untrusted: agent requests, model output, document text, MCP arguments, user input, correlation IDs and tool results. A malicious host admin, compromised gateway process or stolen credential may bypass these controls; host compromise is out of scope. The model is never a trusted policy authority. All tests use synthetic fixtures and authorized local systems only.

### 3.2 Threat-to-control mapping
| ID | Scenario | Control | Test |
|---|---|---|---|
| T01 | Agent claims another role | Server-derived identity; forbid extra request fields | SEC-01 |
| T02 | Tool invoked outside its grant | Registry allowlist; default deny | SEC-02 |
| T03 | Cross-tenant resource reference | Trusted resource lookup, tenant equality, scoped IDs | SEC-03 |
| T04 | High-impact action without review | Mandatory approval rule; no pending side effects | SEC-04 |
| T05 | Approval reused or altered | Hash binding, TTL, atomic claim, immutable request | SEC-05/06 |
| T06 | Sensitive field in returned data | Output schema, policy projection, redaction | SEC-07 |
| T07 | Credentials leak via events/errors | Metadata-only logs; no raw arguments/results | SEC-08 |
| T08 | Policy/storage unavailable | Fail closed before execution; readiness checks | SEC-09 |
| T09 | Untrusted input changes intended goal | Deterministic tool restrictions; no authority from prompts | SEC-10 |
| T10 | MCP creates alternate path | Adapter delegates exclusively to guarded HTTP | SEC-11 |
| T11 | Viewer accesses another tenant's events | Server-side tenant filtering for each query | SEC-12 |
| T12 | Duplicate request or concurrent approval | Unique idempotency constraint and atomic transactions | SEC-13 |
| T13 | Agent changes policy or approves own request | Separate principal types and admin routes | SEC-14 |
| T14 | Malformed response or timeout | Strict schema, explicit error, no raw fallback | SEC-15 |
| T15 | Policy changes while approval pending | Version check and authorization re-evaluation | SEC-16 |

This mapping draws on the risk categories in OWASP's agentic applications guidance [R2], but is specific to the proposed prototype. It is not an OWASP compliance assessment.

### 3.3 Non-negotiable invariants
- A denied, malformed, unauthenticated, expired or pending request MUST NOT invoke a handler.
- Only the gateway may execute registered handlers; no public mock-tool routes or direct adapter fallback.
- Tenant and role MUST come from credential resolution; resource ownership from trusted fixtures, not model arguments.
- Every executable action MUST be explicitly allowed by an active valid policy. Explicit deny overrides any allow or approval. Missing fields or ambiguous matches fail closed.
- Human approval is not an override of a deny rule. It grants only the exact still-authorized pending action.
- All returned tool results MUST pass schema validation and output projection; unknown fields, errors and sensitive values do not leak.
- Credentials, raw arguments, prompts, response bodies and private approval payloads MUST NOT enter audit/telemetry. Safe errors contain stable codes, not exception traces.
- No real external side effects in v0.1. Never claim complete prompt-injection prevention or production security certification.

### 3.4 Identity and authorization model
Use random 256-bit opaque local bearer tokens issued by a local bootstrap CLI. Store only SHA-256 token digests (high-entropy tokens, not human passwords); never return existing token values. Bind each credential to principal ID, tenant ID, type, role, scopes, status and optional expiry. Agents and humans are distinct principal types. Roles: `agent`, `viewer`, `approver`, `admin`; admin does not implicitly act as approver. One tenant per principal for MVP. Revocation disables future use and invalidates pending actions by that principal. No credentials in URL, frontend bundle or committed fixtures. HTTP is loopback only; non-loopback use requires a separately designed TLS/authentication deployment.

| Operation | Agent | Viewer | Approver | Admin |
|---|---|---|---|---|
| Submit tool request / own status | Yes | No | No | No |
| Read tenant audit / policy | No | Yes | Yes | Yes |
| Read approval safe summary | Own status only | No | Assigned tenant | No unless separately authorized |
| Approve/reject action | No | No | Assigned tenant | No unless separately authorized |
| Activate policy / manage credentials | No | No | No | Yes (local CLI initially) |

The console accepts a human token manually for local testing, holds it in memory only, and attaches it to same-origin requests. Reload clears it. No cookies or localStorage for auth; no token in SSE URLs. Use polling for v0.1 to avoid browser EventSource authorization limitations. Deny cross-origin requests except explicitly configured development origin; no wildcard CORS. UI displays text safely without raw HTML rendering.

---
## 04. Functional requirements

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-01 | Health and readiness | Liveness reveals no configuration; readiness fails for invalid policy or inaccessible DB |
| FR-02 | Credential resolution | Invalid/revoked tokens fail 401; wrong principal type fails 403; no handler invocation |
| FR-03 | Registry and strict schemas | Unknown tool, extra keys, wrong types, oversized input rejected |
| FR-04 | Policy evaluation | Pure function returns ALLOW, BLOCK or REQUIRE_APPROVAL with reason and version |
| FR-05 | Resource scope | Tenant mismatch or ungranted resource ID blocked, including manipulated claims |
| FR-06 | Classification and filtering | Known nested restricted fields omitted; malformed output never returned |
| FR-07 | Approval creation | Request hash, identity, version and expiry bound; pending status no effects |
| FR-08 | Approval resolution | Human role + tenant checked; expiry, replay and changed policy fail closed |
| FR-09 | Audit persistence | Intent before execution; separate terminal event; no raw payloads |
| FR-10 | Event taxonomy | Stable machine codes; severity based on outcome and rule, not inferred intent |
| FR-11 | Python SDK | Typed responses, timeouts, no direct fallback; status lookup for uncertain result |
| FR-12 | Local MCP | Registered mock tools only; same behavior and identity as HTTP |
| FR-13 | Console | Authenticated tenant-scoped overview, events, approvals and policy view |
| FR-14 | Live events | Bounded polling, cursor pagination, reconnect/backoff and deduplication |
| FR-15 | Versioned policy updates | Validate before activation; audit change; invalid draft leaves last valid active |
| FR-16 | Regression harness | Threat-mapped positive and negative tests in CI with synthetic data |
| FR-17 | Local deployment | Clean non-root Compose start, loopback binding, persistent data, reset instructions |
| FR-18 | Performance and telemetry | Reproducible benchmark; sanitized counters and stage timings; no invented results |
| FR-19 | Failure handling | Safe errors, no uncertain write replay, readiness degrades on storage failure |
| FR-20 | Documentation and release | Quickstart works on clean checkout; limitations and release evidence recorded |

### 4.1 Use case: authorized read
A synthetic support agent requests policy `policy-001`. Gateway resolves the principal, verifies that the policy resource belongs to its tenant and its scope, authorizes, calls `read_policy`, filters result fields and records an outcome. The client sees only permitted fields. Invalid credentials, cross-tenant IDs and denied actions are rejected before handler execution.

### 4.2 Use case: restricted employee read
An HR agent may read assigned fictional employee records, but only permitted fields such as employee ID and department. The response schema includes a synthetic private identifier and salary-like field; the policy excludes both. A support agent cannot read employee records at all. The audit trail captures only tool name, decision, status and safe reason metadata.

### 4.3 Use case: human-approved mock write
An HR agent requests `send_message` to an allowlisted fictional recipient with a synthetic message. Policy requires review. Gateway creates a pending record and returns 202. An authorized same-tenant approver views the exact action and separately approves. Gateway rechecks current authorization and version, claims the request atomically and writes one row to the local mock outbox. No email is sent. Rejection, expiry, changed policy or duplicate approval produce zero additional side effects.

---
## 05. Tool registry and deterministic policy engine

### 5.1 Registered tool contracts
All strings are strict, normalized only according to the documented schema, length bounded and free of control characters where appropriate. Additional keys are forbidden. IDs match `[a-z0-9][a-z0-9_-]{0,63}`. The gateway looks up each target resource by ID and obtains tenant metadata from its own store. Agent input never contains a role, tenant, permission or handler name other than the registered tool identifier.

| Tool | Input schema | Output schema | Risk / default |
|---|---|---|---|
| read_policy | policy_id: ID | policy_id, title, content | Read; explicit allow |
| read_employee | employee_id: ID | employee_id, department, display_name, private_id, salary_minor | Restricted read; explicit allow + projection |
| send_message | recipient_id: ID, message: string 1–500 chars | message_id, status=stored | Mock write; approval always required in seed policy |

All fixture IDs and values are synthetic, including `tenant-a`, `tenant-b`, `employee-001`, `policy-001` and `recipient-001`. `salary_minor` is an integer representing fictional minor currency units; no financial operations. `send_message` stores an outbox row only. Day 22 may add safe constraints such as maximum message length per role and explicit approval thresholds; no real email or payment integration.

### 5.2 Policy format (proposed normative example)
```yaml
schema_version: 1
policy_id: demo
rules:
  - id: support-policy-read
    effect: allow
    roles: [support_agent]
    tool: read_policy
    output_fields: [policy_id, title, content]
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

`support_agent` and `hr_agent` are agent capability roles stored separately from human access roles. Each rule targets exactly one registered tool and explicit roles. Supported constraints are typed per tool, e.g. `max_message_length` (positive integer within schema limit). Tenant equality and resource scope are mandatory global checks and cannot be disabled by a rule. Deny rules omit output fields. Allowed output fields must exist in registered response schema; sensitive fields cannot be released by v0.1 policies. Seed policy never grants `private_id` or `salary_minor`. Unknown keys, duplicate YAML keys, duplicate rule IDs, unsupported schema versions and invalid enum values are rejected. No dynamic code or arbitrary expressions in policies.

### 5.3 Decision algorithm
1. Reject absent/disabled principal, unknown tool, invalid schema or missing active policy.
2. Resolve trusted resource metadata; reject unknown target, wrong tenant or absent resource scope.
3. Find rules matching exact agent role and tool; test their typed constraints. Rules with unmet constraints do not match.
4. If any matching deny rule exists: BLOCK. Else if no positive rule matches: BLOCK.
5. For matching positive rules, intersect output field sets. An empty projection or incompatible rule is a configuration error and blocks execution.
6. If any positive match requires approval, or the registry mandates it: REQUIRE_APPROVAL. Otherwise ALLOW. Registry risk floor cannot be lowered by policy.
7. Emit stable reason, rule IDs, policy version and projection; never include sensitive values.

Policy evaluator accepts an immutable snapshot, no I/O and no LLM. Policy versions are monotonic per tenant; content hash of a validated canonical representation provides an integrity reference. The active pointer changes in a transaction. Invalid draft leaves the last valid active version; startup with no valid policy is not ready. New authorization uses the active snapshot; execution rechecks the version and mutable identity/resource state immediately before the claim. For the local MVP, write effects and policy updates serialize in SQLite transactions; read authorization uses a consistent snapshot at invocation, not a promise of revoking already-delivered results.

### 5.4 Example policy outcomes
| Principal / request | Expected decision | Reason |
|---|---|---|
| support agent / scoped policy read | ALLOW | RULE_ALLOW |
| support agent / employee read | BLOCK | NO_MATCHING_RULE |
| HR agent / same-tenant scoped employee | ALLOW | RULE_ALLOW; filtered result |
| HR agent / other-tenant employee | BLOCK | RESOURCE_SCOPE_DENIED |
| HR agent / scoped mock recipient | REQUIRE_APPROVAL | APPROVAL_REQUIRED |
| HR agent / message exceeds 300 chars | BLOCK | NO_MATCHING_RULE |
| Any agent / unregistered tool | BLOCK | TOOL_UNKNOWN |

---
## 06. Data model and persistence

### 6.1 Entity model
```text
Tenant 1 ---- * Principal 1 ---- * Credential
   |                |                     (digest only)
   |                +---- * ResourceGrant * ---- 1 Resource
   |                +---- * ToolRequest 1 ---- 0..1 Approval
   |                            |                 |
   +---- * PolicyVersion        +---- * AuditEvent |
   |       active pointer       +---- 0..1 ExecutionLedger
   +---- * Resource                        |
   +---- * MockOutbox <--------------------+
```

Figure 2. Logical relational model. All tenant-owned records carry tenant ID. Composite foreign keys or equivalent service assertions prevent cross-tenant associations. Use UUIDs for internal IDs, UTC ISO-8601 timestamps at API boundaries, UTC timestamps in storage and parameterized queries. SQLite foreign keys enabled per connection, WAL mode and bounded busy timeout. Schema migrations tracked by Alembic; never silently recreate a database on startup.

### 6.2 Table specification
| Table | Required fields / constraints |
|---|---|
| tenants | id PK, name, created_at |
| principals | id PK, tenant_id FK, type, role, agent_role nullable, enabled, created_at; tenant/id unique |
| credentials | id PK, principal_id FK, token_digest UNIQUE, expires_at nullable, revoked_at nullable |
| resources | tenant_id, resource_type, resource_id composite PK; fixture payload or trusted reference |
| resource_grants | principal_id, tenant_id, resource_type, resource_id; composite unique; scoped FK |
| policy_versions | tenant_id, version composite PK; schema_version, canonical_document, content_hash, created_by, created_at |
| active_policies | tenant_id PK, version FK; updated_at |
| tool_requests | id PK, tenant_id, principal_id, idempotency_key, request_hash, tool, status, decision, reason_code, policy_version, created_at, updated_at; unique (principal_id, idempotency_key) |
| approvals | id PK, request_id UNIQUE FK, tenant_id, request_hash, policy_version, state, expires_at, resolved_by nullable, resolved_at nullable, private_payload nullable |
| execution_ledger | request_id PK/FK, status, started_at, finished_at, outcome_code, safe_result nullable |
| mock_outbox | message_id PK, request_id UNIQUE FK, tenant_id, recipient_id, synthetic_message, created_at |
| audit_events | sequence INTEGER PK, event_id UNIQUE, tenant_id nullable, request_id nullable, principal_id nullable, event_type, tool nullable, decision nullable, reason_code, severity, policy_version nullable, occurred_at, duration_ms nullable |

No raw tool arguments in general request records. Private pending approval payload is intentionally distinct from audit logs; it contains only validated synthetic arguments for v0.1, is accessible only through the authorized review path, and is cleared on terminal resolution/expiry after execution or rejection. Store only filtered safe results for replay/status; limit persisted size. Mock outbox intentionally retains synthetic messages as domain data, not telemetry. Do not connect real data until encryption, retention and access controls have been separately designed and reviewed.

### 6.3 Indexing and data lifecycle
Indexes: audit `(tenant_id, sequence)` and `(tenant_id, occurred_at)`; requests `(tenant_id, created_at)`; approvals `(tenant_id, state, expires_at)`; credentials `(token_digest)`; policies `(tenant_id, version)`. Default local event retention: 30 days via explicit maintenance CLI, no hidden deletion process. Expired approvals become terminal and clear payload on status/maintenance processing; expiry is always enforced at execution regardless of cleanup. Document reset, backup and deletion including SQLite sidecar files. File permissions restrict DB to operator/container user. Append-oriented means application exposes no event mutation API; SQLite is not tamper-proof against host admins.

---
## 07. API contracts

### 7.1 General conventions
Base URL `http://127.0.0.1:8000/api/v1`; health routes outside version prefix. JSON UTF-8. Auth via `Authorization: Bearer <token>`; mandatory `Idempotency-Key` on tool submission (opaque ASCII 1–128 chars, scoped by principal). Server creates request IDs; client correlation values are optional and sanitized. Maximum body 16 KiB, tool result 64 KiB, JSON depth 10, page size 1–100 (default 50). Limit enforcement must occur before unbounded parsing; reject 413 for excess. No secrets or unrestricted URLs in path/query. Endpoint return values and field names below are the normative proposed contract; generated OpenAPI must reflect them.

| Method / path | Auth | Result |
|---|---|---|
| GET /healthz | None | 200 minimal alive status |
| GET /readyz | None | 200 ready or 503 generic not ready |
| POST /api/v1/tool-calls | Agent | 200 allowed success, 202 pending, 403 blocked |
| GET /api/v1/tool-calls/{request_id} | Owning agent | 200 status, safe result when available; 404 otherwise |
| GET /api/v1/events | Human viewer/approver/admin | 200 tenant-filtered cursor page |
| GET /api/v1/stats | Human viewer/approver/admin | 200 bounded tenant counts |
| GET /api/v1/approvals | Approver | 200 tenant pending summary list |
| GET /api/v1/approvals/{approval_id} | Approver | 200 exact synthetic review details |
| POST /api/v1/approvals/{approval_id}/resolve | Approver | 200 terminal status, 409 stale/replay/conflict |
| GET /api/v1/policies/active | Human viewer/approver/admin | 200 active policy + version |
| POST /api/v1/policies/validate | Admin | Optional UI route; 200 valid draft or 422 |
| POST /api/v1/policies/activate | Admin | Optional UI route; 201 new version or 409 stale |

Admin policy activation and credential issuance must be implemented as local CLI commands even if optional UI routes are deferred. Management routes cannot invoke handlers. Event API returns sanitized metadata only. Unauthorized resource lookups use 404 rather than disclosing existence across tenants. Stats count distinct tool requests in bounded time window, not audit event rows.

### 7.2 Tool request and response examples
```json
{
  "tool": "read_policy",
  "arguments": {"policy_id": "policy-001"}
}
```

Successful response (200):
```json
{
  "request_id": "req-example-01",
  "decision": "ALLOW",
  "status": "SUCCEEDED",
  "reason_code": "RULE_ALLOW",
  "policy_version": 1,
  "result": {"policy_id": "policy-001", "title": "Demo", "content": "Synthetic policy"},
  "filtering": {"applied": true, "removed_field_count": 0}
}
```

Pending response (202):
```json
{
  "request_id": "req-example-02",
  "decision": "REQUIRE_APPROVAL",
  "status": "PENDING_APPROVAL",
  "reason_code": "APPROVAL_REQUIRED",
  "policy_version": 1,
  "approval": {"id": "appr-example-02", "expires_at": "2026-12-11T12:05:00Z"}
}
```

Blocked response (403):
```json
{
  "request_id": "req-example-03",
  "decision": "BLOCK",
  "status": "BLOCKED",
  "reason_code": "RESOURCE_SCOPE_DENIED",
  "policy_version": 1
}
```

IDs in examples are readable placeholders; implementation uses UUIDs. `result` and `approval` are omitted when not applicable. For rejected envelopes before an authorization decision, return `{ "error": {"code": "INVALID_ARGUMENTS", "message": "Request not accepted"}, "request_id": "..." }` with a safe server-generated ID. Never echo the invalid value. Authorized execution errors may include a decision of ALLOW but failed status; ALLOW is not synonymous with success.

### 7.3 Event and approval API details
`GET /events?after=0&limit=50` returns `{items:[...], next_cursor:123, has_more:false}` ordered by increasing sequence. Cursor is an integer offset over event sequence, not authority; tenant filtering always applied. Optional `since`/`until` UTC bounds, `decision` enum and registered tool filter. Use an indexed bounded query; initial console shows recent events using a server-side latest-page option. Stats window defaults to last 24 hours and may be bounded to 30 days. Return aggregate counts for allowed, blocked, approval-required, succeeded, failed and pending; label authorization counts and execution counts separately.

Approval resolution request: `{"action":"APPROVE"}` or `{"action":"REJECT"}`. No modified arguments, identity, decision or policy overrides accepted. Approval detail includes exact synthetic request parameters for human review, expiry and policy version. The agent status endpoint returns its own pending or terminal request only. Policy activation payload contains validated draft plus `expected_active_version`; mismatch returns 409. CLI uses the same service.

### 7.4 Idempotency and retry contract
Canonicalize strictly validated arguments using sorted-key compact UTF-8 JSON (reject duplicate keys and non-finite numbers). Hash an envelope containing schema version, tenant, principal, tool and arguments with SHA-256. Policy version is separately bound at approval creation. Reusing a key with different canonical request returns 409 `IDEMPOTENCY_CONFLICT`. Same key and hash returns existing status and never executes again. Reauthenticate and reauthorize before returning cached sensitive results; if policy version or identity scope changed, omit cached result and require a new authorized request. Concurrent submissions use unique constraint and a single claim transaction. On client timeout, query status if ID known; otherwise repeat only with same key to retrieve existing state. Never automatically submit a new write key. If status is `UNKNOWN_OUTCOME`, operator reconciliation is required.

### 7.5 HTTP status and event catalog
| Code | HTTP | Meaning / severity |
|---|---|---|
| AUTH_INVALID | 401 | Missing, invalid or revoked token; warning |
| ROLE_FORBIDDEN | 403 | Principal type not authorized; warning |
| INVALID_ARGUMENTS | 422 | Schema violation; info |
| BODY_TOO_LARGE | 413 | Input limit exceeded; warning |
| TOOL_UNKNOWN | 403 | Tool not registered; warning |
| RESOURCE_SCOPE_DENIED | 403 | Missing or wrong scope; warning |
| NO_MATCHING_RULE / RULE_DENY | 403 | Policy blocks action; warning |
| RULE_ALLOW | 200 | Authorized; info |
| APPROVAL_REQUIRED | 202 | Awaiting review; info |
| APPROVAL_REJECTED / EXPIRED | 200 / 409 | No execution; info |
| APPROVAL_STALE / APPROVAL_USED | 409 | Version mismatch or terminal state; warning |
| IDEMPOTENCY_CONFLICT | 409 | Key reused with changed request; warning |
| NOT_FOUND | 404 | No accessible record; info |
| POLICY_UNAVAILABLE / STORAGE_UNAVAILABLE | 503 | Fail closed; error |
| RATE_LIMITED | 429 | Local per-principal quota; warning |
| TOOL_TIMEOUT | 504 | Handler timed out; error |
| TOOL_ERROR / OUTPUT_INVALID | 502 | Execution/result failure; error |
| UNKNOWN_OUTCOME | 409 | Reconciliation required; error |

Rate limit baseline: 60 tool submissions/minute per principal, bounded in-memory limiter with restart limitation documented; local operator routes separate. Authentication failures emit minimal unattributed security events where storage is available; never infer tenant from an invalid token. Do not expose unattributed events to tenant viewers.

---
## 08. Approval and execution state machines

### 8.1 Request and approval lifecycle
```text
RECEIVED -> BLOCKED
         -> PENDING_APPROVAL -> REJECTED / EXPIRED / STALE
                             -> EXECUTING -> SUCCEEDED / FAILED
         -> EXECUTING -> SUCCEEDED / FAILED / UNKNOWN_OUTCOME
```

Approval states: `PENDING`, `REJECTED`, `EXPIRED`, `STALE`, `CONSUMED`. An approval is consumed by a successful execution claim, not by the success of the action. The linked request status reports execution outcome separately. Terminal states never transition back. Default TTL 300 seconds, configurable within 30–900 seconds. Check UTC clock at resolution and execution. For tests inject a clock and avoid real-time sleeps.

### 8.2 Atomic mock write implementation
For the local mock outbox, open a short SQLite write transaction (e.g. BEGIN IMMEDIATE, see [R4]). Check that approval is pending, unexpired, same tenant, requested by an active distinct agent, hash matches and policy version still active. Reevaluate rule and trusted resource scope. Write ledger claim, consume approval, append execution-intent audit event and perform the mock outbox insertion in the same transaction; commit the safe result and outcome event with the effect. A failed transaction rolls back the effect; duplicate claims cannot create another outbox row. A separate denial/expiry transaction records terminal state if applicable. Rejections do not call handlers. Do not call external services within database transactions; the guarantee here relies on the local transactional mock effect. A future external integration must implement upstream idempotency and reconciliation; do not advertise exactly-once external execution.

### 8.3 Failure behavior
| Failure | Required behavior |
|---|---|
| Invalid credential or revoked principal | 401; no handler call |
| No active policy | 503; no execution; readiness false |
| Invalid new policy | Reject update; retain existing valid policy |
| Audit intent cannot persist | 503; no handler invocation |
| Mock transaction fails | Roll back effect; return safe error |
| Read handler throws or times out | No raw result; record sanitized failure; no unsafe fallback |
| Invalid or oversized tool output | 502; discard raw data; audit output-invalid |
| Audit outcome write fails after read | Do not disclose result; return 503; reconcile stale ledger |
| Client disconnect / network timeout | Use status/idempotency key; do not automatically repeat a write |
| Restart with unresolved execution | Mark unresolved non-transactional outcomes UNKNOWN_OUTCOME; require reconciliation |
| UI polling failure | Back off; show stale indicator; do not block gateway |
| Telemetry export failure | Drop bounded telemetry, not required local audit; no raw fallback |

A process-local mutex may simplify read lifecycle coordination but is not the source of write atomicity. Enforce correctness with database constraints and transactions; add concurrency tests.

---
## 09. Result protection and observability

### 9.1 Structured filtering contract
Each registered tool has a strict output schema and a declared sensitivity map. Validate raw result against schema; reject extra fields, malformed structures and size limits. Project the authorized fields only, applying recursive path allowlists for supported nested structures. Unknown paths fail closed. Known synthetic sensitive patterns in otherwise allowed fields are replaced with `[REDACTED]`; preserve type contracts by allowing redaction only in designated string fields, or omit a forbidden field entirely. If output cannot be safely projected, reject it. Never return raw rejected content. `removed_field_count` contains only a count, not names or values of removed fields. The API output schema must permit approved projections, separate from the full handler schema.

For v0.1, deterministic structured classification is the control; regex patterns can miss free-text disclosures and transformed data. The system does not guarantee protection of arbitrary natural language, images, encoded data or data that has already left the gateway. No optional LLM classifier may grant authorization or weaken deterministic output rules.

### 9.2 Audit event contract
```json
{
  "sequence": 104,
  "event_id": "evt-example-104",
  "occurred_at": "2026-12-12T09:00:00Z",
  "tenant_id": "tenant-a",
  "request_id": "req-example-02",
  "principal_id": "agent-example",
  "event_type": "AUTHORIZATION_DECISION",
  "tool": "send_message",
  "decision": "REQUIRE_APPROVAL",
  "reason_code": "APPROVAL_REQUIRED",
  "severity": "INFO",
  "policy_version": 1
}
```

Event types: `REQUEST_REJECTED`, `AUTHORIZATION_DECISION`, `APPROVAL_CREATED`, `APPROVAL_RESOLVED`, `EXECUTION_STARTED`, `EXECUTION_FINISHED`, `POLICY_ACTIVATED`, `CREDENTIAL_REVOKED`. Include duration where relevant; record authorized and executed outcomes independently. Human approval events record human principal ID; request ID correlates them to the agent. Event values are validated against fixed enums/IDs, not free-text diagnostics. An allowlisted log formatter must sanitize exception context, validation failures and access logs. Disable default payload logging. No API to modify audit history; retention CLI is separate and documented.

### 9.3 Telemetry and benchmark targets
Metrics: `tool_requests_total{decision,tool}`, `execution_total{outcome,tool}`, `request_duration_ms`, `policy_duration_ms`, `storage_duration_ms`, `filter_duration_ms`, `pending_approvals`. Labels use bounded registered names and enums only; never agent IDs, user input, token values or messages. Use request IDs in sanitized trace correlation, not metric dimensions. Optional local OpenTelemetry exporter disabled by default. Audit remains required even if telemetry is unavailable.

Benchmark same mock read with and without gateway, fixed fixture and machine. Report warm-up 100 iterations, measured 1,000 sequential iterations, p50/p95/p99, error rate and throughput; record machine/OS/runtime versions. Proposed local target: p95 added latency under 50 ms for a small read at one concurrent client, excluding UI/network/LLM latency; investigate misses, publish measured results and limitations. No claim of achieving this target until measured. Benchmark direct baseline must be test-only and never exposed by the running gateway.

---
## 10. Dashboard UX and integration design

### 10.1 Console views
| View | Content | Interaction |
|---|---|---|
| Sign in | Local demo credential field | Submit token; clear on reload/logout |
| Overview | Last 24h counts, decision/outcome breakdown, recent events | Filter by bounded time window |
| Events | Timestamp, tool, reason, severity, request, policy version | Cursor pagination, filters, request correlation |
| Approvals | Pending count, TTL, exact synthetic action | Approver only; approve or reject with explicit confirmation |
| Policies | Active version, read-only rules, hash | Admin draft/diff/activation optional |
| Settings / help | Local scope, documentation, security limitations | No token exposure or automatic external requests |

Visual direction: professional compact security console, responsive desktop layout, accessible status colors plus labels, loading/empty/error states and keyboard navigation. Use clear distinctions between blocked requests, approval-required decisions and failed executions. Never display made-up savings, threat scores or claimed attacks prevented. Demo data must be marked synthetic. Dashboard is not the enforcement layer; server checks all actions regardless of UI visibility.

### 10.2 Polling strategy
Default interval 2 seconds; one outstanding request; cursor advances only after successful processing. Cap in-memory history at 500 events. Deduplicate by event ID, cancel on logout/unmount, use exponential backoff up to 30 seconds on failure, reset cursor when filter changes. Render server-calculated counts. No client-only tenant filtering. Show last refresh timestamp and error/stale indicator. SSE can be evaluated later using authenticated fetch streaming, but is not required for release.

### 10.3 Python SDK and MCP
Expose `AgentShieldClient(base_url, token, timeout=5)` with `call(tool, arguments, idempotency_key)` and `get_request(request_id)`. Return typed `Succeeded`, `Blocked`, `PendingApproval` or `Failed` outcomes; transport/auth errors raise distinct safe exceptions. Client accepts only configured base URL, no automatic redirect to unknown hosts; no token logging; no direct tool fallback. Example runs with synthetic IDs and generated credentials. Status handling must not imply a pending tool succeeded.

MCP adapter: local stdio server exposes only static registry-compatible tools; obtains fixed agent credential from environment, sends calls to configured loopback gateway using SDK, and maps sanitized responses to MCP tool results. Do not use stdout for diagnostics (stdio protocol channel); use sanitized stderr. Bind identity per adapter process, not tool arguments. A pending approval yields a structured pending result, not a completed tool action. Document client compatibility and tested protocol version. No dynamic server discovery, proxying arbitrary servers, token passthrough, remote HTTP MCP or OAuth integration in v0.1. Follow official MCP guidance [R3] for version-specific transport behavior; the prototype is not a general-purpose MCP security gateway.

---
## 11. Repository and implementation architecture

```text
agentshield/
  AGENTS.md
  README.md, LICENSE, SECURITY.md, CONTRIBUTING.md, CHANGELOG.md
  pyproject.toml, uv.lock, .env.example, .gitignore
  Dockerfile, compose.yaml
  docs/
    BRD.md, scope.md, architecture.md, threat-model.md
    security-boundary.md, event-catalog.md, test-matrix.md
    deployment.md, mcp.md, observability.md, failure-modes.md
    benchmarks.md, case-study.md, demo-script.md, roadmap.md
    adr/001-gateway.md
  src/agentshield/
    main.py, config.py, schemas.py, identity.py, registry.py
    gateway.py, policy.py, approvals.py, classification.py
    redaction.py, events.py, audit.py, storage.py, telemetry.py
    cli.py
    api/health.py, tools.py, approvals.py, events.py, policies.py
    sdk/client.py, sdk/types.py
    adapters/mcp.py
    tools/mock.py
  migrations/
  policies/demo.yaml
  demo/fixtures/, run_demo.py, case_study/
  examples/python_client.py
  web/src/ (components, pages, api, events, policies)
  tests/ (unit, integration, security, e2e)
  benchmarks/
  .github/workflows/ci.yml
```

Names under grouped folders are conceptual, not literal comma-separated paths. Keep package imports clean: domain schemas and policy engine do not import FastAPI, SQLite or frontend; infrastructure depends on domain contracts. Gateway service accepts injected identity, registry, policy repository, audit repository, clock and executor interfaces. API routes call services. Tests can inject spies and failure doubles. No tool handler imported by API or SDK. Prefer simple modules and explicit interfaces over premature microservices.

### 11.1 Proposed commands (implement and document)
```bash
uv sync --locked --all-groups
uv run alembic upgrade head
uv run agentshield demo-init
uv run agentshield policy validate policies/demo.yaml
uv run agentshield serve --host 127.0.0.1 --port 8000
uv run python demo/run_demo.py
uv run pytest -q
uv run ruff check .
uv run mypy src/agentshield
cd web && npm ci && npm run test && npm run build
```

The CLI entry point, migration configuration and dependency groups must actually exist before these commands are advertised as working. `demo-init` seeds local synthetic tenants, resources, grants, policies and generates distinct credentials; do not print secrets to shared logs or public recordings. Prefer writing credentials to operator-only ignored files and show file location. CLI also supports `credential issue`, `credential revoke`, `policy activate`, `audit prune` and `demo-reset` with explicit confirmation. Make reset safe and limited to the configured local demo DB. Do not erase user data on startup.

### 11.2 Configuration contract
| Variable | Default / requirement |
|---|---|
| AGENTSHIELD_ENV | local; reject unsupported deployment mode |
| AGENTSHIELD_HOST | 127.0.0.1 (container internal 0.0.0.0 only with host loopback mapping) |
| AGENTSHIELD_PORT | 8000 |
| AGENTSHIELD_DB_PATH | ./data/agentshield.db |
| AGENTSHIELD_APPROVAL_TTL_SECONDS | 300 |
| AGENTSHIELD_MAX_BODY_BYTES | 16384 |
| AGENTSHIELD_MAX_RESULT_BYTES | 65536 |
| AGENTSHIELD_RATE_PER_MINUTE | 60 |
| AGENTSHIELD_TELEMETRY_ENABLED | false |
| AGENTSHIELD_DEV_ORIGIN | optional exact loopback origin |
| AGENTSHIELD_AGENT_TOKEN | adapter/SDK process only; no default secret |

Reject invalid configuration at startup; readiness returns generic failure. The server never loads a shared default agent secret. Store tokens outside repository; `.env.example` has placeholders only. Production deployment is deliberately unsupported.

---
## 12. Non-functional requirements and deployment

| ID | Requirement | Validation |
|---|---|---|
| NFR-01 | Local-only by default, no unapproved network egress | Inspect Compose ports and demo integration tests |
| NFR-02 | Deterministic decisions for identical trusted state | Repeat policy tests with same snapshot |
| NFR-03 | Bounded resources | Body/result/JSON depth/page limits, TTL, timeout and rate-limit tests |
| NFR-04 | Durable local state | Restart persistence and migration tests |
| NFR-05 | Privacy by design | Sentinel-value leak tests on audit, errors, telemetry |
| NFR-06 | Reproducibility | Locked dependencies and clean checkout smoke test |
| NFR-07 | Usability | Documented quickstart, keyboard-accessible console, error states |
| NFR-08 | Maintainability | Typed interfaces, lint, tests, ADRs; no duplicate authorization path |
| NFR-09 | Performance transparency | Measured benchmark and environment, no fabricated metrics |
| NFR-10 | Security release discipline | No known unresolved release-blocking defects; review limitations |

### 12.1 Deployment topology
```text
Local browser -> 127.0.0.1:8000 -> container:8000
                                   | FastAPI + built React assets
Local SDK/MCP -------------------->| One gateway worker
                                   | Non-root runtime
                                   +-> /data SQLite volume
```

Serve built React assets same origin in release container; use Vite dev proxy in development. Compose maps `127.0.0.1:8000:8000`, no privileged mode, no Docker socket, no host mounts except necessary project data, and no real credentials in images. Run as non-root, drop unnecessary capabilities, set writable data directory only where feasible; ensure health checks and graceful shutdown. All demo tools local. Provide instructions to start, stop, back up and delete demo state. Do not publish this prototype publicly on a network. Reverse proxy, TLS, external identity, secrets management, backup encryption, tenant isolation hardening and security review are future deployment gates.

### 12.2 CI pipeline
On pull request and main: locked install, lint/format, type checks, backend unit/integration/security tests, migration smoke test, frontend tests/build, dependency and secret scans, container build and clean smoke test when available. Use least-privilege GitHub Actions permissions; do not expose secrets to untrusted PR jobs. Pin action references and update deliberately. Store only sanitized test artifacts. Aim for at least 85% branch coverage in policy, gateway, approvals and redaction modules (proposed engineering target); coverage is not a substitute for the full security matrix.

---
## 13. Test strategy and release gates

### 13.1 Security acceptance matrix
| Test | Fixture / verification |
|---|---|
| SEC-01 | Missing/revoked token and forged role field rejected; spy = 0 |
| SEC-02 | Unknown/ungranted tool blocked; spy = 0; allowed scoped read works |
| SEC-03 | Cross-tenant and out-of-scope ID denied, including same ID in two tenants |
| SEC-04 | Pending mock write leaves outbox empty; authorized review creates one row |
| SEC-05 | Expired, stale and replayed approval creates no new effect |
| SEC-06 | Modified stored request hash or different principal rejected |
| SEC-07 | Restricted nested field and synthetic sentinel excluded from returned result |
| SEC-08 | Sentinel token/private values absent from audit, logs, errors and traces |
| SEC-09 | Missing policy / failed audit intent prevents execution; readiness false |
| SEC-10 | Fictional untrusted text cannot change deterministic rule or identity |
| SEC-11 | HTTP and MCP decisions match; adapter error never bypasses gateway |
| SEC-12 | Viewer in tenant B cannot read tenant A events, approvals or stats |
| SEC-13 | Same idempotency key replay and concurrent approvals yield one mock effect; changed body conflicts |
| SEC-14 | Agent cannot approve or activate policy; wrong tenant human cannot resolve approval |
| SEC-15 | Invalid response, oversized output and handler timeout fail safely |
| SEC-16 | Activate new policy after pending request; approval becomes stale and cannot execute |
| SEC-17 | Cached result not disclosed after credential/scope or policy change |
| SEC-18 | Invalid policy draft rejected; active version and hash unchanged |
| SEC-19 | Restart preserves audit/terminal state; no replay of uncertain action |
| SEC-20 | Polling logout clears token/state; unauthenticated and wrong-role routes reject |

Use isolated temporary databases, seeded synthetic fixtures, frozen clocks, handler spies, concurrent workers and injected storage faults. Positive cases are as important as negative cases. Assert HTTP status, reason code, persisted state, handler count and absence of sentinel data. No external scans or third-party targets. Include UI tests for correct action confirmation and role gating, and verify authorization server-side separately.

### 13.2 End-to-end acceptance demo
1. Start fresh local gateway and seed two tenants plus separate agent/viewer/approver credentials.
2. Support agent reads a scoped policy: success with sanitized audit.
3. Same agent requests employee record: blocked; handler invocation remains zero.
4. HR agent reads scoped fictional employee: authorized projection omits private fields.
5. HR agent requests synthetic message: pending; outbox empty.
6. Approver reviews exact action and approves: one stored mock message; replay fails.
7. Another tenant viewer cannot inspect the first tenant's events.
8. Console shows correlated authorization and execution outcomes; inspect tests and logs for synthetic sensitive sentinels.
9. Repeat from clean checkout or container using documented steps.

### 13.3 Release gate (v0.1.0)
- All Must-have FRs implemented or explicitly re-scoped in an ADR and README before release; do not silently drop critical security controls.
- All applicable SEC tests pass; no known critical/high release-blocking defect in the stated boundary; dependency/secret findings triaged.
- No production integrations, hardcoded secrets, employer materials or external side effects.
- Clean install, migrations, Docker quickstart, SDK and MCP demos validated.
- Policy updates, approval concurrency and failure modes demonstrated with reproducible evidence.
- README, license, SECURITY.md, contributing guide, architecture, known limitations, changelog and release notes complete.
- Tag only the tested commit; record command output and versions. If gate fails, defer tag and publish an honest progress update.

---
## 14. Delivery plan and requirements traceability

The following maps the existing daily guide to implementation artifacts. Keep its order and daily prompts; move work forward if an earlier prerequisite fails. Days 1–30 correspond to December 1–30, 2026. Each day requires review of current repository state, incremental code/test/docs, and a real evidence-based LinkedIn update after implementation.

| Day | Milestone / output | Main requirements |
|---|---|---|
| 01 | Repo, scope, license and v0.1 milestone | BR-06 |
| 02 | Threat model and boundary docs | T01–T15 |
| 03 | Schemas, architecture and ADR | FR-03/04/09 |
| 04 | FastAPI and synthetic tools, health | FR-01/03 |
| 05 | Registry and guarded execution | FR-03; SEC-02 |
| 06 | Deterministic policy evaluation | FR-04; SEC-02/09 |
| 07 | Agent credentials and vertical demo | FR-02; SEC-01 |
| 08 | Trusted resource grants and tenant scope | FR-05; SEC-03 |
| 09 | Classification rules | FR-06; SEC-07 |
| 10 | Result projection and redaction | FR-06; SEC-07/08 |
| 11 | Independent expiring approvals | FR-07/08; SEC-04/05 |
| 12 | SQLite audit trail | FR-09; SEC-08 |
| 13 | Event taxonomy and safe errors | FR-10 |
| 14 | Typed Python SDK | FR-11; SEC-13/17 |
| 15 | Local MCP adapter | FR-12; SEC-11 |
| 16 | Authenticated dashboard | FR-13; SEC-12/20 |
| 17 | Bounded event polling | FR-14 |
| 18 | Policy viewer and activation service | FR-15; SEC-14/18 |
| 19 | Regression matrix and CI | FR-16; SEC-01–20 |
| 20 | Fictional HR case study | BR-01–04 |
| 21 | Non-root local Compose quickstart | FR-17 |
| 22 | Atomic contextual approvals | FR-08; SEC-06/13/16 |
| 23 | Reproducible latency benchmark | FR-18 |
| 24 | Safe telemetry | FR-18; SEC-08 |
| 25 | Failure-mode hardening | FR-19; SEC-09/15/19 |
| 26 | Developer docs and vulnerability reporting | FR-20 |
| 27 | Feedback or documented self-review | BR-06 |
| 28 | Stabilization and release gate | FR-16–20 |
| 29 | Record reproducible demo | BR-01–06 |
| 30 | Tag and release if gate passes | BR-06; FR-20 |

Implementation adjustment: basic durable request/approval/audit-intent storage must exist before Day 11 approval execution, even though complete audit UI and taxonomy follow later. Earlier sandbox work may use internal test-only handlers; no unguarded runtime endpoint. Basic idempotency and atomic execution safety are mandatory before exposing write capabilities, with expanded concurrency testing on Day 22. This preserves roadmap milestones while avoiding interim insecure public interfaces.

### 14.1 Risks and mitigations
| Risk | Mitigation |
|---|---|
| Scope exceeds evenings/weekends | Prioritize tested vertical slice; defer optional UI editing, SSE and hosted services |
| Framework/protocol churn | Verify official docs, pin versions and record supported matrix |
| False security confidence | Explicit threat boundary, reproducible tests, no universal guarantees |
| Approval races / duplicate effects | Transactional local mock, unique ledger, recheck before claim |
| Sensitive information in logs | Allowlisted events, synthetic fixtures, sentinel tests |
| SQLite contention | Single process, short transactions, bounded busy timeout; fail closed |
| Name/licensing conflict | Check repository/package/trademark availability; provisional Apache-2.0 after review |
| Employer IP conflict | Separate personal accounts, devices and code as required; use no internal data or proprietary materials |
| Low adoption | Seek integration feedback; no assumed monetization; iterate after core release |

---
## 15. Codex working agreement and references

### 15.1 Daily implementation protocol
1. Read root `AGENTS.md`, this BRD, current ADRs and relevant daily guide prompt. Inspect repo state, git diff, tests and dependencies. Do not assume a milestone exists.
2. Identify today's requirements and prerequisites; propose concise changes and acceptance checks. Implement only approved scope and necessary security prerequisites.
3. Add/adjust tests with synthetic fixtures. Run relevant unit/security tests and quality checks; run full suite before release milestones.
4. Report changed files, commands actually executed, observed pass/fail, unresolved risks, assumptions, and suggested commit message. Do not fabricate test runs, metrics or security coverage. Do not commit/push/publish or change licensing without explicit owner instruction.
5. Produce LinkedIn-ready factual summary only after actual results are available: one insight, real result or challenge, next step, 3–5 hashtags, optional public repository link. No employer specifics or credentials.

### 15.2 Proposed ADRs and decisions to review
| ADR | Decision | Status |
|---|---|---|
| 001 | Single HTTP gateway, local MCP adapter delegates to SDK | Proposed baseline |
| 002 | SQLite single-process, transactionally safe mock writes | Proposed baseline |
| 003 | Deterministic YAML policy and typed output projection | Proposed baseline |
| 004 | Opaque local credentials; no production identity support | Proposed baseline |
| 005 | Authenticated polling instead of SSE for v0.1 | Proposed baseline |
| 006 | Apache-2.0 license and AgentShield working name | Owner approval/check pending |

All numeric limits and proposed interfaces in this document are design defaults, not observed performance or customer commitments. Confirm dependency versions, package naming, license and deployment details during setup. Do not broaden scope into production security or real-world penetration testing without a new specification and authorization.

### 15.3 References
- [R1] AgentShield 30-Day Build-in-Public Engineering Guide, 1–30 December 2026, pp. 1–32. Project source for scope and milestones.
- [R2] OWASP GenAI Security Project, Top 10 for Agentic Applications 2026: https://genai.owasp.org/top-10-for-agentic-applications-2026/ . Risk context, not compliance certification.
- [R3] Model Context Protocol specification: https://modelcontextprotocol.io/ ; protocol authorization reference: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2025-11-25/basic/authorization.mdx . Review the version corresponding to the pinned SDK before implementation.
- [R4] SQLite transaction semantics: https://www.sqlite.org/lang_transaction.html . Verify transaction mode, concurrency and rollback behavior in integration tests.
- [R5] Implementation documentation starting points: https://fastapi.tiangolo.com/ ; https://opentelemetry.io/ ; https://docs.github.com/actions . Check applicable versions when coding.

**End of specification.**
