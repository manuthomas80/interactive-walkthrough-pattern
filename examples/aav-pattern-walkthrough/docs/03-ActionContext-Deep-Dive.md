# ActionContext Deep Dive

## What is ActionContext?

**ActionContext** is the test data carrier that packages all test information for handlers. It acts as a mutable DTO (Data Transfer Object) that flows through the AAV pipeline.

## ActionContext Contents

| Property       | Source              | Description                    |
|----------------|--------------------|---------------------------------|
| TestId         | TestCase           | Unique test identifier          |
| UnityAction    | TestCase           | Action name (e.g., "Consume")     |
| ExpectedResult | TestCase           | Expected outcome for validation |
| Parameters     | TestCase           | Key-value parameters            |
| EventReceived  | Set during Execute | Was an event captured?          |
| EventData      | Set during Execute | Actual event payload            |

## Data Flow

```
CSV Row -> TestCase -> ActionContext -> Handler -> EventData <- API Response -> TestResult
```

### Step-by-Step Flow

1. **CSV Row**: Raw test data in spreadsheet format
2. **TestCase**: Parsed CSV row with typed properties
3. **ActionContext**: Created via `FromTestCase()` factory method
4. **Handler Execute**: Sets `EventReceived` and `EventData` from API callback
5. **Handler Validate**: Reads `EventData`, compares to `ExpectedResult`
6. **TestResult**: Final pass/fail outcome written to result CSV

## Key Insight: Mutability

ActionContext is **mutable** by design:
- **Before Execute**: Contains input data (TestId, UnityAction, Parameters, ExpectedResult)
- **During Execute**: Handler sets `EventReceived = true` and `EventData = <API response>`
- **During Validate**: Handler reads EventData to compare against ExpectedResult

## Code Example

```csharp
public class ActionContext
{
    // From TestCase (immutable after creation)
    public string TestId { get; set; }
    public string UnityAction { get; set; }
    public string ExpectedResult { get; set; }
    public Dictionary<string, string> Parameters { get; set; }

    // Set during execution (mutable)
    public bool EventReceived { get; set; }
    public object EventData { get; set; }

    // Factory method
    public static ActionContext FromTestCase(TestCase tc)
    {
        return new ActionContext
        {
            TestId = tc.TestId,
            UnityAction = tc.UnityAction,
            ExpectedResult = tc.ExpectedResult,
            Parameters = tc.Parameters
        };
    }
}
```

## Usage Pattern in Handlers

```csharp
// ACTOR phase - Execute
public void Execute(TestCase testCase, Action<object> onEventReceived, ...)
{
    // Subscribe and capture event data
    GameEvents.ResourceUpdate.SafeSubscribe(data => {
        onEventReceived(data);  // Sets context.EventReceived = true
                                // Sets context.EventData = data
    });
}

// VALIDATOR phase - Validate
public TestResult Validate(ActionContext context)
{
    // Read the captured event data
    if (!context.EventReceived)
        return TestResultBuilder.Error(context.TestId, "No event received");

    var actual = context.EventData as ResourceData;
    var expected = ParseExpected(context.ExpectedResult);

    if (actual.Balance == expected.Balance)
        return TestResultBuilder.Pass(context.TestId);
    else
        return TestResultBuilder.Fail(context.TestId, $"Expected {expected}, got {actual}");
}
```

---

*Source: Raw recording step-1/code-mapping/detailed/actioncontext/_raw.md*
