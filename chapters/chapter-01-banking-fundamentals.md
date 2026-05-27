# Chapter 1 — Banking Fundamentals


## Learning Objectives

- Explain banking transaction lifecycle and control semantics in plain language.
- Distinguish ledger vs available balance and posting vs settlement timing.
- Apply auditability, authorization, and reconciliation reasoning to scenarios.

## Key Terms

customer, account, ledger, double-entry, maker-checker, COB, settlement, SWIFT

This is a standalone Chapter 1 guide designed for both beginners and advanced learners. It covers core banking concepts, practical transaction flows, controls, and operational realities you must understand before moving deeper into T24.

---

## Quick Overview

- **Customer**: A person or legal entity served by the bank.
- **Account**: The balance-holding relationship between customer and bank.
- **Ledger / GL**: The accounting system of record.
- **Transaction**: A money movement or balance-changing event.
- **Debit/Credit**: Accounting directions used in double-entry posting.
- **Channel**: Where requests originate (branch, mobile, web, ATM, API).

---

## Table of Contents

1. Why Banking Systems Are Different
2. Core Entities and Relationships
3. Account Types and Balance Types
4. Double-Entry Accounting (with practical sign logic)
5. End-to-End Banking Flows
6. Clearing, Settlement, and Payment Rails
7. Value Date, Booking Date, and Interest Effects
8. Controls and Compliance (KYC, AML, Sanctions, Maker-Checker)
9. Operations: EOD, COB, SOD, and Batch
10. Reliability Patterns (idempotency, reversals, audit)
11. Worked Numerical Examples
12. Offline Ledger Sandbox (Pseudocode)
13. Exercises (with answers)
14. Glossary and Quick Checklist

---

## 1 — Why Banking Systems Are Different

Banking software is built around legal obligations, financial correctness, auditability, and regulatory compliance.

- Money must never be lost, duplicated, or silently altered.
- Every posting must be traceable: who initiated it, who approved it, what system processed it, and when.
- Many actions are stateful and controlled (input, authorize, settle, reverse).
- A visible customer balance update is not always the same as final interbank settlement.

Engineering mindset: design transaction lifecycles, not only API request/response flows.

---

## 2 — Core Entities and Relationships

- **Customer**: Individual or corporate entity; includes KYC details, legal identity, and risk profile.
- **Account**: Product container (current/savings/loan/etc.) in a specific currency.
- **Ledger (GL)**: Internal bank accounting book; balances grouped by assets, liabilities, income, expense, equity.
- **Transaction**: A business event that results in one or more accounting entries.
- **Entry (Leg)**: A single debit or credit inside a transaction.
- **Channel**: Branch/teller, ATM, mobile app, internet banking, partner API.

Relationship view:

Customer -> Account(s) -> Transaction(s) -> Accounting entries -> GL impact

---

## 3 — Account Types and Balance Types

### Common product/account families

- **CASA**: Current account and savings account products.
- **Fixed Deposit / Term Deposit**: Funds locked for a term; interest and maturity rules apply.
- **Loans/Overdrafts**: Customer liability products; repayment schedules and accrual logic matter.
- **Internal GL accounts**: Bank-owned accounts such as cash vault, suspense, clearing, fee income.

### Balance types

- **Ledger (Book/Working) Balance**: Balance based on posted accounting entries.
- **Available Balance**: Ledger balance adjusted for holds, card pre-auths, and pending constraints.

Important: two customers with equal ledger balance can have different available balance due to holds and pending limits.

---

## 4 — Double-Entry Accounting (Practical)

Every financial transaction must balance. Total debits must equal total credits.

Conceptually:

- Asset increase -> Debit
- Asset decrease -> Credit
- Liability increase -> Credit
- Liability decrease -> Debit

Why engineers care:

- Internal transfer must always produce two legs.
- If one leg posts and the other fails, the system must rollback or create controlled compensation.
- Reconciliation and audit rely on this invariant.

Quick sign-convention note:

- Different systems store signs differently for customer balances.
- One system may store customer credits as positive, another as negative.
- Do not hardcode assumptions from one platform into another; keep posting logic tied to account type rules.

Failure scenario to understand:

- If network timeout happens after your app sends a transfer request, retrying blindly can duplicate postings.
- Double-entry keeps each posted transaction balanced, but idempotency is what prevents the same transaction being posted twice.

---

## 5 — End-to-End Banking Flows

### Flow A: Branch cash deposit

1. Teller receives cash.
2. System validates account status and limits.
3. Posting occurs: cash GL and customer account updated with balanced legs.
4. Receipt/journal/audit trail generated.

### Flow B: Internal transfer (same bank)

1. Customer initiates transfer (channel request).
2. System checks available balance, blocks, and product rules.
3. Atomic posting: debit source account + credit destination account.
4. Both balances update together or not at all.

### Flow C: External transfer (other bank)

1. Debit customer account.
2. Credit clearing/suspense/interbank position.
3. Send message over payment rail (SWIFT/ACH/SEPA/etc.).
4. Settlement completion updates nostro/vostro and final statuses.

