# Chapter 6 — T24 Core Applications & Modules (Complete Beginner-to-Advanced Course)


## Learning Objectives

- Trace business transactions across modules and accounting artifacts.
- Differentiate configuration-driven behavior from code-driven behavior.
- Diagnose module outcomes using lifecycle and parameter context.

## Key Terms

CUSTOMER, ACCOUNT, FUNDS.TRANSFER, STMT.ENTRY, CATEG.ENTRY, LOCAL.REF, PARAMETER

This document is a complete standalone course on key T24 applications and module behavior.

---

## Table of Contents

1. Module landscape and how to study it
2. Master data applications
3. Transaction modules
4. Accounting applications and posting traces
5. Configuration applications
6. Lifecycle behavior and authorization
7. Balance semantics
8. Cross-module transaction walk-throughs
9. Common production misconfigurations
10. Labs and exercises
11. Senior checklist

---

## 1 — Module Landscape

T24 work is cross-functional. One business event touches:

- master data,
- transaction module,
- accounting outputs,
- configuration rules,
- authorization controls.

---

## 2 — Master Data Applications

### `CUSTOMER`

Stores legal/customer identity and profile.

### `ACCOUNT`

Stores account-level product and balance metadata.

### `CURRENCY`

Defines currency behavior and conversion parameters.

### `COMPANY`

Defines legal-entity context in multi-company setups.

### `CATEGORY`

Maps accounting categories to GL behavior.

### `DEPT.ACCT.OFFICER`

Ownership and operational assignment metadata.

---

## 3 — Transaction Modules

### `FUNDS.TRANSFER (FT)`

Core payment movement between accounts.

### `FOREX (FX)`

Currency conversion deals and rates.

### `TELLER (TT)`

Cash and counter operations.

### `LOANS (LD)`

Loan lifecycle: origination, repayment, schedule impacts.

### `DEPOSITS`

Term/money market and deposit-specific lifecycle rules.

### `SECURITIES (SC)`

Investment/securities operations where applicable.

---

## 4 — Accounting Applications and Posting Traces

- Cross-reference: Double-entry and ledger principles are introduced in [Chapter 1, Section 4 — Double-Entry Accounting](chapter-01-banking-fundamentals.md#4--double-entry-accounting-practical).
- Cross-reference: OFS transaction execution path is in [Chapter 5, Section 11 — End-to-End Integration Patterns](chapter-05-ofs-and-integration.md#11--end-to-end-integration-patterns).

### `STMT.ENTRY`

Account/customer statement-facing entries.

### `CATEG.ENTRY`

Category/GL accounting entries.

### `ACCT.ACTIVITY`

Activity-level perspective on posting-affecting operations.

Key understanding:

- One business transaction can create multiple accounting artifacts.
- Customer-side and GL-side views must both reconcile.

---

## 5 — Configuration Applications

### `VERSION`

Controls input forms and field behavior.

### `ENQUIRY`

Controls query/report outputs.

### `COMPANY.PARAM` and module `PARAMETER`

Company/module-level behavior settings.

### `LOCAL.REF`

Environment/business constants storage (prefer over hardcoding).

### `EB.LOOKUP`

Lookup/validation table patterns.

---

## 6 — Lifecycle Behavior and Authorization

Most modules have multi-step lifecycle states.

Typical idea:

- Input stage (pending/unauthorized)
- Authorize stage (finalized effect)

Do not assume input stage equals final posting outcome.

---

## 7 — Balance Semantics

### Working/Ledger balance

Book-posted accounting view.

### Available balance

Working balance adjusted for holds and constraints.

Practical result:

- same working balance can still mean different spendable amount.

---

## 8 — Cross-Module Walkthroughs

### Walkthrough A: Internal transfer

1. Validate debit account, limits, status.
2. Validate credit account eligibility.
3. Create module transaction state.
4. Generate statement and category entries.
5. Authorize and finalize balances.

### Walkthrough B: FX deal impact

1. Capture deal terms.
2. Resolve applicable rate context.
3. Post multi-currency impacts.
4. Reflect entries in account and category dimensions.

---

## 9 — Common Production Misconfigurations

1. Wrong category mapping causes incorrect GL impact.
2. Company parameter mismatch yields different behavior across entities.
3. Hardcoded constants break environment portability.
4. Authorization rule gaps create control risk.

Troubleshooting order:

1. Validate company and module context.
2. Validate parameter records.
3. Trace generated accounting entries.
4. Check lifecycle state and approvals.

---

## 10 — Labs and Exercises

Lab 1:

- Trace a funds transfer from input to authorized accounting artifacts.

Lab 2:

- Compare available vs working balance effects under card hold.

Lab 3:

- Replace hardcoded routing value with `LOCAL.REF` pattern.

Exercises:

1. Why do we need both statement and category entries?
2. What is the risk of parameter drift across companies?
3. When should config solve a problem instead of code?

---

## 11 — Senior Checklist

- Can map any transaction module to its accounting outputs.
- Can explain lifecycle states to operations teams.
- Can distinguish config issue vs code issue quickly.
- Can design portable solutions using `LOCAL.REF` and parameters.


---

## Chapter 6 Step-by-Step Execution Plan

1. Learn master applications (`CUSTOMER`, `ACCOUNT`, `COMPANY`).
2. Learn transaction modules (FT/FX/TT/LD).
3. Trace one transaction to `STMT.ENTRY` and `CATEG.ENTRY`.
4. Learn how parameters and `LOCAL.REF` influence behavior.
5. Practice input vs authorize impact analysis.
6. Simulate 5 config errors and triage.
7. Produce module-to-accounting mapping sheet.

## Mermaid Diagrams

### Beginner: Module to Entries

```mermaid
flowchart LR
A[FT Transaction] --> B[STMT.ENTRY]
A --> C[CATEG.ENTRY]
```

### Advanced: Config-Driven Posting

```mermaid
flowchart TD
A[Transaction Input] --> B[Read Company/Module Params]
B --> C[Resolve Category/Rules]
C --> D[Generate Posting Legs]
D --> E[Create STMT/CATEG Entries]
E --> F[Authorize + Finalize]
```

## Easy Example

A transfer between two accounts updates customer statement entries and GL category entries.

## Complex Example

Cross-company FX transfer uses company-specific parameter set for category mapping. Wrong param environment leads to incorrect GL posting. Recovery requires controlled reversals and corrected re-processing.

---

## Section Quiz — Core Modules

1. Why do `STMT.ENTRY` and `CATEG.ENTRY` both exist?
2. What is the difference between input and authorize impact?
3. Why is `LOCAL.REF` preferred over hardcoded constants?
4. What is a frequent cause of wrong GL posting?
5. Why must company context be checked during triage?

### Answer Key

1. One reflects account statement view, the other GL/category accounting view.
2. Input may be pending; authorize finalizes business effect.
3. Portability, maintainability, and environment-safe behavior.
4. Category/parameter misconfiguration.
5. Different entities can have different rules/parameters and data scope.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
