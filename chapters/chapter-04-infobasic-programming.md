# Chapter 4 — InfoBasic Programming (Complete Beginner-to-Advanced Tutorial)


## Learning Objectives

- Write safe InfoBasic routines from basic syntax through advanced patterns.
- Handle conversion, locking, dynamic arrays, and deterministic errors.
- Review and optimize routine performance for production workloads.

## Key Terms

InfoBasic, dynamic arrays, READ/READU, ICONV/OCONV, CALL, locking, error propagation

This document is a standalone, in-depth tutorial for InfoBasic in T24/Temenos environments. It is written for engineers who are new to banking and new to MultiValue programming.

Goal: after this chapter, you should be able to read, write, debug, and review InfoBasic routines with confidence in real banking projects.

---

## Table of Contents

1. What InfoBasic is and where it runs
2. How to think as a React engineer learning InfoBasic
3. Program structure and first runnable routine
4. Variables, assignment, naming, and conventions
5. Operators and expressions
6. Branching: IF/THEN/ELSE patterns
7. Looping patterns (FOR, LOOP/WHILE, LOOP/UNTIL)
8. Subroutines and program decomposition
9. CALL and parameter passing behavior
10. Strings and text processing functions
11. Numeric functions and validation
12. Dates, times, and conversion fundamentals
13. Dynamic arrays and MultiValue data manipulation
14. File handling and record IO
15. Selection processing (`SELECT`, `READNEXT`)
16. Matrix operations (`MATREAD`, `MATWRITE`)
17. Locking and concurrency (`READU`, `WRITEU`)
18. Error handling and `E`-array style patterns
19. Common T24-style APIs and coding patterns
20. Performance tuning for InfoBasic
21. Debugging workflow and production-safe diagnostics
22. Secure/upgrade-safe coding practices
23. Full mini-project examples
24. Beginner mistakes and how to avoid them
25. Advanced drills and interview-style questions
26. Senior engineer checklist

---

## 1 — What InfoBasic Is and Where It Runs

InfoBasic is the business programming language historically used in T24-style MultiValue systems.

You will use it for:

- validations,
- routines/hooks,
- data processing,
- batch logic,
- integration glue logic.

In TAFJ environments, InfoBasic source is compiled and executed via JVM/runtime infrastructure.

Key point: this is not a frontend scripting language. It is core transactional logic close to financial records.

---

## 2 — How to Think as a React Engineer Learning InfoBasic

React habits that help:

- decomposing logic into smaller units,
- explicit state transitions,
- defensive programming.

Habits to unlearn:

- assuming JSON-like object models,
- assuming SQL-style normalized traversal,
- assuming exceptions are primary error control.

New mindset:

- dynamic arrays + positional semantics,
- explicit locks for write safety,
- deterministic error flow,
- lifecycle-aware business operations.

---

## 3 — Program Structure and First Runnable Routine

Typical simple routine:

```basic
SUBROUTINE DEMO.HELLO(NAME, OUT.MSG)
    * Simple greeting
    IF NAME = "" THEN
        OUT.MSG = "Hello, Unknown"
    END ELSE
        OUT.MSG = "Hello, ":NAME
    END
RETURN
```

Key pieces:

- `SUBROUTINE` declaration
- parameters
- statements
- `RETURN`

Standalone style script fragments may use `STOP` or `ABORT` in some contexts, but business routines generally return status cleanly.

---

## 4 — Variables, Assignment, Naming, and Conventions

InfoBasic variables are created on assignment.

```basic
CUSTOMER.ID = "C12345"
AMOUNT = 2500
IS.VALID = 1
```

Common style conventions in T24 landscapes:

- uppercase names
- dot-separated names for readability
- explicit semantic suffixes (`.ID`, `.AMT`, `.ERR`)

Example:

```basic
FT.ID = "FT2026000123"
DEBIT.ACCT = "001234567890"
CREDIT.ACCT = "009876543210"
ERR.MSG = ""
```

---

## 5 — Operators and Expressions

### Comparison operators

Word operators and symbolic forms can both appear depending on coding style:

- `EQ` / `=`
- `NE` / `#`
- `GT` / `>`
- `LT` / `<`
- `GE` / `>=`
- `LE` / `<=`

