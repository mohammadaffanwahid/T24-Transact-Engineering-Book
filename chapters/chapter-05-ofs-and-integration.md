# Chapter 5 — OFS & Integration Basics (Complete Beginner-to-Advanced Course)


## Learning Objectives

- Design OFS flows for create/update/authorize/query operations safely.
- Implement retry-safe idempotent behavior under timeout conditions.
- Debug OFS integration failures across middleware, OFS, and core layers.

## Key Terms

OFS, INPUT/AUTHORISE, override, idempotency, sync/async, source routing, OFS manager

This document is a standalone course on OFS integration in T24/Temenos landscapes.

---

## Table of Contents

1. What OFS is and why it exists
2. OFS vs direct table write
3. OFS request mental model
4. OFS response mental model
5. Core OFS actions and lifecycle
6. Multi-value field handling in OFS
7. Override handling patterns
8. Sync vs async OFS
9. Security, source routing, and traceability
10. Idempotency and retry design
11. End-to-end integration patterns
12. Failure modes and troubleshooting
13. Practical message examples
14. Labs and exercises
15. Senior checklist

---

## 1 — What OFS Is and Why It Exists

OFS (Open Financial Services) is the controlled interface to execute T24 business actions.

It exists to ensure:

- business validations are enforced,
- lifecycle states are respected,
- authorization processes remain intact,
- auditability is preserved.

---

## 2 — OFS vs Direct Table Write

