# Chapter 8 — TAFJ Runtime, Deployment & Ops (Complete Beginner-to-Advanced Course)


## Learning Objectives

- Operate TAFJ services with disciplined deployment and rollback practice.
- Triage runtime incidents by separating functional vs infrastructure causes.
- Manage performance bottlenecks and service recovery with minimal risk.

## Key Terms

TAFJ runtime, service lifecycle, deployment safety, observability, pool exhaustion, rollback

Standalone complete course for operating T24 on TAFJ runtime.

---

## Table of Contents

1. Runtime architecture overview
2. TAFJ components and config mindset
3. Service management and control
4. Build/compile/deploy lifecycle
5. Logging and observability
6. Performance and pool behavior
7. Incident response and triage
8. Restart strategies and risk
9. Environment governance
10. Release safety playbook
11. Troubleshooting & debugging
12. Monitoring & alerting
13. Labs and exercises
14. Senior checklist

---

## 1 — Runtime Architecture Overview

TAFJ provides Java/JVM execution for T24 workloads.

Senior responsibility:

- understand runtime dependencies,
- diagnose failures quickly,
- deploy safely without business disruption.

---

## 2 — Components and Configuration Mindset

You should know where to find and validate:

- runtime properties,
- service definitions,
- source/runtime artifact locations,
- environment-specific overrides.

Rule: configuration should be controlled, versioned, and change-reviewed.

---

## 3 — Service Management and Control

Typical operations:

- check health/status,
- restart specific service,
- verify downstream dependency recovery,
- avoid unnecessary global restart.

Smallest-safe-action principle is key.

---

## 4 — Build/Compile/Deploy Lifecycle

Safe pipeline:

1. build/compile validation,
2. package integrity check,
3. controlled deploy,
4. smoke transaction test,
5. post-deploy monitoring.

Never deploy unverified build artifacts.

---

## 5 — Logging and Observability

You need fast answers to:

- Is this a business validation failure?
- Is this runtime/service failure?
- Is this dependency/connectivity failure?

Use correlation IDs and consistent log context fields.

---

## 6 — Performance and Pool Behavior

Common bottlenecks:

- connection pool saturation,
- service thread exhaustion,
- high-latency dependencies.

Typical symptoms:

- intermittent timeouts,
- elevated response times,
- queue backlog growth.

Mitigation sequence:

1. confirm saturation source,
2. throttle load if needed,
3. targeted service action,
4. long-term tuning.

---

## 7 — Incident Response and Triage

