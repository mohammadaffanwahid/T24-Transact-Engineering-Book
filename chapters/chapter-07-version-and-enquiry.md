# Chapter 7 — VERSION & ENQUIRY (Complete Beginner-to-Advanced Course)


## Learning Objectives

- Build secure, usable VERSION configurations for role-specific workflows.
- Design ENQUIRY definitions that are correct and performant at scale.
- Apply conditional controls and visibility policies without data leakage.

## Key Terms

VERSION, ENQUIRY, conditional mandatory, role visibility, selection fields, query performance

This is a complete standalone course for building and tuning VERSION and ENQUIRY artifacts in T24.

---

## Table of Contents

1. Why VERSION/ENQUIRY mastery matters
2. VERSION fundamentals
3. VERSION field controls
4. Conditional logic and validation hooks
5. ENQUIRY fundamentals
6. Selection/filter design
7. Sort/display/conversion behavior
8. Multi-company and security controls
9. Performance engineering
10. Common mistakes and fixes
11. Practical build examples
12. Labs and exercises
13. Senior checklist

---

## 1 — Why It Matters

VERSION and ENQUIRY are daily operational tools.

Strong design improves:

- data quality,
- user productivity,
- security,
- system performance.

---

## 2 — VERSION Fundamentals

VERSION defines form behavior over application context.

Core concerns:

- field ordering and grouping,
- role-specific visibility,
- validation and conversion behavior,
- lifecycle-aware input constraints.

---

## 3 — VERSION Field Controls

Typical controls include:

- mandatory,
- noinput,
- nodisplay,
- default,
- single,
- group.

Example (concept):

- `INTERNAL.CREDIT.SCORE` -> hidden for teller role.
- `ACCOUNT.TYPE` -> mandatory for account opening versions.

---

## 4 — Conditional Logic and Validation Hooks

Use conditional constraints for business-specific behavior.

Examples:

- Make field mandatory only when `ACCOUNT.TYPE = SAVINGS`.
- Show field only for supervisor class.

Validation routines should:

- return clear errors,
- avoid side effects,
- be testable with role/product combinations.

---

## 5 — ENQUIRY Fundamentals

ENQUIRY controls query behavior:

- source file,
- selection fields/operators,
- fixed vs dynamic filters,
- sorting,
- display formatting.

ENQUIRY should answer a concrete operational question.

---

## 6 — Selection/Filter Design

Design principles:

- choose business-relevant filters,
- keep filters index-friendly,
- avoid broad scans by default,
- constrain by company/context explicitly.

---

## 7 — Sort/Display/Conversion

Good query UX needs:

- meaningful default sort,
- clear display columns,
- conversions for user readability,
- stable behavior across large result sets.

---

## 8 — Multi-Company and Security Controls

Must enforce:

- company-specific visibility,
- role-based field access,
- restricted sensitive outputs.

Risk of poor control:

- data leakage,
- compliance breaches,
- incorrect operational actions.

---

## 9 — Performance Engineering

- Cross-reference: Underlying index and MultiValue constraints are explained in [Chapter 3, Section 7 — Dictionary and Index Fundamentals](chapter-03-data-model-multivalue-and-jbase.md#7--dictionary-and-index-fundamentals).

High-impact rules:

- align primary filters with index strategy,
- test with production-like record counts,
- avoid expensive derived fields in massive queries,
- baseline response times and monitor regressions.

---

## 10 — Common Mistakes and Fixes

Mistake: generic query with no strong filter path.
Fix: redesign selection fields and supporting index.

Mistake: mandatory fields applied too broadly.
Fix: conditional mandatory rules by type/role.

Mistake: sensitive fields visible to all.
Fix: split version or role-based display control.

---

## 11 — Practical Build Examples

Example A: Accounts opened in last 30 days

- filter on opening date range,
- sort by currency,
- show account, customer, status, open date.

Example B: Conditional field requirement

- savings-specific compliance field mandatory only for savings.

Example C: Performance rescue

- identify non-indexed filter,
- redesign selection,
- measure before/after latency.

---

## 12 — Labs and Exercises

Lab 1:

- Build enquiry for recent account openings and optimize under volume.

Lab 2:

- Build version with role-based hidden fields and conditional mandatory logic.

Lab 3:

- Troubleshoot a 20-second enquiry and bring it under 1 second.

Exercises:

1. When use fixed selection vs dynamic filter?
2. How can a conversion field affect query performance?
3. What is minimum security model for sensitive outputs?

---

## 13 — Senior Checklist

- Can design complex VERSION behavior safely.
- Can tune ENQUIRY for realistic data volumes.
- Can enforce multi-company and role visibility rules.
- Can troubleshoot slow queries systematically.


---

## Chapter 7 Step-by-Step Execution Plan

1. Build simple VERSION with mandatory/default fields.
2. Add conditional mandatory logic by account type.
3. Build ENQUIRY with date and currency filters.
4. Add sorting and display conversion.
5. Add role-based visibility restrictions.
6. Tune ENQUIRY with index-aware fields.
7. Benchmark and document before/after latency.

## Mermaid Diagrams

### Beginner: VERSION Validation Path

```mermaid
flowchart LR
A[User Input] --> B[Field Rules]
B --> C[Validation/Conversion]
C --> D[Accept or Error]
```

### Advanced: ENQUIRY Performance Path

```mermaid
flowchart TD
A[User Query] --> B[Selection Fields]
B --> C{Indexed?}
C -- Yes --> D[Fast Retrieval]
C -- No --> E[Full Scan]
E --> F[Slow Response]
D --> G[Display/Sort/Convert]
```

## Easy Example

Make `ACCOUNT.TYPE` mandatory only when opening account form is used.

## Complex Example

A multi-company ENQUIRY initially scans 8M rows due to unindexed filter. Redesigning selection field and fixed company filter reduces runtime from 32s to 0.8s.

---

## Section Quiz — VERSION and ENQUIRY

1. Why create different VERSIONs for same application?
2. When should conditional mandatory rules be used?
3. Why must ENQUIRY filters be index-aware?
4. What is a security risk in badly designed ENQUIRY?
5. VERSION vs ENQUIRY in one line each?

### Answer Key

1. Different roles/workflows need different field controls.
2. When requirements vary by product/type/user context.
3. To avoid slow scans and operational latency.
4. Sensitive data exposure or cross-company leakage.
5. VERSION=configured form/workflow; ENQUIRY=configured query/report.

---

## Cross-Chapter References

- [Chapter 03](chapter-03-data-model-multivalue-and-jbase.md) for index and MultiValue effects on enquiry performance.
- [Chapter 06](chapter-06-core-applications-and-modules.md) for application context for screen/query design.
- [Chapter 08](chapter-08-tafj-runtime-deployment-and-ops.md) for performance troubleshooting in production.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