### Flow D: Card pre-authorization

1. Authorization hold placed.
2. Available balance reduces; ledger may remain unchanged.
3. Final capture posts ledger entry; unused hold expires or is released.

---

## 6 — Clearing, Settlement, and Payment Rails

- **Clearing**: Exchange and matching of payment instructions.
- **Settlement**: Final movement of funds between institutions.
- **Reconciliation**: Matching internal records against external statements/files.

Common rails/standards:

- **SWIFT** messaging, **BIC** identifiers, **IBAN** account standard.
- Domestic/regional rails such as **ACH**, **SEPA**, **CHAPS**, **Faster Payments**.

Practical truth: "payment sent" and "payment settled" are different lifecycle states.

Typical external-payment states:

1. Accepted by channel
2. Validated by core
3. Dispatched to scheme/network
4. Cleared (instruction matched)
5. Settled (funds moved between institutions)
6. Reconciled (internal and external records match)

Why this matters for support teams:

- A customer complaint often happens between steps 3-5.
- Operational teams must know the exact state before deciding refund, reversal, or wait.

---

## 7 — Value Date, Booking Date, and Interest Effects

- **Transaction/Booking Date**: When the entry is recorded in the system.
- **Value Date**: When funds are considered effective for interest/settlement logic.

Why it matters:

- Interest accrual may use value date rather than booking date.
- Back-valued or future-valued postings affect accounting and customer outcomes differently.

Simple example:

- A posting is booked on January 10 but value-dated January 8.
- Statement may show posting on January 10.
- Interest logic may still treat funds as effective from January 8.

Advanced caution:

- Incorrect value-date handling creates customer disputes, mispriced interest, and reconciliation breaks.

---

## 8 — Controls and Compliance

### KYC and AML

- **KYC**: Verify identity and profile customer risk before/while providing services.
- **AML**: Detect and report suspicious activity patterns and threshold breaches.
- **Sanctions screening**: Check parties against restricted/blocked lists.

How they differ in practice:

- KYC answers: "Who is this customer and should we onboard them?"
- AML answers: "Does this transaction behavior look suspicious over time?"
- Sanctions answers: "Is this person/entity prohibited regardless of transaction behavior?"

### Authorization controls

- **Maker-checker (4-eyes)**: one user enters, another approves.
- Reduces fraud and operational error risk for sensitive transactions.

### Audit and retention

- Maintain immutable timestamps, actor IDs, source-channel IDs, and reason codes.
- Regulatory reporting and evidence retrieval depend on complete audit data.

---

## 9 — Operations: EOD, COB, SOD, and Batch

- **EOD/COB (End/Close of Business)**: Nightly critical processing window.
- **SOD (Start of Day)**: Business date opening and readiness routines.
- **Batch jobs**: Interest accrual, fee postings, standing instructions, reconciliations, report extracts.

Operational insight:

- Some effects are immediate online; others finalize only during COB.
- Failed or delayed COB has direct business and customer impact next morning.

What can go wrong if COB is late:

- Interest/fee postings may be incomplete.
- Start-of-day limits and positions may be wrong.
- Branch/channel opening can be delayed due to unresolved overnight states.

---

## 10 — Reliability Patterns

### Idempotency

Retries must not create duplicate financial postings. Use unique transaction references and dedupe checks.

Minimal idempotency pattern:

1. Client sends unique transaction reference.
2. Server checks if reference already processed.
3. If yes, return previous result safely.
4. If no, process once and persist reference/result atomically.

### Reversals and corrections

Avoid destructive deletes. Use reversal/correction entries to preserve audit trail and accounting history.

Correction principle:

- Original wrong entry remains in history.
- New entry reverses or adjusts it.
- Final net position becomes correct while preserving full timeline.

### STP vs manual intervention

- **STP**: Straight-through automated processing with no human step.
- Systems should support clean fallback to manual review when risk or exceptions appear.

---

## 11 — Worked Numerical Examples

### Example 1: Deposit then internal transfer

Initial balances:

- Alice: 500
- Bob: 300

Step A: Alice deposits 200.

- Ledger impact balances with two legs.
- Alice becomes 700.

Step B: Alice transfers 150 to Bob.

- Alice becomes 550.
- Bob becomes 450.

Net effect:

- Deposit increased total customer balances by 200.
- Internal transfer changed distribution only; total remained same after transfer leg pair.

### Example 2: External payment of 50

- Customer account debited 50.
- Interbank clearing/pending credited 50.
- After settlement confirmation, clearing position resolves against nostro/vostro movement.

---

## 12 — Offline Ledger Sandbox (Pseudocode)

