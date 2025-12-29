# Phase Ownership: Who Handles A, A, V?

## Overview

The AAV pattern distributes responsibilities across components:

```
+------------------+     +------------------+     +------------------+
|    TestRunner    |     |  Handler.Execute |     | Handler.Validate |
|------------------|     |------------------|     |------------------|
|   Orchestrator   |     | Arranger + Actor |     |    Validator     |
+------------------+     +------------------+     +------------------+
```

---

## Component Responsibilities

### TestRunner (Orchestrator)

The TestRunner **orchestrates** but doesn't implement any phase:

```csharp
public class TestRunner
{
    public void RunTest(TestCase test)
    {
        // 1. Create context
        var context = new ActionContext(test);

        // 2. Find the right handler
        var handler = GetHandler(test.Action);

        // 3. Call Execute (Arranger + Actor happen here)
        handler.Execute(context);

        // 4. Wait for async completion
        WaitForEvent(context);

        // 5. Call Validate (Validator happens here)
        var checks = handler.Validate(context);

        // 6. Report results
        ReportResults(checks);
    }
}
```

**TestRunner's jobs:**
- Create and manage `ActionContext`
- Route to correct handler
- Wait for async operations
- Collect validation results
- Report pass/fail

---

### Handler.Execute() (Arranger + Actor)

Each handler's `Execute()` method handles two phases:

```csharp
public class ConsumeHandler : IActionHandler
{
    public void Execute(ActionContext context)
    {
        // ========== ARRANGER PHASE ==========
        // Parse test parameters
        var currency = context.GetParam<Currency>("currency");
        var amount = context.GetParam<int>("amount");

        // Capture before state
        _storage.CaptureBalance(currency, out int before);
        context.Data["beforeBalance"] = before;

        // ========== ACTOR PHASE ==========
        // Execute the actual action
        _service.Consume(currency, amount,
            onSuccess: () => {
                context.EventReceived = true;
                context.EventData["success"] = true;
            },
            onError: (err) => {
                context.EventReceived = true;
                context.EventData["error"] = err;
            }
        );
    }
}
```

**Execute()'s jobs:**
- Parse test definition
- Capture all "before" state
- Store captured state in context
- Call the service/API
- Wire up callbacks to context

---

### Handler.Validate() (Validator)

Each handler's `Validate()` method is the Validator:

```csharp
public class ConsumeHandler : IActionHandler
{
    public List<ValidationCheck> Validate(ActionContext context)
    {
        var checks = new List<ValidationCheck>();

        // ========== VALIDATOR PHASE ==========

        // Retrieve before state
        int before = (int)context.Data["beforeBalance"];

        // Get after state
        _storage.GetBalance(currency, out int after);

        // Build validation checks
        checks.Add(new DeltaCheck(
            "Balance",
            before: before,
            after: after,
            expectedDelta: -context.GetParam<int>("amount")
        ));

        // Check event was received
        checks.Add(new EventCheck(
            "ConsumeSuccess",
            received: context.EventReceived,
            expectedEvent: context.ExpectedEvent
        ));

        return checks;
    }
}
```

**Validate()'s jobs:**
- Read "before" state from context
- Query "after" state from storage
- Calculate deltas
- Build ValidationCheck objects
- Return checks (not evaluate them)

---

## Visual Flow

```
TestRunner                    Handler
    |                            |
    |  1. Create ActionContext   |
    |                            |
    |  2. Execute(context) ----->|
    |                            | [ARRANGER: capture state]
    |                            | [ACTOR: call service]
    |<---- returns immediately --|
    |                            |
    |  3. Wait for event...      |
    |     (async gap)            |
    |                            |
    |  4. Validate(context) ---->|
    |                            | [VALIDATOR: compare states]
    |<---- List<ValidationCheck>-|
    |                            |
    |  5. Evaluate & Report      |
    v                            v
```

---

## Why This Distribution?

### TestRunner as Orchestrator
- **Separation of concerns**: Knows flow, not specifics
- **Reusability**: Same runner for all test types
- **Consistency**: Uniform waiting/reporting

### Execute() Has Arranger + Actor
- **Atomic timing**: Capture happens right before action
- **Context access**: Can store state immediately
- **Handler expertise**: Knows what to capture

### Validate() Separate from Execute()
- **Async gap**: Must wait between action and validation
- **Clean separation**: Execute fires, Validate checks
- **Testable**: Can verify validation logic independently

---

## Common Mistakes

| Mistake | Why It's Wrong |
|---------|----------------|
| Validating in Execute() | Async hasn't completed yet |
| Capturing state in Validate() | Too late, state already changed |
| TestRunner doing validation | Doesn't know test specifics |
| Forgetting to wait | Validate runs before callback |

---

## Related Documentation

- [AAV Pattern Overview](01-AAV-Pattern-Overview.md)
- [AAV vs AAA Comparison](02-AAV-vs-AAA.md)
- [ActionContext Reference](04-ActionContext.md)
