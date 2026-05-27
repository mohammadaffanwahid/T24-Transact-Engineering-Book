# Chapter 2 — T24 Architecture & Ecosystem


## Learning Objectives

- Map end-to-end request flow from channel through core and storage.
- Explain why middleware and OFS are separate, necessary layers.
- Identify architectural failure points and safe mitigation boundaries.

## Key Terms

channels, middleware, OFS, T24 core, TAFC, TAFJ, API gateway, multi-company

This is a standalone Chapter 2 guide focused on how Temenos Transact (T24) is structured, how requests travel through the platform, and what each major runtime/integration component is responsible for. It is written for both beginners and advanced engineers.

---

## Quick Overview

- **Temenos Transact (T24)** is the core banking engine.
- **Channels** (branch, web, mobile, API) send requests to T24 through integration layers.
- **OFS** is the core service/message interface used to execute business actions.
- **TAFJ** is the Java runtime that executes T24 logic in modern deployments.
- **jBASE** is the MultiValue data engine behind T24 data storage.
- **Connector Framework** adds structured, enterprise-grade integration capabilities on top of core interfaces.

---

## Table of Contents

1. Why Architecture Matters in Core Banking
2. Temenos Product Context
3. End-to-End Request Journey
4. Core Runtime Building Blocks
5. TAFC vs TAFJ (What changed and why)
6. OFS and Integration Entry Points
7. Channel, Middleware, and Security Boundaries
8. Data Layer and Multi-Company Model
9. Operations Stack (TSM, services, environments)
10. Baseline vs Customization and Upgrade Safety
11. Architecture Patterns and Anti-Patterns
12. Failure Modes and First-Triage Guide
13. Exercises (with answers)
14. Glossary and Architecture Checklist

---

## 1 — Why Architecture Matters in Core Banking

In core banking, architecture decisions directly affect:

- correctness of financial outcomes,
- regulatory auditability,
- production stability,
- upgrade cost and project risk.

A small design mistake in integration or runtime boundaries can create duplicate postings, inconsistent states, or difficult upgrades.

---

## 2 — Temenos Product Context

### Temenos ecosystem (high level)

- **Temenos Transact (T24)**: core banking system of record and business processing engine.
- **Temenos Infinity (digital/channel layer)**: customer-facing digital experiences and orchestration in many landscapes.
- **Connector and integration tooling**: enterprise integration capabilities between external systems and core.

Practical interpretation:

- T24 is where core account and transaction logic lives.
- Channel platforms focus on user experience and orchestration.
- Integration layers bridge channels/external systems to T24 safely.

---

## 3 — End-to-End Request Journey

