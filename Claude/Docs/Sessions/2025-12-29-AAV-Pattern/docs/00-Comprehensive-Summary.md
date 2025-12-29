# Comprehensive Summary: AAV Pattern Walkthrough

## Session Overview

This document synthesizes everything covered in the AAV Pattern interactive walkthrough, providing a complete reference for the Arranger-Actor-Validator testing pattern.

---

## What is the AAV Pattern?

**AAV (Arranger-Actor-Validator)** is a testing pattern designed for asynchronous API testing where traditional synchronous patterns fail. It solves the fundamental problem of testing operations that don't return results immediately but instead complete via callbacks or events.

### The Core Problem

Traditional testing (AAA - Arrange-Act-Assert) assumes:
```csharp
var result = service.DoSomething();  // Returns immediately
Assert.AreEqual(expected, result);    // Check return value
```

But async APIs work differently:
```csharp
service.DoSomething(onComplete);  // Returns immediately, result comes later
// ... time passes ...
// onComplete fires with result
```

The gap between action and result creates race conditions and flaky tests.

---

## The Three Phases

### 1. Arranger (Capture Before State)
```csharp
// Store current state BEFORE the action
_storage.CaptureBalance(currency, out int before);
context.Data["before"] = before;
```

### 2. Actor (Execute the Action)
```csharp
// Trigger the async operation
_service.Consume(amount, onSuccess, onError);
```

### 3. Validator (Compare After State)
```csharp
// After waiting for callback, compare states
int after = _storage.GetBalance(currency);
int delta = after - before;
checks.Add(new DeltaCheck("Balance", before, after, expectedDelta));
```

---

## AAV vs AAA Comparison

| Aspect | AAA | AAV |
|--------|-----|-----|
| **Stands For** | Arrange-Act-Assert | Arranger-Actor-Validator |
| **Timing** | Synchronous | Asynchronous |
| **Validation** | Return values | State deltas |
| **State Capture** | Not needed | Essential |
| **Use Case** | Unit tests | Integration/API tests |

### Code Comparison

```csharp
// AAA (synchronous)
var result = service.Consume(Credits, 10);
Assert.AreEqual(14990, result);

// AAV (async-safe)
_storage.CaptureBalance(Credits, before);  // Arranger
_service.Consume(onSuccess, onError);       // Actor
checks.Add(DeltaCheck(before, after, -10)); // Validator
```

---

## Phase Ownership

```
+------------------+     +------------------+     +------------------+
|    TestRunner    |     |  Handler.Execute |     | Handler.Validate |
|------------------|     |------------------|     |------------------|
|   Orchestrator   |     | Arranger + Actor |     |    Validator     |
+------------------+     +------------------+     +------------------+
```

### Responsibilities:

**TestRunner (Orchestrator)**
- Creates ActionContext
- Routes to correct handler
- Waits for async completion
- Collects and reports results

**Handler.Execute() (Arranger + Actor)**
- Parses test parameters
- Captures "before" state
- Executes the service call
- Wires callbacks to context

**Handler.Validate() (Validator)**
- Retrieves "before" from context
- Queries "after" from storage
- Calculates deltas
- Builds ValidationCheck objects

---

## ActionContext: The Bridge

ActionContext is the DTO that carries data across phases:

```csharp
public class ActionContext
{
    // Set by TestRunner
    public string TestID { get; set; }
    public string Action { get; set; }
    public string ExpectedEvent { get; set; }
    public Dictionary<string, object> Parameters { get; set; }

    // Set by Execute()
    public bool EventReceived { get; set; }
    public Dictionary<string, object> EventData { get; set; }
    public Dictionary<string, object> Data { get; set; }  // Custom storage
}
```

### Lifecycle:
1. **TestRunner creates** - Initializes with test definition
2. **Execute() updates** - Stores before state, wires callbacks
3. **Validate() reads** - Uses stored data for comparisons

---

## ValidationCheck Types

| Check Type | Purpose | Example |
|------------|---------|---------|
| **DeltaCheck** | Verify state change | Balance decreased by 10 |
| **ValueCheck** | Verify specific value | Balance equals 14990 |
| **BoolCheck** | Verify true/false | Operation succeeded |
| **EventCheck** | Verify event received | ConsumeSuccess fired |
| **NoEventCheck** | Verify no event | No error event |
| **UnchangedCheck** | Verify no change | Inventory unchanged |
| **ContainsCheck** | Verify collection item | Item in inventory |

---

## Key Concepts

### Delta Checking
Instead of checking absolute values, check relative changes:
```
Expected Change = After State - Before State
```

This makes tests resilient to concurrent operations and independent of initial state.

### Storage Pattern
The Storage component enables delta checking by:
1. Capturing state before action
2. Persisting across async gaps
3. Providing reliable after-state retrieval

### Async Gap
The time between Actor (action) and Validator (checking) where:
- TestRunner waits for callback/event
- Other operations might occur
- Delta checking handles this gracefully

---

## Complete Flow Example

```csharp
// 1. TestRunner creates context
var context = new ActionContext
{
    TestID = "TEST_001",
    Action = "Consume",
    ExpectedEvent = "ConsumeSuccess",
    Parameters = { {"currency", Credits}, {"amount", 10} }
};

// 2. Execute() - ARRANGER + ACTOR
handler.Execute(context);
// Inside Execute():
//   - Captures before balance (15000)
//   - Stores in context.Data["before"]
//   - Calls _service.Consume()
//   - Wires callback to set EventReceived

// 3. TestRunner waits for event
WaitForEvent(context);  // Blocks until EventReceived = true

// 4. Validate() - VALIDATOR
var checks = handler.Validate(context);
// Inside Validate():
//   - Gets before (15000) from context
//   - Gets after (14990) from storage
//   - Creates DeltaCheck(before, after, -10)
//   - Returns list of checks

// 5. TestRunner evaluates checks
foreach (var check in checks)
{
    if (!check.Passed)
        ReportFailure(check);
}
```

---

## Why AAV Works

1. **Clear Phase Separation** - Each phase has one job
2. **State Capture** - Before state preserved across async gap
3. **Delta Validation** - Immune to race conditions
4. **Handler Expertise** - Each handler knows its domain
5. **Centralized Orchestration** - TestRunner manages flow consistently

---

## Quick Reference

| Term | Definition |
|------|------------|
| **Arranger** | Captures before state, prepares test |
| **Actor** | Executes the action being tested |
| **Validator** | Compares states, builds checks |
| **ActionContext** | DTO bridging all phases |
| **Storage** | Persists state for delta checking |
| **ValidationCheck** | Pass/fail determination object |
| **Delta** | Difference between after and before |

---

## Files in This Session

| File | Purpose |
|------|---------|
| [01-AAV-Pattern-Overview.md](01-AAV-Pattern-Overview.md) | High-level pattern explanation |
| [02-AAV-vs-AAA.md](02-AAV-vs-AAA.md) | Comparison with traditional testing |
| [03-Phase-Ownership.md](03-Phase-Ownership.md) | Who handles each phase |
| [04-ActionContext.md](04-ActionContext.md) | DTO reference guide |

---

*This summary synthesizes all content from the AAV Pattern walkthrough session.*
