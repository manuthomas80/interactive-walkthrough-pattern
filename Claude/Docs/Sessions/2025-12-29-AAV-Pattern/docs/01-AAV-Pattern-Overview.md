# AAV Pattern Overview

## What is AAV?

**AAV** stands for **Arranger-Actor-Validator**, a testing pattern designed specifically for asynchronous API testing where traditional synchronous patterns fail.

---

## The Problem AAV Solves

Traditional testing approaches assume synchronous execution:
1. You call a method
2. It returns immediately
3. You check the result

But with async APIs (callbacks, events, network calls):
- The "result" doesn't come back immediately
- State may change between your action and validation
- Race conditions make tests flaky
- You can't just check a return value

---

## The Three Phases

### 1. Arranger Phase
**Purpose**: Capture the "before" state

- Parse the test definition
- Store current values (balances, inventories, etc.)
- Prepare any test data needed
- Everything that needs to happen BEFORE the action

### 2. Actor Phase
**Purpose**: Execute the action being tested

- Call the actual service/API
- This triggers async operations
- Control returns immediately (action is in-flight)
- The real result comes later via callbacks/events

### 3. Validator Phase
**Purpose**: Compare before/after states

- Wait for the async operation to complete
- Retrieve the "after" state
- Compare with "before" state (delta checking)
- Build ValidationChecks for pass/fail determination

---

## Why "Delta Checking" Matters

The key innovation of AAV is **delta checking**:

```
Expected Change = After State - Before State
```

Instead of checking absolute values ("balance should be 100"), you check relative changes ("balance should decrease by 10").

This makes tests:
- **Resilient** to concurrent operations
- **Independent** of initial state
- **Reliable** in async environments

---

## Quick Example

```csharp
// ARRANGER: Capture before state
int beforeBalance = Storage.GetBalance(currency);

// ACTOR: Trigger async operation
Service.ConsumeCredits(amount, onSuccess, onError);

// VALIDATOR: Compare after waiting
int afterBalance = Storage.GetBalance(currency);
int actualDelta = afterBalance - beforeBalance;
// Check: actualDelta == expectedDelta (-10)
```

---

## Key Benefits

| Benefit | Explanation |
|---------|-------------|
| Async-Safe | Designed for callback/event-driven APIs |
| Race-Resilient | Delta checking handles concurrent changes |
| Clear Separation | Each phase has one job |
| Debuggable | Easy to see what changed and why |

---

## Related Documentation

- [AAV vs AAA Comparison](02-AAV-vs-AAA.md)
- [Phase Ownership](03-Phase-Ownership.md)
- [ActionContext Reference](04-ActionContext.md)