- Cross-reference: For transaction semantics behind this flow, see [Chapter 1, Section 5 — End-to-End Banking Flows](chapter-01-banking-fundamentals.md#5--end-to-end-banking-flows).
- Cross-reference: For interface-execution details, see [Chapter 5, Section 5 — Core OFS Actions and Lifecycle](chapter-05-ofs-and-integration.md#5--core-ofs-actions-and-lifecycle).

Typical journey:

1. User action starts in channel (mobile/web/branch/API consumer).
2. Middleware validates request shape, auth, and routing.
3. Middleware maps request into OFS/business operation format.
4. T24 receives request and executes business rules.
5. Runtime reads/writes MultiValue records in jBASE.
6. Response returns with success/error/override details.
7. Upstream system updates user state and audit trace.

Key architecture truth:

- The same business transaction may pass through multiple systems, but only T24 core posting logic should authoritatively commit banking state.

---

## 4 — Core Runtime Building Blocks

### T24 core applications and modules

Examples:

- customer/account master data,
- funds transfer,
- deposits,
- lending,
- forex,
- teller,
- accounting entries.

### OFS layer

Core entry interface for operations such as input, authorize, enquiry, reverse. It standardizes command/response behavior.

### InfoBasic logic

Business routines and processing behavior are historically authored in InfoBasic and executed through runtime infrastructure.

### TAFJ runtime

Modern Java/JVM execution model for T24 workloads; enables standard enterprise runtime operations and tooling.

### jBASE data engine

MultiValue database layer where core records are persisted.

### Service management and web stack

- **TSM** for service lifecycle management.
- Handler/services for OFS and backend processing.
- Browser/web components for UI-facing operation in some setups.

---

## 5 — TAFC vs TAFJ (What changed and why)

### TAFC (legacy)

- Older C-based execution model.
- Traditional deployment and operational approach.

### TAFJ (modern)

- Java/JVM runtime.
- Better alignment with modern deployment/monitoring patterns.
- Easier integration with enterprise ops standards.

Why this matters:

- Team skills, troubleshooting methods, and deployment pipelines differ between TAFC-era assumptions and TAFJ realities.
- Many modernization projects include runtime migration concerns alongside business changes.

---

## 6 — OFS and Integration Entry Points

- Cross-reference: For deep OFS request/response behavior, see [Chapter 5, Sections 3 and 4](chapter-05-ofs-and-integration.md#3--ofs-request-mental-model).
- Cross-reference: For operational triage of integration failures, see [Chapter 8, Section 7 — Incident Response and Triage](chapter-08-tafj-runtime-deployment-and-ops.md#7--incident-response-and-triage).

### OFS role

OFS is the controlled interface to execute core banking actions. It helps preserve rule enforcement, lifecycle states, and auditability.

### Why not direct table writes from external systems

Direct writes bypass business validations, authorization controls, and lifecycle enforcement. This is a major risk for data integrity and compliance.

### Connector Framework role

Connector patterns provide stronger enterprise integration capabilities, often including:

- managed connectivity,
- standardized mapping/orchestration,
- better operational control than ad-hoc direct calls.

### Sync vs async integration

- **Synchronous**: immediate request/response; simpler user flow, tighter latency constraints.
- **Asynchronous**: queued/background; stronger resilience at high volume, requires state tracking and idempotency.

---

## 7 — Channel, Middleware, and Security Boundaries

### Channel boundary

Channels should not implement core accounting decisions. They should collect intent and present status.

### Middleware boundary

Middleware should handle:

- authentication and authorization,
- request validation,
- idempotency token handling,
- mapping/orchestration,
- resilience controls (timeouts/retries/circuit handling).

### Core boundary

---

## 8 — Security, Authentication & Authorization (Complete Guide)

Security in T24 operates at multiple layers: infrastructure, application, data, and audit.

### User and Role Model

T24 uses role-based access control (RBAC):

- **Roles**: Define capability bundles (teller, supervisor, compliance, etc.)
- **Users**: Individual accounts assigned to one or more roles
- **Permissions**: Fine-grained actions associated with roles

Example roles hierarchy:

```
Customer Service Officer
├── Can query customer/account
├── Can initiate simple transfer
└── Cannot authorize large transactions

Supervisor
├── All Officer capabilities
├── Can authorize transactions
├── Can override controls
└── Can approve exceptions

Compliance Officer
├── Can view all transactions
├── Can view audit trails
├── Can export for regulatory reporting
└── Cannot post/modify transactions
```

### Application-Layer Security

#### Channel Authentication

Every channel request must establish:

- **User identity**: who is making the request
- **Device/session identity**: which terminal/device
- **Source authentication**: where is the request coming from
- **Encryption in transit**: TLS/SSL for all connections

Pattern:

```
Channel Request 
  → Username/password/MFA 
  → Session token 
  → Subsequent requests carry token 
  → Token expires/logout revokes it
```

#### Authorization Boundaries

Authorization rules define what actions a user can perform.

Common dimensions:

- **Transaction type**: can user initiate transfers? approvals? reversals?
- **Amount limits**: transaction amount thresholds
- **Customer scope**: can user access all customers or restricted list?
- **Account scope**: product types accessible
- **Company scope**: which legal entities?

Enforcement pattern:

```basic
SUBROUTINE CHECK.AUTHORIZATION(USER.ID, ACTION, AMOUNT, RESULT)
    * Retrieve user roles
    * For each role, check permissions
    * Verify limits and thresholds
    * Set RESULT = 0 if denied, 1 if allowed
RETURN
```

### Field-Level Security

Sensitive fields must have visibility controls:

- **Salary fields**: hidden from teller, visible to manager
- **Internal credit score**: hidden from customer
- **Compliance notes**: restricted to compliance officers
- **Account tax ID**: system-only, not displayed to users

Implementation in VERSION:

```
FIELD: INTERNAL.NOTES
  DISPLAY: USER.ROLE = "COMPLIANCE"
  HIDE: USER.ROLE IN "TELLER" "CUSTOMER"
  NOINPUT: ALL ROLES
```

### Audit and Compliance Logging

Every financial action must be traceable:

**Minimum audit fields**:

- Timestamp (booking time, not just log time)
- User ID (who initiated)
- Source system/channel
- Action taken (input, authorize, reverse, etc.)
- Before/after values (for amendments)
- Reason code (why the action)
- Approval trail (who approved and when)
- IP address / device ID
- Session ID / correlation ID

**Immutable audit design**:

- Audit records never delete—only insert new history
- Audit table separate from transactional tables
- Tamper detection (checksums, sequence gaps)
- Retention policy enforcement (typically 7-10 years for financial records)

### API and Integration Security

#### OAuth 2.0 / Token-Based Access

For third-party integrations:

```
Client Application
  → Requests access token (OAuth)
  → Receives short-lived JWT
  → Uses token in API headers
  → Token validated server-side before each call
```

**Token content** should include:

- User identity
- Allowed scopes (what APIs can be called)
- Expiration time
- Source system identifier

#### Signature Verification

For high-risk operations (large transfers, reversals), require:

- Cryptographic signature of request
- Signature verified against registered public key
- Timestamps in request to prevent replay

Pattern:

```
Request Data
  → Hash/sign with private key
  → Include signature + timestamp
  → Server verifies signature matches public key
  → Reject if timestamp too old (anti-replay)
```

#### Rate Limiting and Throttling

Protect against abuse:

- Per-user rate limits (e.g., 100 requests/minute)
- Per-API-endpoint limits (e.g., 1000 calls/minute total)
- Circuit breaker pattern (stop accepting requests after threshold)

Example:

```
User A makes 150 requests in 60 seconds
  → Exceeds 100/min limit
  → Subsequent requests rejected with HTTP 429
  → Limit resets after time window
```

### Data Encryption

#### At Rest

Financial data must be encrypted when stored:

- **Account balances**: AES-256
- **Passwords**: bcrypt with salt, never plain text
- **PII (personal ID data)**: secure encryption with key rotation
- **Backup data**: encrypted identically as live data

#### In Transit

All network communication must be encrypted:

- HTTPS/TLS for web channels
- VPN for batch/integration feeds
- Encrypted message queues for async flows

### Secret Management

Passwords, API keys, certificates must be managed securely:

- **Never hardcode** in source code or config files
- **Use vaults** (HashiCorp Vault, AWS Secrets Manager, etc.)
- **Rotate regularly** (passwords every 90 days, keys annually)
- **Principle of least privilege**: each service gets only its required secrets

Pattern:

```
Application Start
  → Load secret ID from secure environment
  → Query vault for actual secret
  → Cache in memory (not disk)
  → Use for session
  → Never log secret values
```

### Maker-Checker Implementation

Critical transactions require approval:

Example: transfer > 10,000 USD

```
Step 1: Teller (Maker)
  → Enters transfer details
  → System creates pending record
  → Status = "PENDING"
  → No posting occurs yet

Step 2: Supervisor (Checker)
  → Reviews pending transaction
  → Verifies customer, amount, beneficiary
  → Authorizes transaction
  → Status = "AUTHORIZED"
  → Now posting occurs

Risk: 
  → Single teller cannot unilaterally move large funds
  → Requires second opinion
  → Audit trail shows both actors
```

### Compliance Reporting

Security and audit data feeds regulatory reports:

- **Daily transaction reports** for threshold events
- **User access logs** for audit review
- **Failed/rejected transaction logs** for exception handling
- **Reconciliation reports** against external statements

All should include timestamps, actors, amounts, and reason codes.

### Common Security Mistakes

1. **Hardcoded credentials in source**: Secret values visible in code review/builds
   → Fix: Use external secret store

2. **Missing audit trail**: Transactions updated/deleted without history
   → Fix: Immutable audit tables, never destructive edits

3. **Insufficient field-level control**: Sensitive data visible to all users
   → Fix: Implement VERSION display controls

4. **Weak rate limiting**: Brute force attacks possible
   → Fix: Per-user and endpoint rate limits with circuit breaker

5. **No maker-checker for risky operations**: Fraud risk from single user
   → Fix: Threshold-based dual approval for large/sensitive transactions

6. **Keys not rotated**: Compromised keys remain active indefinitely
   → Fix: Automated key rotation, versioning, and rollover

7. **Logs not correlated**: Hard to trace incident across systems
   → Fix: Correlation ID in all logs, centralized log aggregation

### Security Checklist

- Every financial action has audit timestamp + actor + reason
- Passwords stored hashed, not plain text
- API keys/secrets in vault, not code
- Field visibility respects user roles
- Maker-checker enforced for high-risk operations
- All communication encrypted in transit
- Rate limiting prevents abuse
- Backup data encrypted equal to live data
- Logs correlated and retained per policy
- Access reviews conducted quarterly

---

## Core boundary

T24 should remain source of truth for banking outcomes.

### Security considerations

- End-to-end identity propagation (who initiated request).
- Source-system tagging for traceability.
- Least-privilege service credentials.
- Full audit metadata carried across integration chain.

---

## 8 — Data Layer and Multi-Company Model

### jBASE layer context

T24 persists business records in MultiValue structures. This influences read/write patterns, indexing strategy, and performance behavior.

### Multi-company concept

A single landscape may host multiple legal entities/companies. Company context affects:

- visibility,
- parameter resolution,
- authorization scope,
- reporting boundaries.

Design implication:

- Every integration and query must be explicit about company context to avoid leakage or misposting.

---

## 9 — Operations Stack (TSM, services, environments)

### Service control

- TSM supervises lifecycle of critical runtime services.
- OFS handlers and dependent services must be monitored and restarted safely.

### Environment model

Typical flow:

- **SIT**: system integration testing,
- **UAT**: business/user acceptance,
- **PROD**: production live environment.

### Operational discipline

- Release via controlled deployment windows.
- Validate service health and transaction paths post-deploy.
- Keep clear rollback/mitigation procedures.

---

## 10 — Baseline vs Customization and Upgrade Safety

### Baseline

Vendor-delivered behavior and objects.

### Customization

Bank-specific extensions.

Core rule:

- Prefer supported extension mechanisms over direct core modifications.

Why:

- Heavy core modification increases regression risk and upgrade effort.
- Supported customization improves long-term maintainability.

Upgrade-safe mindset:

- isolate customization,
- document rationale,
- keep clear mapping of impacted components,
- test deltas with strong regression suites.

---

## 11 — Architecture Patterns and Anti-Patterns

### Recommended patterns

- OFS/official interfaces as entry for business actions.
- Idempotent request handling across middleware and core journey.
- Explicit lifecycle state modeling (input/authorized/settled/reversed).
- Staging-layer ingestion for bulk external feeds.
- Correlation IDs across all components for supportability.

### Anti-patterns

- Direct external writes into core data tables.
- Business-critical logic duplicated in channel apps.
- Retry-without-idempotency.
- Hidden company-context assumptions.
- Runtime restarts used as first fix for every failure.

---

## 12 — Failure Modes and First-Triage Guide

### Common failure classes

1. **Validation failures**: request rejected due to business rules.
2. **Authorization-state issues**: input exists but not authorized.
3. **Integration timeouts**: upstream sees timeout while core may still process.
4. **Service availability issues**: OFS/handler/service down or unhealthy.
5. **Data/context mismatches**: wrong company/currency/product context.

### First-triage approach

1. Confirm exact request reference/correlation ID.
2. Verify whether request reached middleware and core.
3. Determine current lifecycle state (accepted, posted, pending, failed, reversed).
4. Check service health and recent deploy/change events.
5. Decide safe action: retry, reconcile, reverse, or manual intervention.

Golden rule:

- Never guess on financial state. Confirm state from authoritative records before action.

---

## 13 — Exercises (with Answers)

1. Why is direct table write from external payment hub risky?
Answer: it bypasses business rules, authorization lifecycle, and consistent audit controls.

2. A user gets timeout, but core might still process transaction. What is the safe design?
Answer: enforce idempotent transaction reference and query final state before retrying.

3. Why separate channel and core responsibilities?
Answer: channel handles experience; core enforces financial correctness and source-of-truth state.

4. What is the practical impact of multi-company context errors?
Answer: wrong-entity postings, visibility leakage, reporting/regulatory breaches.

5. Why does baseline-preserving customization reduce upgrade pain?
Answer: supported extensions reduce merge conflicts and regression scope during vendor upgrades.

---

## 14 — Glossary and Architecture Checklist

### Glossary

- **T24 / Temenos Transact**: core banking platform.
- **Infinity**: digital engagement/channel ecosystem in Temenos landscapes.
- **OFS**: operational interface layer for T24 actions.
- **TAFC**: legacy C-based runtime model.
- **TAFJ**: Java-based runtime model.
- **jBASE**: MultiValue data engine.
- **TSM**: service management framework for runtime services.
- **Baseline**: vendor-delivered objects/behavior.
- **Customization**: bank-specific extension.
- **SIT/UAT/PROD**: environment progression model.

### Architecture checklist

- Integration path uses controlled T24 interface.
- Idempotency is enforced for all money movement requests.
- Company context is explicit in each flow.
- Correlation IDs are logged across channel, middleware, and core.
- Customization uses supported extension patterns.
- Deployment includes verification and rollback strategy.
- Support runbook distinguishes validation, timeout, and service failures.


---

## Chapter 2 Step-by-Step Execution Plan

1. Map all components: channel, middleware, OFS, core, jBASE.
2. Trace one request end-to-end with status at each hop.
3. Compare TAFC vs TAFJ operationally.
4. Learn Connector Framework role vs raw OFS.
5. Learn company context and multi-company isolation.
6. Build troubleshooting map: where to check first for failures.
7. Present architecture in a 10-minute walkthrough.

## Mermaid Diagrams

### Beginner: Request Path

```mermaid
flowchart LR
A[Mobile/Web] --> B[Middleware/API]
B --> C[OFS/Connector]
C --> D[T24 Core]
D --> E[jBASE Data]
E --> D --> C --> B --> A
```

### Advanced: Failure Isolation

```mermaid
flowchart TD
A[User Error Seen] --> B{Reached Middleware?}
B -- No --> C[Channel/Network Issue]
B -- Yes --> D{Reached OFS/Core?}
D -- No --> E[Routing/Auth/Handler Issue]
D -- Yes --> F{Business Validation Passed?}
F -- No --> G[Functional Rejection]
F -- Yes --> H[Runtime/Data/Dependency Investigation]
```

## Easy Example

Think of T24 like a bank brain; mobile app is only the face. The face asks, the brain decides.

## Complex Example

At peak hour, middleware times out but core continues processing. A senior design uses end-to-end correlation ID + idempotency key + final-state query endpoint to avoid double posting.

---

## Middleware and OFS: Why Both Layers Exist

Architecture (reference):

```text
Channels (Web/Mobile/ATM/API)
        ↓
Middleware / API Gateway
        ↓
OFS Layer
        ↓
T24 Core
        ↓
Database
```

### What is middleware?

Middleware is the integration/control layer between channels and core banking. It is usually API gateway + integration services + orchestration components.

### Why not expose only T24 core directly?

Direct channel-to-core creates major risks:

- weak perimeter security,
- inconsistent data formats,
- uncontrolled traffic spikes,
- difficult partner/channel onboarding,
- poor observability,
- tight coupling to T24 internals.

### Why middleware is needed

- Security controls: authn, authz, token checks, fraud/risk checks, rate limits.
- Protocol transformation: JSON/XML/HTTP to core-compatible requests.
- Policy enforcement: throttling, retries, circuit breaking, SLA controls.
- Reuse: one API contract for many channels.
- Monitoring: centralized logs, latency tracking, alerting.

Example transformation:

```json
{
  "fromAccount": "123",
  "toAccount": "456",
  "amount": 5000
}
```

```text
FUNDS.TRANSFER,...,DEBIT.ACCT.NO=123,CREDIT.ACCT.NO=456,AMOUNT=5000
```

### Why OFS is still needed after middleware

Middleware protects/integrates traffic, but OFS enforces safe business execution inside T24.

OFS ensures:

- validation rules,
- authorization lifecycle,
- accounting entry generation,
- transaction integrity,
- audit-consistent execution.

Execution model:

```text
Middleware controls traffic and security
OFS controls banking operation semantics
T24 core applies authoritative business logic
```

### Why direct database access is unacceptable

Database updates alone do not execute banking workflow controls. Direct writes can bypass:

- limits and status checks,
- maker-checker,
- audit chain,
- proper transaction orchestration.

Short truth:

- Middleware = secure integration and control.
- OFS = safe business execution interface.
- T24 Core = banking engine.
- Database = storage, not business workflow.

## Section Quiz — Architecture Layers

1. Why is middleware required even when T24 is reachable?
2. Why is OFS required even when middleware exists?
3. Name three risks of direct database writes.
4. Which layer handles rate limiting best?
5. Which layer is source of truth for business posting rules?

### Answer Key

1. Security, transformation, traffic control, observability, decoupling.
2. OFS enforces banking validations/lifecycle/accounting safely.
3. Bypassed validation, broken audit trail, corrupted lifecycle/accounting.
4. Middleware/API gateway layer.
5. T24 core via OFS interface.

---

## Cross-Chapter References

- [Chapter 01](chapter-01-banking-fundamentals.md) for business context behind controls and transaction rigor.
- [Chapter 05](chapter-05-ofs-and-integration.md) for the communication boundary into T24 core.
- [Chapter 08](chapter-08-tafj-runtime-deployment-and-ops.md) for runtime operations and production service behavior.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