```basic
IF AMOUNT GT 0 THEN
    STATUS = "POSITIVE"
END

IF CURRENCY = "USD" THEN
    RATE.TYPE = "DOMESTIC"
END
```

### Logical patterns

```basic
IF (AMOUNT GT 0) AND (ACCOUNT.ID # "") THEN
    OK = 1
END ELSE
    OK = 0
END
```

### Concatenation

InfoBasic uses `:` commonly for concatenation.

```basic
FULL.REF = COMPANY: "-": MODULE: "-": TXN.NO
```

---

## 6 — Branching: IF/THEN/ELSE Patterns

### Basic IF

```basic
IF CUSTOMER.TYPE = "INDIVIDUAL" THEN
    KYC.PATH = "PERSON"
END
```

### IF/ELSE

```basic
IF BALANCE GE AMOUNT THEN
    CAN.DEBIT = 1
END ELSE
    CAN.DEBIT = 0
END
```

### Nested conditions

```basic
IF ACCOUNT.STATUS = "OPEN" THEN
    IF AMOUNT GT 0 THEN
        ALLOW.POST = 1
    END ELSE
        ALLOW.POST = 0
        ERR = "Amount must be > 0"
    END
END ELSE
    ALLOW.POST = 0
    ERR = "Account not open"
END
```

Recommendation: prefer guard-style returns or status flags to reduce deep nesting.

---

## 7 — Looping Patterns

### FOR/NEXT

```basic
FOR I = 1 TO 10
    TOTAL = TOTAL + I
NEXT I
```

### LOOP WHILE REPEAT

```basic
I = 1
LOOP WHILE I LE 5
    PRINT "I=" : I
    I = I + 1
REPEAT
```

### LOOP UNTIL REPEAT

```basic
DONE = 0
LOOP UNTIL DONE
    INPUT.VALUE = "X"  ; * placeholder
    IF INPUT.VALUE = "X" THEN DONE = 1
REPEAT
```

When processing select lists, `READNEXT` loop is more common (covered later).

---

## 8 — Subroutines and Program Decomposition

Use `GOSUB` for internal labeled blocks and `CALL` for external routines.

```basic
SUBROUTINE DEMO.CALC(A, B, SUM)
    GOSUB INIT
    GOSUB DO.CALC
RETURN

INIT:
    SUM = 0
RETURN

DO.CALC:
    SUM = A + B
RETURN
```

Modern maintainability preference: small dedicated routines with clear inputs/outputs.

---

## 9 — CALL and Parameter Passing

`CALL` executes another routine and can modify passed variables.

```basic
CALL DEMO.HELLO("Arsalan", MSG)
PRINT MSG
```

By-reference style effects are common in these ecosystems. Treat every passed variable as mutable unless your standard says otherwise.

```basic
SUBROUTINE ADD.FEE(AMOUNT, FEE)
    FEE = AMOUNT * 0.02
    AMOUNT = AMOUNT + FEE
RETURN
```

Caller-side:

```basic
AMT = 100
FEE = 0
CALL ADD.FEE(AMT, FEE)
* AMT and FEE may both now be changed
```

---

## 10 — Strings and Text Functions

### LEN

```basic
NAME = "TEMENOS"
L = LEN(NAME)   ; * 7
```

### TRIM

```basic
RAW = "  ABC  "
CLEAN = TRIM(RAW) ; * "ABC"
```

### INDEX

```basic
POS = INDEX("ACCOUNT-USD", "-", 1) ; * position of '-'
```

### CHANGE

```basic
OUT = CHANGE("A-B-C", "-", "/") ; * A/B/C
```

### FIELD

```basic
REF = "FT/2026/0001"
PART = FIELD(REF, "/", 2) ; * 2026
```

### SUBSTRINGS

```basic
S = "ABCDEFG"
SUB = S[2,3] ; * "BCD" in many MV BASIC dialect patterns
```

Always verify exact substring syntax variant in your bank runtime standards.

---

## 11 — Numeric Functions and Validation

### NUM

```basic
IF NUM(INPUT.AMT) THEN
    VALID = 1
END ELSE
    VALID = 0
END
```

### INT and MOD

```basic
X = 17
Q = INT(X / 5) ; * 3
R = MOD(X, 5)  ; * 2
```

Use explicit numeric checks before arithmetic on user-entered values.

---

