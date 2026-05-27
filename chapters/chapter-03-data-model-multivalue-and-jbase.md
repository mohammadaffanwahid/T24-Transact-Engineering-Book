# Chapter 3 — Data Model (MultiValue / jBASE) (Complete Beginner-to-Advanced Course)


## Learning Objectives

- Model business data correctly using field/value/sub-value structures.
- Prevent associated-value alignment errors in MultiValue updates.
- Design index-aware retrieval patterns for operational scale.

## Key Terms

MultiValue, field/value/sub-value, @FM/@VM/@SM, jBASE, indexing, $NAU, $HIS

This document is a full standalone course for understanding the T24 MultiValue/jBASE data model.

---

## Table of Contents

1. Why this chapter matters
2. SQL vs MultiValue mental model
3. Record anatomy: field/value/sub-value
4. Delimiters and dynamic arrays
5. Keys, IDs, and record identity
6. Main vs `$NAU` vs `$HIS`
7. Dictionary and index fundamentals
8. Read/write behavior and edge cases
9. Associated-value design patterns
10. Performance engineering
11. Debugging playbook
12. Detailed examples
13. Labs and exercises
14. Senior checklist

---

## 1 — Why This Chapter Matters

The data model is the foundation for:

- InfoBasic correctness,
- enquiry performance,
- COB safety,
- production debugging speed.

If you misunderstand this layer, higher-level logic will fail in subtle ways.

---

## 2 — SQL vs MultiValue Mental Model

### SQL style

- one-to-many represented via child tables and joins.

### MultiValue style

- one record can hold repeated values and sub-values.

Example idea:

- one customer record contains multiple phone numbers and tags.

Benefits:

- compact data access for many workflows.

Tradeoff:

- positional alignment becomes your responsibility.

---

## 3 — Record Anatomy

Notation:

`<FIELD, VALUE, SUBVALUE>`

Interpretation:

- field = top-level slot,
- value = repeated occurrence inside field,
- sub-value = nested item inside one value.

Conceptual examples:

- `<10>` = full field 10
- `<10,2>` = second repeated value
- `<10,2,1>` = first sub-value in second value

---

## 4 — Delimiters and Dynamic Arrays

Core marks:

- `@FM` field mark
- `@VM` value mark
- `@SM` sub-value mark

Common functions/operators used around this model:

- `DCOUNT`
- `EXTRACT`
- `INSERT`
- `REMOVE`
- `LOCATE`

These are core tools in daily T24 programming.

---

## 5 — Keys, IDs, Record Identity

T24 IDs are often business-meaningful and compound.

Do not assume:

- numeric-only IDs,
- auto-increment behavior,
- strict lexical order equals business chronology.

Design and validation should treat IDs as domain identifiers, not generic integers.

---

## 6 — Main vs `$NAU` vs `$HIS`

- Main file: live authorized state.
- `$NAU`: pending/unauthorized state.
- `$HIS`: history state/snapshots.

Operational impact:

- “not found” in main file can still exist in pending/unauthorized layer.
- support and reconciliation often require checking multiple lifecycle views.

---

## 7 — Dictionary and Index Fundamentals

Dictionary items influence interpretation and retrieval.

Indexes are crucial for:

- fast enquiry,
- fast batch selection,
- predictable runtime.

Without proper index strategy, large datasets create severe operational latency.

---

## 8 — Read/Write Behavior and Edge Cases

### Missing record vs empty field

- missing record: ID does not exist in target lifecycle view.
- empty field: field exists but is empty.
- non-existent field position: sparse record without that slot.

These are logically different and code must handle them explicitly.

---

## 9 — Associated-Value Design Patterns

If two fields are associated by position, they must be changed together.

Pattern:

- field A value #n = phone number
- field B value #n = phone type

Unsafe update example:

- adding phone at A#3 but forgetting B#3.

Safe update concept:

- compute next position once,
- set all associated fields at same index,
- validate consistency after write.

---

## 10 — Performance Engineering

