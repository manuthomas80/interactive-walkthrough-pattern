# AAV vs AAA: Pattern Comparison

## Overview

| Pattern | Full Name | Best For |
|---------|-----------|----------|
| **AAA** | Arrange-Act-Assert | Synchronous code, return values |
| **AAV** | Arranger-Actor-Validator | Asynchronous code, callbacks/events |

---

## AAA (Arrange-Act-Assert)

The traditional unit testing pattern:

```csharp
// ARRANGE: Setup test data
var service = new BalanceService();
service.SetBalance(Credits, 15000);

// ACT: Execute the operation
var result = service.Consume(Credits, 10);

// ASSERT: Check the return value
Assert.AreEqual(14990, result);
```

### Characteristics:
- **Synchronous**: `Consume()` returns the result directly
- **Return-based**: You check what the method returns
- **Immediate**: No waiting, no callbacks
- **Simple**: Works great for pure functions

---

## AAV (Arranger-Actor-Validator)

The async-aware testing pattern:

```csharp
// ARRANGER: Capture before state
_storage.CaptureBalance(Credits, out int beforeBalance);

// ACTOR: Trigger async operation (returns immediately)
_service.Consume(amount, onSuccess: () => {}, onError: () => {});

// [TestRunner waits for callback/event]

// VALIDATOR: Compare states after completion
_storage.GetBalance(Credits, out int afterBalance);
int delta = afterBalance - beforeBalance;
checks.Add(new DeltaCheck("Balance", delta, expectedDelta: -10));
```

### Characteristics:
- **Asynchronous**: Operation completes via callback/event
- **Delta-based**: Compare before/after, not return values
- **Storage-backed**: State captured in persistent storage
- **Resilient**: Handles race conditions gracefully

---

## Side-by-Side Code Comparison

### Scenario: Consume 10 credits from a 15,000 balance

```csharp
// ============================================
// AAA APPROACH (synchronous)
// ============================================

[Test]
public void ConsumeCredits_ReturnsNewBalance()
{
    // Arrange
    var service = new BalanceService();
    service.SetBalance(Credits, 15000);

    // Act
    var result = service.Consume(Credits, 10);

    // Assert
    Assert.AreEqual(14990, result);  // Check return value
}

// ============================================
// AAV APPROACH (asynchronous)
// ============================================

// In Handler.Execute() - ARRANGER + ACTOR phases
public void Execute(ActionContext context)
{
    // ARRANGER: Capture before state
    _storage.CaptureBalance(Credits, out int before);
    context.Data["before"] = before;

    // ACTOR: Trigger async operation
    _service.Consume(10,
        onSuccess: () => context.MarkSuccess(),
        onError: (err) => context.MarkError(err));
}

// In Handler.Validate() - VALIDATOR phase
public List<ValidationCheck> Validate(ActionContext context)
{
    var checks = new List<ValidationCheck>();

    // Get before value from context
    int before = (int)context.Data["before"];

    // Get after value from storage
    _storage.GetBalance(Credits, out int after);

    // Build delta check
    checks.Add(new DeltaCheck(
        name: "Credits Balance",
        before: before,
        after: after,
        expectedDelta: -10
    ));

    return checks;
}
```

---

## Key Differences

| Aspect | AAA | AAV |
|--------|-----|-----|
| **Timing** | Synchronous | Asynchronous |
| **Validation** | Return value | State delta |
| **State** | Not captured | Captured before/after |
| **Waiting** | None needed | TestRunner waits |
| **Complexity** | Simple | More structured |
| **Use Case** | Unit tests | Integration/API tests |

---

## Why AAV Uses Storage

The **Storage** component is what makes AAV work:

1. **Before Capture**: Store state before action
2. **Persistence**: State survives async gaps
3. **After Retrieval**: Get state after completion
4. **Delta Calculation**: Compare reliably

Without Storage, you'd have race conditions:
- Another operation might change the value
- Your "before" value might be stale
- Assertions would be flaky

---

## When to Use Each

### Use AAA When:
- Methods return values directly
- Operations are synchronous
- Testing pure functions
- No external state changes

### Use AAV When:
- Operations use callbacks/events
- Testing async APIs
- State changes externally
- Need delta validation
- Integration testing

---

## Related Documentation

- [AAV Pattern Overview](01-AAV-Pattern-Overview.md)
- [Phase Ownership](03-Phase-Ownership.md)
- [ActionContext Reference](04-ActionContext.md)