```python
class Ledger:
    def __init__(self):
        self.accounts = {}
        self.journal = []

    def create_account(self, account_id, balance=0):
        self.accounts[account_id] = balance

    def post_transaction(self, entries, tx_ref, description=""):
        # entries: list[(account_id, amount)]
        # chosen convention: signed amounts must sum to zero
        if sum(amount for _, amount in entries) != 0:
            raise ValueError("Unbalanced transaction")

        for account_id, amount in entries:
            self.accounts[account_id] = self.accounts.get(account_id, 0) + amount

        self.journal.append({
            "tx_ref": tx_ref,
            "entries": entries,
            "description": description,
        })

ledger = Ledger()
ledger.create_account("cash_vault", 10000)
ledger.create_account("alice", 500)
ledger.create_account("bob", 300)

# deposit example
ledger.post_transaction(
    entries=[("cash_vault", 200), ("alice", -200)],
    tx_ref="TXN001",
    description="Alice cash deposit"
)

# internal transfer example
ledger.post_transaction(
    entries=[("alice", 150), ("bob", -150)],
    tx_ref="TXN002",
    description="Alice to Bob"
)
```

Production note: real systems add locks, authorization states, durable commits, retry/idempotency controls, and reconciliation hooks.

---

## 13 — Exercises (with Answers)

1. A customer has ledger balance 1000 and a card hold of 250. What is available balance?
Answer: 750 (ignoring other pending effects).

2. A transfer debited sender but failed before crediting receiver. What must happen?
Answer: atomic rollback or controlled compensating reversal so books remain balanced.

3. Why avoid deleting erroneous financial records?
Answer: deletes break auditability and historical traceability; use reversing/correcting entries.

4. A payment appears complete to user but not yet settled between banks. Why?
Answer: customer posting lifecycle and interbank settlement lifecycle are separate stages.

5. Why can value date differ from booking date impact?
Answer: interest and certain contractual effects may use value date, not just posting timestamp.

---

## 14 — Glossary and Quick Checklist

### Glossary

- **COB/EOD**: End-of-day close processing.
- **SOD**: Start-of-day opening processing.
- **GL**: General Ledger.
- **Nostro/Vostro**: Interbank account perspectives.
- **SWIFT/BIC/IBAN**: Common cross-border payment standards/identifiers.
- **ACH/SEPA/CHAPS/Faster Payments**: Payment schemes/rails.
- **Maker-checker**: dual-control authorization model.
- **STP**: straight-through automated processing.
- **Accrual**: recognize income/expense as earned/incurred over time.
- **Amortisation**: spread cost or principal effect across periods.
- **Netting**: combine multiple obligations into one net payable/receivable.
- **Liquidity**: ability to meet payment obligations when due.
- **Counterparty**: the other institution or customer in a financial contract.
- **Value date**: effective date for interest/settlement economics.
- **Available balance**: spendable balance after holds/constraints.

### Quick checklist

- Transaction legs are balanced.
- Available vs ledger balance logic is explicit.
- Holds/pre-auth behavior is implemented.
- Idempotency key exists for retries.
- Audit trail captures actor, time, source, reason, reference.
- Reversal/correction path exists.
- COB dependencies and date roll behavior are understood.

---

## Chapter 1 Step-by-Step Execution Plan

1. Learn core terms: customer, account, ledger, transaction.
2. Learn debit/credit with 5 numerical examples.
3. Practice available vs ledger balance with hold scenarios.
4. Practice internal vs external transfer lifecycles.
5. Learn KYC/AML/sanctions and maker-checker controls.
6. Learn COB/EOD/SOD impact on posting and reporting.
7. Solve exercises, then explain each concept in plain language.

## Mermaid Diagrams

### Beginner Flow: Internal Transfer

```mermaid
flowchart LR
A[Customer Request] --> B[Balance Check]
B --> C[Debit Source Account]
C --> D[Credit Destination Account]
D --> E[Audit Log + Receipt]
```

### Advanced Flow: External Transfer with Settlement

```mermaid
flowchart TD
A[Channel Request] --> B[Validation + Limits + Sanctions]
B --> C[Debit Customer]
C --> D[Credit Clearing/Nostro Pending]
D --> E[Send SWIFT/ACH Message]
E --> F[Clearing Confirmed]
F --> G[Settlement Complete]
G --> H[Reconciliation + Final Status]
```

## Easy Example (Layman)

If your account has 1000 and card hold is 200, you can only spend 800 even though ledger still shows 1000.

## Complex Example (Senior)

A customer payment is booked at 11:58 PM, value-dated prior business day due to cut-off exception. Interest accrual uses value date, customer statement uses booking date, and reconciliation references settlement date. A robust implementation stores all three timestamps and prevents reporting mismatch.

---

## Section Quiz — Banking Fundamentals

1. Customer vs account difference?
2. Why double-entry is non-negotiable?
3. Available vs ledger balance difference?
4. Why maker-checker exists?
5. Why settlement can differ from customer-visible posting time?

### Answer Key

1. Customer is legal entity; account is balance-holding product record.
2. Prevents money creation/loss and preserves accounting integrity.
3. Ledger is posted book value; available adjusts for holds/constraints.
4. Fraud/error control through dual authorization.
5. Interbank clearing/settlement lifecycle can complete later.

---

## Chapter Summary

- This chapter establishes core concepts and applied patterns for its domain.
- Use its exercises, quizzes, and cross-chapter links to reinforce operational understanding.
- Progress is measured by your ability to explain, implement, and troubleshoot safely.