## 12 — Dates, Times, and Conversion (`ICONV`, `OCONV`)

### DATE and TIME

```basic
TODAY.INT = DATE()
NOW.TIME = TIME()
```

### ICONV (input conversion)

Convert human text to internal representation.

```basic
INT.DATE = ICONV("20260115", "D")
```

### OCONV (output conversion)

Convert internal values to display format.

```basic
DISPLAY.DATE = OCONV(DATE(), "D4/")
DISPLAY.AMT  = OCONV(12345.6, "MD2")
```

Why critical:

- conversion mistakes directly affect financial correctness and user trust.

---

## 13 — Dynamic Arrays and MultiValue Manipulation

- Cross-reference: For full data-shape fundamentals, see [Chapter 3, Section 3 — Record Anatomy](chapter-03-data-model-multivalue-and-jbase.md#3--record-anatomy).

This is the most important technical section for T24 work.

### Core concept

A record can contain nested values. Access typically uses positional extraction/insertion patterns.

### EXTRACT

```basic
PHONE1 = EXTRACT(CUST.REC, 10, 1, 0)
```

### INSERT

```basic
INSERT "03001234567" BEFORE CUST.REC<10,3>
```

### REMOVE

```basic
REMOVE CUST.REC<10,2>
```

### DCOUNT

```basic
PHONE.COUNT = DCOUNT(CUST.REC<10>, @VM)
```

### LOCATE

```basic
LOCATE "MOBILE" IN CUST.REC<11> SETTING POS THEN
    FOUND = 1
END ELSE
    FOUND = 0
END
```

### Associated values (critical)

If field 10 stores phone and field 11 stores phone type, position must match.

```basic
* phone #3 must align with type #3
CUST.REC<10,3> = "03001112222"
CUST.REC<11,3> = "MOBILE"
```

Misalignment creates silent business data corruption.

---

## 14 — File Handling and Record IO

### OPEN/OPF style

```basic
CALL OPF("F.CUSTOMER", F.CUSTOMER)
```

### READ

```basic
READ CUST.REC FROM F.CUSTOMER, CUST.ID ELSE
    ERR = "Customer not found"
END
```

### READV

Read specific field value directly.

```basic
READV CUST.NAME FROM F.CUSTOMER, CUST.ID, 1 ELSE
    ERR = "Cannot read customer name"
END
```

### WRITE

```basic
WRITE CUST.REC ON F.CUSTOMER, CUST.ID
```

### WRITEV

```basic
WRITEV NEW.NAME ON F.CUSTOMER, CUST.ID, 1
```

### DELETE

```basic
* Use extreme caution in banking systems
DELETE F.CUSTOMER, CUST.ID
```

Banking note: business correction usually uses reversal/correction entries, not destructive delete.

---

## 15 — Selection Processing

### SELECT

```basic
SELECT F.ACCOUNT WITH STATUS = "OPEN"
LOOP
    READNEXT ACC.ID ELSE EXIT
    * process account
REPEAT
```

### SELECTV (pattern use varies by environment)

Used for value-based select behavior in some dialect patterns.

### CLEARSELECT

```basic
CLEARSELECT
```

Use after heavy select flows to avoid list contamination in long-running routines.

---

## 16 — Matrix Operations

`MATREAD`/`MATWRITE` are useful for structured array operations and can reduce repetitive field-level operations.

```basic
DIM ARR(100)
MATREAD ARR FROM F.PARAM, "FT.PARAM" ELSE
    ERR = "Cannot read param"
END

MATWRITE ARR ON F.PARAM, "FT.PARAM"
```

Use when your team standards and data model make matrix operations clearer/performance-safe.

---

## 17 — Locking and Concurrency (`READU`, `WRITEU`)

- Cross-reference: For production incident implications of lock/contention, see [Chapter 8, Section 7 — Incident Response and Triage](chapter-08-tafj-runtime-deployment-and-ops.md#7--incident-response-and-triage).

### READU

Use for update scenarios to lock record.

```basic
READU CUST.REC FROM F.CUSTOMER, CUST.ID ELSE
    ERR = "Record locked or not found"
END
```

### WRITEU

```basic
WRITEU CUST.REC ON F.CUSTOMER, CUST.ID
```

### Why it matters

Without proper lock strategy, two concurrent edits can overwrite each other or create inconsistent states.

Locking best practice:

- lock late,
- update quickly,
- release promptly,
- avoid expensive external calls while lock is held.

---

## 18 — Error Handling and `E` Array Patterns

Many T24 styles use shared arrays/status variables rather than exceptions.

Pattern:

```basic
SUBROUTINE VALIDATE.AMOUNT(AMT, E)
    E = ""
    IF NOT(NUM(AMT)) THEN
        E = "AMOUNT_NOT_NUMERIC"
        RETURN
    END
    IF AMT LE 0 THEN
        E = "AMOUNT_MUST_BE_POSITIVE"
        RETURN
    END
RETURN
```

Caller:

```basic
CALL VALIDATE.AMOUNT(INPUT.AMT, E)
IF E # "" THEN
    ERR.MSG = E
    RETURN
END
```

Rules:

- always initialize error container,
- set deterministic codes/messages,
- handle error immediately at caller boundary.

---

## 19 — Common T24-Style API Patterns

Depending on landscape standards, wrappers may be preferred:

```basic
CALL F.READ("F.CUSTOMER", ID, REC, F.CUSTOMER, ERR)
CALL F.WRITE("F.CUSTOMER", ID, REC)
CALL EB.READWRITE.Record(...)
```

Use your bank’s approved wrappers to ensure consistent behavior, logging, and supportability.

---

## 20 — Performance Tuning for InfoBasic

### High-impact rules

- do not `OPEN` repeatedly inside loops,
- avoid unindexed broad `SELECT` patterns,
- reduce repeated conversions in hot paths,
- process only needed fields/data.

### Example anti-pattern

```basic
LOOP
    READNEXT ID ELSE EXIT
    CALL OPF("F.CUSTOMER", F.CUSTOMER) ; * bad: opening every iteration
    READ REC FROM F.CUSTOMER, ID ELSE CONTINUE
REPEAT
```

### Improved pattern

```basic
CALL OPF("F.CUSTOMER", F.CUSTOMER)
LOOP
    READNEXT ID ELSE EXIT
    READ REC FROM F.CUSTOMER, ID ELSE CONTINUE
REPEAT
```

---

## 21 — Debugging Workflow and Safe Diagnostics

When something breaks:

1. Confirm input and company context.
2. Confirm record lifecycle location (main vs pending states as applicable).
3. Inspect conversion paths.
4. Inspect dynamic array positions.
5. Check lock conflicts.
6. Check select/index behavior for performance issues.

Debug output guidelines:

- use controlled logging,
- avoid exposing sensitive customer data in logs,
- clean up verbose debug before production deployment.

---

## 22 — Secure and Upgrade-Safe Coding Practices

Do:

- prefer supported extension points,
- isolate custom logic,
- document assumptions and field positions,
- encode deterministic behavior.

Do not:

- hardcode environment-sensitive constants when `LOCAL.REF`/params exist,
- bypass lifecycle/authorization controls,
- modify baseline core code casually.

---

## 23 — Full Mini-Project Examples

### Project A: Customer phone update routine

Requirements:

- add phone + type,
- preserve association,
- validate numeric format,
- return clear error codes.

```basic
SUBROUTINE CUST.ADD.PHONE(CUST.REC, PHONE, PTYPE, E)
    E = ""

    IF PHONE = "" OR NOT(NUM(PHONE)) THEN
        E = "INVALID_PHONE"
        RETURN
    END

    IF PTYPE = "" THEN
        E = "INVALID_PHONE_TYPE"
        RETURN
    END

    NEXT.POS = DCOUNT(CUST.REC<10>, @VM) + 1
    CUST.REC<10, NEXT.POS> = PHONE
    CUST.REC<11, NEXT.POS> = PTYPE
RETURN
```

### Project B: Safe transfer validator

```basic
SUBROUTINE FT.VALIDATE(DEBIT.ACCT, CREDIT.ACCT, AMT, E)
    E = ""

    IF DEBIT.ACCT = "" OR CREDIT.ACCT = "" THEN
        E = "ACCOUNT_MISSING"
        RETURN
    END

    IF DEBIT.ACCT = CREDIT.ACCT THEN
        E = "SAME_ACCOUNT_NOT_ALLOWED"
        RETURN
    END

    IF NOT(NUM(AMT)) OR AMT LE 0 THEN
        E = "INVALID_AMOUNT"
        RETURN
    END
RETURN
```

### Project C: Select and summarize open accounts

```basic
SUBROUTINE ACC.COUNT.OPEN(TOTAL.OPEN)
    TOTAL.OPEN = 0

    CALL OPF("F.ACCOUNT", F.ACCOUNT)
    SELECT F.ACCOUNT WITH STATUS = "OPEN"

    LOOP
        READNEXT ACC.ID ELSE EXIT
        TOTAL.OPEN = TOTAL.OPEN + 1
    REPEAT

    CLEARSELECT
RETURN
```

---

## 24 — Beginner Mistakes and Fixes

Mistake: confusing display and internal formats.
Fix: always use `ICONV/OCONV` correctly.

Mistake: updating one associated multi-value field and forgetting sibling field.
Fix: update all associated positions atomically.

Mistake: using `READ` when update lock required.
Fix: use lock-aware read for edit flows.

Mistake: broad select in batch without index awareness.
Fix: redesign select criteria and verify index strategy.

Mistake: silent error handling.
Fix: deterministic `E` codes and immediate caller handling.

---

## 25 — Advanced Drills and Interview-Style Questions

1. Explain `READ` vs `READU` and an actual race condition scenario.
2. Show how you would prevent duplicate business processing on retry.
3. Design a routine that updates a multi-valued field and remains rollback-safe.
4. Explain why conversion correctness can affect reconciliation.
5. Refactor a slow select loop into a performance-safe pattern.

Practice challenge:

- Build a mini routine library with: validation, conversion, MV update helper, and standardized error handling.

---

## 26 — Senior Engineer Checklist

You are ready for strong delivery when you can:

- read unknown InfoBasic code and explain it quickly,
- write clean routines with conversion + lock safety,
- manipulate MV data without alignment bugs,
- design deterministic error propagation,
- identify and fix major performance anti-patterns,
- keep customizations upgrade-safe and support-friendly.

You absolutely can become excellent at this. The key is repetition with real patterns, and this chapter should now give you that foundation.


---

## Chapter 4 Step-by-Step Execution Plan

1. Week 1: syntax, IF/loops, variables.
2. Week 2: strings, ICONV/OCONV, date/number handling.
3. Week 3: dynamic arrays + file read/write patterns.
4. Week 4: locks (`READU`), error propagation, wrappers.
5. Week 5: performance tuning and refactoring drills.
6. Week 6: mini-projects and code review simulations.

## Mermaid Diagrams

### Beginner: Routine Execution

```mermaid
flowchart LR
A[Input Params] --> B[Validate]
B --> C[Process]
C --> D[Set Error/Success]
D --> E[Return]
```

### Advanced: Safe Update with Lock

```mermaid
flowchart TD
A[Receive Update Request] --> B[READU Lock]
B --> C{Record Found?}
C -- No --> D[Return Error]
C -- Yes --> E[Validate + Convert]
E --> F[Write/WriteU]
F --> G[Release Lock]
G --> H[Return Success]
```

## Easy Example

If amount is not numeric, return error before doing any processing.

## Complex Example

A high-volume COB routine doing `OPEN` and `OCONV` inside each loop iteration is refactored to single `OPEN`, cached conversions, and index-friendly select. Runtime drops from 90 minutes to 11 minutes.

---

## Section Quiz — InfoBasic

1. When to use `READU` instead of `READ`?
2. Why are `ICONV/OCONV` critical in banking code?
3. What is the biggest risk in associated multi-value updates?
4. Why avoid `OPEN` inside loops?
5. What is the role of deterministic error codes in routines?

### Answer Key

1. When update concurrency requires record locking.
2. They ensure correct storage/display conversions and avoid data errors.
3. Positional misalignment causing semantic corruption.
4. Repeated file opens increase IO overhead and slow runtime.
5. Predictable control flow and reliable caller handling.

---

## Cross-Chapter References

- [Chapter 03](chapter-03-data-model-multivalue-and-jbase.md) for record structure fundamentals required for correct coding.
- [Chapter 05](chapter-05-ofs-and-integration.md) for integration-triggered routine behavior and validation paths.
- [Chapter 10](chapter-10-events-hooks-and-integration-patterns.md) for hook-based extension strategies and safe side effects.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