- Cross-reference: Architecture-layer rationale is detailed in [Chapter 2, Section 6 — OFS and Integration Entry Points](chapter-02-t24-architecture-and-ecosystem.md#6--ofs-and-integration-entry-points).

Direct writes bypass business logic and are unsafe.

| Approach | Validation | Authorization lifecycle | Audit consistency | Risk |
|---|---|---|---|---|
| OFS | Strong | Preserved | Strong | Lower |
| Direct write | Weak/none | Often bypassed | Inconsistent | High |

Rule: external integrations should not write directly to core application tables.

---

## 3 — OFS Request Mental Model

An OFS request usually carries:

- operation context,
- company/source context,
- target application/function,
- field/value payload.

Think of it as: `Intent + Context + Data`.

---

## 4 — OFS Response Mental Model

Response classes:

- **Success**: operation accepted/completed (state-dependent)
- **Error**: rejected due to validation/system condition
- **Override**: warning requiring controlled approval/decision

Do not treat all non-error responses as final business settlement.

---

## 5 — Core OFS Actions and Lifecycle

Common actions:

- `INPUT`
- `AUTHORISE`
- `REVERSE`
- `ENQUIRY`
- `DELETE`
- `HOLD`
- `UNLOCK`
- `REBUILD`

Lifecycle example:

1. `INPUT` creates or updates a pending record/state.
2. `AUTHORISE` finalizes based on workflow rules.
3. Later operations may reverse, hold, unlock, or query state.

---

## 6 — Multi-Value Field Handling in OFS

OFS payloads can represent repeated values. You must preserve positional meaning.

Example concept:

- phone values and phone types must stay aligned by index.

If value positions are mismatched, business meaning is corrupted.

---

## 7 — Override Handling Patterns

Override is a controlled warning path.

Safe pattern:

1. Parse override code/message.
2. Classify risk level.
3. Route to approval flow.
4. Capture actor and reason.
5. Continue only with explicit approval policy.

Unsafe pattern: automatically accepting all overrides.

---

## 8 — Sync vs Async OFS

### Synchronous

- Immediate response
- Good for teller/interactive UX
- Sensitive to latency spikes

### Asynchronous

- Queue-backed processing
- Better for high-volume ingestion
- Requires status tracking and reconciliation

Decision rule:

- Use sync for immediate user decision flows.
- Use async for volume bursts and backpressure safety.

---

## 9 — Security, Source Routing, Traceability

Must-have controls:

- source-system identity,
- authenticated channel,
- authorized action scope,
- end-to-end correlation ID,
- immutable audit trail.

Traceability fields should flow from channel -> middleware -> OFS -> core response.

---

## 10 — Idempotency and Retry Design

- Cross-reference: Event-driven and architecture-level idempotency patterns are expanded in [Chapter 10, Section 6 — Idempotency Architecture](chapter-10-events-hooks-and-integration-patterns.md#6--idempotency-architecture).

Most critical integration rule in banking:

- retries must not duplicate financial effect.

Pattern:

1. Client sends unique transaction reference.
2. Server checks if already processed.
3. If yes, return stored outcome.
4. If no, process once and persist outcome atomically.

Pseudo-flow:

```text
if seen(tx_ref):
  return cached_result
else:
  result = process_once()
  store(tx_ref, result)
  return result
```

---

## 11 — End-to-End Integration Patterns

### Pattern A: Channel request

- Channel validates basic inputs.
- Middleware enriches and maps.
- OFS executes.
- Response normalized for channel.

### Pattern B: Bulk external ingestion

- Intake to staging.
- Validate and dedupe.
- Push to async OFS queue.
- Reconcile final outcomes.

### Pattern C: Risk-sensitive operations

- Parse override.
- Escalate to maker-checker flow.
- Authorize with traceable approval.

---

## 12 — Failure Modes and Troubleshooting

Common failures:

1. Timeout but core may still process.
2. Duplicate request from client retry.
3. Override not handled correctly.
4. Wrong company/source context.
5. Partial async queue delay.

Triage order:

1. Find correlation/transaction reference.
2. Confirm request dispatch.
3. Confirm core state.
4. Confirm duplicate processing status.
5. Apply safe action (query/retry/reverse/manual).

---

## 13 — Practical Message Examples (Conceptual)

### Example 1: Customer create request (concept)

```text
Operation: INPUT
Application: CUSTOMER
Data: mnemonic, name, country, risk profile
```

### Example 2: Funds transfer with potential override

```text
Operation: INPUT
Application: FUNDS.TRANSFER
Data: debit_account, credit_account, amount, currency, tx_ref
Possible response: OVERRIDE (limit warning)
```

### Example 3: Enquiry

```text
Operation: ENQUIRY
Target: account inquiry definition
Filters: date range, currency
Response: result rows + metadata
```

---

## 14 — Labs and Exercises

Lab 1:

- Design sync OFS flow for branch transfer with maker-checker.

Lab 2:

- Implement idempotent retry behavior for timeout scenario.

Lab 3:

- Build override escalation decision table.

Lab 4:

- Design async staging + OFS queue flow for 100k daily records.

Exercises:

1. Why is direct table write unsafe even if “faster”?
2. How would you distinguish transport timeout vs business failure?
3. What minimum fields are required for traceability?

---

## 15 — Senior Checklist

- Can explain OFS lifecycle clearly.
- Can design idempotent integration under retries.
- Can handle override pathways safely.
- Can design sync/async decisions with tradeoffs.
- Can triage OFS incidents under pressure.


---

## Chapter 5 Step-by-Step Execution Plan

1. Learn OFS request/response structure.
2. Practice INPUT/AUTHORISE/ENQUIRY/REVERSE flows.
3. Build override decision matrix.
4. Implement idempotency key handling.
5. Compare sync vs async design under load.
6. Run timeout and duplicate replay simulations.
7. Build incident runbook for OFS failures.

## Mermaid Diagrams

### Beginner: OFS Round Trip

```mermaid
sequenceDiagram
participant C as Channel
participant M as Middleware
participant O as OFS
participant T as T24
C->>M: Request
M->>O: OFS Message
O->>T: Execute
T-->>O: Response
O-->>M: Success/Error/Override
M-->>C: Final API Response
```

### Advanced: Idempotent Retry

```mermaid
flowchart TD
A[Receive tx_ref] --> B{tx_ref exists?}
B -- Yes --> C[Return Stored Result]
B -- No --> D[Process OFS Once]
D --> E[Persist tx_ref + outcome]
E --> F[Return Result]
```

## Easy Example

If network fails after sending request, do not resend blindly; check by transaction reference first.

## Complex Example

Two systems retry same payment with same tx_ref during network partition. Middleware dedupe store returns prior state while reconciliation confirms single posting. No duplicate financial impact occurs.

---

## OFS Manager, Source Types, and Runtime Routing

### OFS Manager responsibilities

- Parse OFS request syntax.
- Validate structural correctness.
- Route to target application/function.
- Execute business processing flow.
- Return structured response.

### OFS source types (common)

- Online (interactive)
- Batch (scheduled/high volume)
- API/middleware
- Browser/service channels

Source type matters for tracing, controls, and workload behavior.

## OFS Java Integration Pattern (Practical)

Typical modern flow:

1. Channel sends JSON request.
2. Java/Spring service validates and enriches data.
3. OFS builder maps DTO -> OFS request.
4. Connector sends OFS request to T24.
5. Response parser maps OFS -> API response DTO.
6. Logs/correlation IDs persisted for traceability.

Mapping example:

```json
{
  "customerName": "Affan",
  "country": "PK"
}
```

```text
CUSTOMER,I/PROCESS,...,NAME.1=AFFAN,COUNTRY=PK
```

Minimal integration pipeline:

```text
REST API -> DTO Validation -> OFS Builder -> T24 Connector -> OFS Parser -> JSON Response
```

## Real Production Debugging for OFS

When a transfer fails/stalls:

1. Check inbound API request + correlation ID.
2. Check generated OFS payload correctness.
3. Check OFS response class (error/override/success).
4. Check authorization/lifecycle state.
5. Check lock/timeouts/retries/duplicates.
6. Confirm final accounting state before retry.

Debug checklist template:

```text
[ ] Correlation ID confirmed
[ ] Raw OFS request captured
[ ] OFS response class identified (SUCCESS/ERROR/OVERRIDE)
[ ] Authorization state verified
[ ] Duplicate/retry status verified
[ ] Final posting/accounting state confirmed
```

Common production issue classes:

- malformed request mapping,
- permission/authorization failures,
- record lock contention,
- timeout with unknown completion,
- async queue backlog.

## Section Quiz — OFS Operations

1. What does OFS Manager do?
2. Why can a timeout not be treated as guaranteed failure?
3. Why is tx reference idempotency mandatory?
4. What is the difference between ERROR and OVERRIDE?
5. In debugging, why confirm final core state before retry?

### Answer Key

1. Parse, validate, route, execute, respond.
2. Core may still process after upstream timeout.
3. To prevent duplicate financial processing on retries.
4. ERROR rejects; OVERRIDE is controlled warning path.
5. Retry without state check can create duplicate posting.

---

## Cross-Chapter References

- [Chapter 02](chapter-02-t24-architecture-and-ecosystem.md) for layering rationale and middleware/OFS separation of concerns.
- [Chapter 06](chapter-06-core-applications-and-modules.md) for target business applications invoked by OFS requests.
- [Chapter 08](chapter-08-tafj-runtime-deployment-and-ops.md) for operational troubleshooting of integration failures.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
