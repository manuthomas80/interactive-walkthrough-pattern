# ActionContext Reference

## What is ActionContext?

**ActionContext** is the DTO (Data Transfer Object) that bridges all three phases of the AAV pattern. It carries data from TestRunner through Execute() to Validate().

---

## Lifecycle

```
TestRunner              Execute()              Validate()
    |                      |                      |
    | Creates context      |                      |
    |--------------------->|                      |
    |                      | Updates context      |
    |                      |--------------------->|
    |                      |                      | Reads context
    |<--------------------------------------------|
    |    ValidationChecks                         |
```

---

## Core Properties

```csharp
public class ActionContext
{
    // ===== Set by TestRunner =====

    /// <summary>Unique identifier for this test run</summary>
    public string TestID { get; set; }

    /// <summary>The action being tested (e.g., "Consume", "Purchase")</summary>
    public string Action { get; set; }

    /// <summary>The event we expect to receive</summary>
    public string ExpectedEvent { get; set; }

    /// <summary>Parameters from test definition</summary>
    public Dictionary<string, object> Parameters { get; set; }


    // ===== Set by Execute() =====

    /// <summary>Whether any event was received</summary>
    public bool EventReceived { get; set; }

    /// <summary>Data from the received event</summary>
    public Dictionary<string, object> EventData { get; set; }

    /// <summary>Custom data storage for before/after state</summary>
    public Dictionary<string, object> Data { get; set; }


    // ===== Read by Validate() =====
    // (All properties above are readable)
}
```

---

## Property Details

### TestID
```csharp
context.TestID = "TEST_001_ConsumeCredits";
```
- Unique identifier for the test
- Used in logging and reporting
- Set by TestRunner

### Action
```csharp
context.Action = "Consume";
```
- Name of the action being tested
- Used to route to correct handler
- Matches test definition

### ExpectedEvent
```csharp
context.ExpectedEvent = "ConsumeSuccess";
```
- The event name we expect
- Compared against actual event
- Used by EventCheck validation

### EventReceived
```csharp
// In callback:
onSuccess: () => { context.EventReceived = true; }
```
- Boolean flag set by callback
- True = some event was received
- Used by TestRunner to stop waiting

### EventData
```csharp
// In callback:
onSuccess: (result) => {
    context.EventReceived = true;
    context.EventData["balance"] = result.Balance;
    context.EventData["timestamp"] = result.Timestamp;
}
```
- Stores data from callback/event
- Can include any relevant info
- Read during Validate()

### Data (Custom Storage)
```csharp
// In Execute() - ARRANGER phase:
context.Data["beforeBalance"] = 15000;
context.Data["beforeInventory"] = inventory.Clone();

// In Validate() - VALIDATOR phase:
int before = (int)context.Data["beforeBalance"];
```
- General-purpose storage
- Bridges Execute() to Validate()
- Stores "before" state for delta checking

---

## Helper Methods

```csharp
public class ActionContext
{
    /// <summary>Get typed parameter from test definition</summary>
    public T GetParam<T>(string key)
    {
        return (T)Parameters[key];
    }

    /// <summary>Mark test as successful</summary>
    public void MarkSuccess()
    {
        EventReceived = true;
        EventData["success"] = true;
    }

    /// <summary>Mark test as failed with error</summary>
    public void MarkError(string error)
    {
        EventReceived = true;
        EventData["error"] = error;
    }
}
```

---

## Usage Example

```csharp
// ===== TestRunner creates context =====
var context = new ActionContext
{
    TestID = "TEST_001",
    Action = "Consume",
    ExpectedEvent = "ConsumeSuccess",
    Parameters = new Dictionary<string, object>
    {
        { "currency", Currency.Credits },
        { "amount", 10 }
    },
    EventReceived = false,
    EventData = new Dictionary<string, object>(),
    Data = new Dictionary<string, object>()
};

// ===== Execute() updates context =====
public void Execute(ActionContext context)
{
    // ARRANGER: Store before state
    var currency = context.GetParam<Currency>("currency");
    _storage.GetBalance(currency, out int before);
    context.Data["before"] = before;

    // ACTOR: Wire callbacks
    _service.Consume(currency, context.GetParam<int>("amount"),
        onSuccess: () => context.MarkSuccess(),
        onError: (e) => context.MarkError(e));
}

// ===== Validate() reads context =====
public List<ValidationCheck> Validate(ActionContext context)
{
    var checks = new List<ValidationCheck>();

    // Read before state
    int before = (int)context.Data["before"];

    // Get after state
    _storage.GetBalance(context.GetParam<Currency>("currency"), out int after);

    // Build checks
    checks.Add(new DeltaCheck("Balance", before, after, -10));
    checks.Add(new EventCheck(context.ExpectedEvent, context.EventReceived));

    return checks;
}
```

---

## Best Practices

| Practice | Reason |
|----------|--------|
| Use typed `GetParam<T>()` | Avoid casting errors |
| Store all "before" state | Needed for delta checking |
| Use descriptive Data keys | Clarity in Validate() |
| Don't modify Parameters | Read-only from test def |
| Clear EventData on new event | Avoid stale data |

---

## Related Documentation

- [AAV Pattern Overview](01-AAV-Pattern-Overview.md)
- [AAV vs AAA Comparison](02-AAV-vs-AAA.md)
- [Phase Ownership](03-Phase-Ownership.md)