- Cross-reference: Query tuning and user-facing search design are covered in [Chapter 7, Section 9 — Performance Engineering](chapter-07-version-and-enquiry.md#9--performance-engineering).
- Cross-reference: Batch runtime impact of data access patterns is covered in [Chapter 9, Section 6 — Performance and Runtime Management](chapter-09-cob-and-batch-processing.md#6--performance-and-runtime-management).

Rules:

1. Design queries with index path.
2. Avoid broad scans in online flows.
3. Validate with production-like data volume.
4. Benchmark and track regressions.

Anti-patterns:

- full-file scans for routine tasks,
- repeated heavy parsing in hot loops,
- ignoring company/context filters.

---

## 11 — Debugging Playbook

When data behavior is wrong:

1. Validate ID and company context.
2. Validate lifecycle view (main vs pending/history).
3. Inspect associated value alignment.
4. Verify selection/index path.
5. Reproduce with minimal deterministic case.

---

## 12 — Detailed Examples

### Example A: Multi-phone customer model

Conceptual structure:

- Field 10: phones = `0300...,0311...,0322...`
- Field 11: phone types = `MOBILE,HOME,WORK`

Index alignment:

- phone #2 must match type #2.

### Example B: Missing index impact

Scenario:

- enquiry runs on 2M records with non-indexed filter.

Likely result:

- slow response,
- increased system load,
- possible COB window impact if reused in batch.

### Example C: Lifecycle lookup confusion

Scenario:

- maker saved record but authorizer cannot find it in main.

Likely explanation:

- record still in pending unauthorized state (`$NAU`).

---

## 13 — Labs and Exercises

Lab 1:

- Convert SQL customer+phones schema into MV field/value design.

Lab 2:

- Implement associated value update logic with consistency checks.

Lab 3:

- Create debugging checklist for “record missing” complaint.

Lab 4:

- Design index plan for 5 high-traffic enquiries.

Exercises:

1. Why is empty field not same as non-existent field?
2. What happens if associated values are misaligned?
3. How can missing index affect both online and COB processing?

---

## 14 — Senior Checklist

- Can explain MV model to SQL-only engineers clearly.
- Can model associated values safely.
- Can reason through lifecycle data views.
- Can design index strategy from business queries.
- Can debug data-shape issues quickly in incidents.


---

## Chapter 3 Step-by-Step Execution Plan

1. Learn field/value/sub-value with 10 manual records.
2. Convert one SQL model into MultiValue model.
3. Practice associated-value alignment updates.
4. Practice main vs `$NAU` vs `$HIS` lookup cases.
5. Learn index impact using slow/fast query comparison.
6. Debug 5 intentionally broken MV records.
7. Document your own MV modeling ruleset.

## Mermaid Diagrams

### Beginner: MultiValue Record Shape

```mermaid
flowchart TD
A[Record] --> B[Field 10 Phones]
A --> C[Field 11 Phone Types]
B --> D[Value 1]
B --> E[Value 2]
C --> F[Value 1]
C --> G[Value 2]
```

### Advanced: Lifecycle Views

```mermaid
flowchart LR
A[INPUT] --> B[$NAU]
B --> C{AUTHORISED?}
C -- Yes --> D[Main File]
C -- No --> B
D --> E[$HIS over time]
```

## Easy Example

One customer can have 3 phone numbers in one record; no separate phone table is required.

## Complex Example

During batch enrichment, phone value #4 is inserted but phone-type array remains length 3. Downstream compliance parser misclassifies contacts, causing sanctions false negatives. Fix requires atomic associated-field updates and integrity checks.

---

## Section Quiz — jBASE and MultiValue

1. Difference between field, value, sub-value?
2. Why are associated values risky?
3. Main vs `$NAU` vs `$HIS` purpose?
4. Why can missing index hurt COB?
5. Empty field vs non-existent field difference?

### Answer Key

1. Top-level slot, repeated element, nested repeated element.
2. Positional misalignment corrupts business meaning.
3. Authorized live state, pending unauthorized state, historical state.
4. Large scans increase runtime and block batch windows.
5. Empty exists but blank; non-existent means position not present.

---

## Cross-Chapter References

- [Chapter 04](chapter-04-infobasic-programming.md) for language-level manipulation of MultiValue records.
- [Chapter 07](chapter-07-version-and-enquiry.md) for query/form behavior driven by data shape and indexing.
- [Chapter 09](chapter-09-cob-and-batch-processing.md) for batch performance sensitivity to indexing and data access.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