- Cross-reference: OFS-specific failure diagnosis workflow is covered in [Chapter 5, Section 12 — Failure Modes and Troubleshooting](chapter-05-ofs-and-integration.md#12--failure-modes-and-troubleshooting).
- Cross-reference: COB-specific incident communication model is in [Chapter 9, Section 9 — Incident Communication Model](chapter-09-cob-and-batch-processing.md#9--incident-communication-model).

Structured triage:

1. identify impact scope,
2. capture representative failing references,
3. classify failure type,
4. correlate logs across layers,
5. choose controlled mitigation,
6. verify recovery.

---

## 8 — Restart Strategies and Risk

### Graceful restart

- preferred when possible,
- minimizes in-flight disruption.

### Hard restart

- emergency option,
- higher risk to in-flight operations.

Restart decision should be explicit and documented.

---

## 9 — Environment Governance

Maintain strong boundaries:

- SIT for integration testing,
- UAT for business validation,
- PROD for controlled live operation.

Avoid:

- manual drift,
- untracked config changes,
- environment-specific hidden assumptions.

---

## 10 — Release Safety Playbook

Before release:

- verify change scope,
- validate rollback path,
- communicate risk window.

During release:

- execute checklist,
- monitor health markers,
- keep decision owner clear.

After release:

- run smoke/business tests,
- monitor for delayed regressions,
- capture lessons learned.

---

## 11 — Troubleshooting & Debugging

When production breaks, you need a systematic approach. Panic and wild guessing creates more problems.

### First Response (Within 1 minute)

1. **Identify scope**: Is it one user, one channel, all users, or all channels?
2. **Identify start time**: When did it first occur? Any recent change?
3. **Collect one failing example**: A specific transaction reference, customer ID, or request
4. **Alert the team**: Even if you don't have solution yet

### Log Navigation

#### Correlation ID Pattern

Every request should carry a unique correlation ID through all layers.

Example flow:

```
Channel: correlation_id=CTX-2026-05-27-123456
  → Middleware (logs CTX-2026-05-27-123456)
  → OFS call (logs CTX-2026-05-27-123456)
  → InfoBasic routine (logs CTX-2026-05-27-123456)
  → Database access (logs CTX-2026-05-27-123456)
  → Response (logs CTX-2026-05-27-123456)

Benefit: grep correlation_id=CTX-2026-05-27-123456 in all logs → full request timeline
```

#### Log Levels

- **ERROR**: Something failed; customer-facing impact
- **WARN**: Unexpected but recoverable; possible future impact
- **INFO**: Normal operational events; high volume
- **DEBUG**: Detailed execution trace; verbose, usually disabled in prod

Smart pattern:

```
grep "ERROR" /logs/service.log | grep "2026-05-27" | head -20
  → See recent errors for today

grep "ERROR" /logs/service.log | tail -100 | awk '{print $1}' | sort | uniq -c
  → See error frequency by timestamp

grep "correlation_id=CTX-2026-05-27-123456" /logs/* 
  → See full trace of one request across all log files
```

### Database Debugging

#### Query Performance Issues

Symptom: Request timeout, logs show long-running queries.

Diagnostic steps:

1. Identify slow query from logs
2. Run query in isolation with timing
3. Check if proper indexes exist
4. Run query against test data to test fix
5. Apply optimization (index or rewrite)
6. Validate on test environment first

#### Lock Contention

Symptom: Random timeouts, successful rerun usually works.

Pattern:

```
1. Check which file/record is locked
2. Identify which process holds lock
3. Assess safety of kill: is operation complete?
4. Option A: Wait for operation to finish
5. Option B: Controlled process kill (if safe)
6. Monitor for recovery: ensure clean restart
```

#### Data Consistency Issues

Symptom: Different users see different balances for same account.

Root causes:

- Uncommitted transaction
- Replication lag
- Cache staleness
- Accounting mismatch

Diagnostic:

```
1. Query primary database (not cache/replica)
2. Verify STMT.ENTRY vs CATEG.ENTRY match
3. Check for in-flight transactions
4. Verify cache invalidation happened
5. If mismatch: controlled reconciliation
```

### Common Production Issues

#### Issue: Balance doesn't update after transfer

Root cause: Async posting or delayed journal commit

Solution: Verify "AUTHORIZED" status, run after COB

#### Issue: Same transfer appears twice

Root cause: Duplicate processing due to failed idempotency

Solution: Verify idempotency key storage, reverse duplicate if needed

#### Issue: Enquiry returns no results

Root cause: Filters too narrow, data in wrong company, or wrong status

Solution: Loosen filters, check company context, verify index

#### Issue: Intermittent timeouts

Root cause: Resource saturation on certain load patterns

Solution: Profile by time-of-day, identify bottleneck, optimize

### Performance Profiling

#### CPU Profiling

Use Java Flight Recorder or equivalent:

```
1. Start with profiling enabled
2. Reproduce slow behavior
3. Analyze results: where is CPU spent?
4. Optimize hottest methods first
```

#### Memory Profiling

Look for memory leaks:

```
1. Capture heap at baseline
2. Run for 24 hours
3. Capture heap again
4. Compare growth: indicates leak?
5. Analyze retained objects
6. Fix: release references, limit caches
```

#### Database Profiling

Identify slow queries:

```
1. Log all queries > 100ms
2. Aggregate by query type
3. For most-common slow query: add index or rewrite
4. Test: does it still appear in slow log?
```

### Debugging Checklist

- [ ] Identified exact scope
- [ ] Found one failing example
- [ ] Checked recent deployments
- [ ] Collected correlation ID trace
- [ ] Verified primary database state
- [ ] Checked resource utilization
- [ ] Identified bottleneck component
- [ ] Reproduced on test environment
- [ ] Applied fix and validated
- [ ] Monitored 24 hours post-fix

---

## 12 — Monitoring & Alerting

Production reliability depends on early warning. You need dashboards and alerts that tell you problems exist before customers complain.

### Key Metrics to Monitor

#### Transaction Metrics

- **Transaction volume**: Requests per minute by type
- **Transaction latency**: p50, p95, p99 response times
- **Transaction success rate**: % successful vs failed
- **Transaction errors**: Count and classification

Goals:

```
Success rate:  >= 99.5%
P99 latency:   < 2 seconds
Error spikes:  Alert if > 0.5% errors in 5-min window
Volume spikes: Alert if +50% vs baseline within 5 min
```

#### Resource Metrics

- **CPU utilization**: % used by service
- **Memory**: Heap usage, GC pause time
- **Database connections**: Active vs available
- **Disk I/O**: Read/write latency
- **Network**: Bytes/sec, packet loss

Goals:

```
CPU:           Alert if > 80% for 2+ min
Memory:        Alert if > 85% heap
Connections:   Alert if > 80% of pool
Disk I/O:      Alert if latency > 100ms
Network:       Alert if loss > 0.1%
```

#### Application Health

- **Pool saturation**: Thread availability
- **Queue depth**: Stuck or backing up?
- **Dependency latency**: Database, cache, third-party APIs
- **Batch job duration**: COB progress tracking

### Alert Design Principles

#### 1. Alert When Action Is Needed

Good alert:

```
"CPU sustained > 80% for 2+ min AND requests timing out"
  → Action: investigate load issue
```

Bad alert:

```
"CPU at 75%"
  → Action: wait and see
  → Result: ignored
```

#### 2. Low False Positive Rate

Pattern:

```
Alert if: CPU > 85% for > 5 minutes
  (not "CPU > 80% for > 30 seconds")
Effect: Real issues vs noise control
```

#### 3. Escalation by Severity

```
P3: Single user, non-critical → Email
P2: Multiple users, degraded → Slack + engineer
P1: All users affected → Page + team lead
```

### Dashboard Design

**Operational Dashboard**:
- Last 1 hour error rate, latency, volume
- By service/module
- Color coding (green/yellow/red)
- Click-through to logs

**Business Dashboard**:
- Transaction volume by type
- Settlement status
- Reconciliation rate
- EOD/COB status

**Technical Dashboard**:
- Resource utilization
- Dependency health
- Deployment status
- Capacity headroom

### Alert Routing

```
Morning (9 AM - 6 PM):
  P1: Page engineer + Slack team lead
  P2: Team Slack
  P3: Email

Evening (6 PM - 9 AM):
  P1: Page + SMS
  P2: Page (less urgent)
  P3: Log for next-morning review
```

### Alert Examples

**Good Alert: Pool Exhaustion**

```
Rule: Thread pool > 95% for > 1 minute
Detail: "Handler pool at 98%. Check downstream 
         latency. May need restart or throttling."
```

**Good Alert: Data Discrepancy**

```
Rule: Reconciliation unmatched > 1 hour
Detail: "1,247 unmatched entries. Check settlement 
         status or pipeline delays."
```

**Good Alert: Performance Regression**

```
Rule: P95 latency > 1.5x baseline for > 5 min
Detail: "Transfer latency now 800ms (baseline 500ms). 
         Check recent deployments or slow queries."
```

### On-Call Runbook

When paged, engineer needs quick context:

```
=== ALERT: Transfer Success Rate < 95% ===

IMMEDIATE (< 2 min):
1. Check dashboard current rate + error type
2. Grep logs for errors in last 5 min
3. Check recent deployments

DIAGNOSE (< 10 min):
1. Is it all transfers or specific type?
2. All customers or specific company?
3. Check dependencies: DB, OFS, external rails
4. Check resources: CPU, memory, connections

DECIDE (< 15 min):
1. Throttle or contact external party?
2. Config/rule change or code issue?
3. Resource saturation or restart needed?
4. Escalate if stuck?

EXECUTE & MONITOR:
1. Apply fix
2. Monitor recovery
3. Stand down when > 99%
4. Schedule post-mortem
```

### Monitoring Checklist

- [ ] Dashboards show current + historical trends
- [ ] Alerts trigger only when action needed
- [ ] Escalation paths clear
- [ ] MTTD < 2 min for P1 issues
- [ ] 95%+ of P1 alerts are real
- [ ] On-call runbook exists and practiced
- [ ] Metrics retained 30+ days
- [ ] Dashboards accessible 24/7
- [ ] Alerting tool tested monthly
- [ ] Post-mortems capture why detection was late

---

## 13 — Labs and Exercises

Lab 1:

- simulate high-latency incident and produce triage report.

Lab 2:

- design hotfix procedure during business hours.

Lab 3:

- compare graceful vs hard restart outcomes for in-flight traffic.

Exercises:

1. What are first 3 signals of pool exhaustion?
2. Why is “restart everything” a bad default?
3. What must a rollback plan contain?

---

## 15 — Senior Checklist

- Can execute reliable triage under pressure.
- Can deploy/rollback safely.
- Can separate functional vs infrastructural failures.
- Can protect production with controlled changes.


---

## Chapter 8 Step-by-Step Execution Plan

1. Learn runtime layout and service dependencies.
2. Learn compile/deploy validation steps.
3. Learn log navigation and correlation tracing.
4. Practice pool-exhaustion diagnosis.
5. Practice graceful vs hard restart decisioning.
6. Run hotfix simulation with rollback path.
7. Learn troubleshooting workflow and common issues.
8. Design dashboard and alert rules for your service.
9. Create on-call runbook with examples.
10. Build production triage checklist.

## Mermaid Diagrams

### Beginner: Deploy Flow

```mermaid
flowchart LR
A[Build/Compile] --> B[Deploy]
B --> C[Smoke Test]
C --> D[Monitor]
```

### Advanced: Incident Triage

```mermaid
flowchart TD
A[Error Spike] --> B{Functional or Infra?}
B -- Functional --> C[Validation/Data Path]
B -- Infra --> D[Service/Pool/Dependency]
C --> E[Targeted Fix]
D --> F[Mitigation/Restart Decision]
```

## Easy Example

After deploy, run one known transaction end-to-end before announcing success.

## Complex Example

Monday 9:05 AM pool saturation causes partial timeouts. Instead of full restart, team throttles burst source, restarts specific handler gracefully, and drains queue while preserving in-flight consistency.

---

## Section Quiz — Runtime and Ops

1. Why avoid default full restarts?
2. First triage split: functional vs infra means what?
3. Name two pool exhaustion symptoms.
4. Why must rollback path exist before deploy?
5. Why correlation IDs matter in production support?

### Answer Key

1. Higher disruption and in-flight risk.
2. Business-rule failure vs platform/service failure.
3. Timeouts, latency spikes, intermittent failures.
4. To restore service safely if regression appears.
5. They enable fast end-to-end trace across layers.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
