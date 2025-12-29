# TestRunner Orchestrator

## Role: The ARRANGER

TestRunner is the **ARRANGER** - it orchestrates test execution without knowing the specifics of each action. It is action-agnostic.

## Key Responsibilities

| Task             | Code Location        |
|------------------|---------------------|
| Skip handling    | TestRunner.cs:29-34 |
| Handler lookup   | TestRunner.cs:37-43 |
| Context creation | TestRunner.cs:46    |
| Header injection | TestRunner.cs:49-53 |
| Timeout control  | TestRunner.cs:56-92 |
| Validation call  | TestRunner.cs:101   |

## Execution Flow

```
ExecuteAsync(TestCase)
    |
    v
Check SKIP --> Return early if skipped
    |
    v
Get Handler from Registry
    |
    v
Create ActionContext from TestCase
    |
    v
Set Headers (for Mockoon routing)
    |
    v
Call handler.Execute() with callbacks:
  - onEventReceived
  - onSuccess
  - onError
    |
    v
Wait for completion or timeout
    |
    v
Call handler.Validate(context)
    |
    v
Return TestResult
```

## Key Insight

TestRunner **never knows** what "Spend" or "Earn" means - it just:
1. Dispatches to the right handler (via Registry)
2. Waits for execution to complete
3. Collects the validation result

This separation of concerns means:
- TestRunner can be tested independently
- New actions only require new handlers, not TestRunner changes
- Timeout and skip logic is centralized

## Code Structure

```csharp
public class TestRunner : ITestRunner
{
    private readonly ActionHandlerRegistry _registry;

    public async UniTask<TestResult> ExecuteAsync(TestCase testCase, ...)
    {
        // SKIP check
        if (testCase.ShouldSkip)
            return TestResultBuilder.Skip(testCase.TestId, testCase.SkipReason);

        // Get handler (action-agnostic dispatch)
        var handler = _registry.GetHandler(testCase.UnityAction, testCase.Category);
        if (handler == null)
            return TestResultBuilder.Error(testCase.TestId, "Unknown action");

        // Create context
        var context = ActionContext.FromTestCase(testCase);

        // Set Mockoon headers for response routing
        if (testCase.RequiredHeaders?.Count > 0)
            TestContext.SetHeaders(testCase.RequiredHeaders);

        // Execute with timeout
        var completed = await ExecuteWithTimeout(handler, testCase, context);

        // Validate and return result
        return handler.Validate(context);
    }
}
```

---

*Source: Raw recording step-2/_raw.md*
