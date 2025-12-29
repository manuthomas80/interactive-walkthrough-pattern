# Code Responsibility Mapping

## Which Code Handles Each Phase?

| Phase     | File                    | Key Method                         |
|-----------|-------------------------|-----------------------------------|
| ARRANGER  | TestRunner.cs     | ExecuteAsync() - sets up context, headers |
| ACTOR     | Handler files           | Execute() - calls SDK, fires callbacks    |
| VALIDATOR | Handler files           | Validate() - checks results, builds TestResult |

## File Locations

- **TestRunner.cs** (Orchestrator - ARRANGER role): `Infrastructure/TestRunner.cs`
- **Handlers** (ACTOR + VALIDATOR roles):
  - `Resources/PurchaseHandler.cs`
  - `Resources/RewardHandler.cs`
  - `Progress/ProgressHandler.cs`
  - etc.

## Detailed Code Responsibilities

### ARRANGER Phase (TestRunner.cs)

| Task                     | Line Numbers |
|--------------------------|-------------|
| SKIP handling            | (lines)       |
| Get handler from registry | (lines)       |
| Create ActionContext     | (lines)          |
| Set headers for Mockoon  | (lines)       |

### ACTOR Phase (Handler.Execute)

Located in individual handler files (e.g., PurchaseHandler.cs):

1. Subscribe to events
2. Call SDK (triggers API call)
3. Callbacks fire on response

### VALIDATOR Phase (Handler.Validate)

Located in individual handler files (e.g., PurchaseHandler.cs):

1. Check if event was received
2. Parse expected vs actual
3. Build TestResult

## Code Examples

### ARRANGER - TestRunner.cs

```csharp
public async UniTask<TestResult> ExecuteAsync(TestCase testCase, ...)
{
    if (testCase.ShouldSkip) return TestResultBuilder.Skip(...);
    var handler = _registry.GetHandler(testCase.UnityAction, testCase.Category);
    var context = ActionContext.FromTestCase(testCase);
    if (testCase.RequiredHeaders?.Count > 0) TestContext.SetHeaders(...);
}
```

### ACTOR - Handler.Execute

```csharp
public void Execute(TestCase testCase, Action<object> onEventReceived,
                    Action onSuccess, Action<string> onError)
{
    GameEvents.ResourceUpdate.SafeSubscribe(data => onEventReceived(data));
    _resources.Consume(currencyId, amount);
}
```

### VALIDATOR - Handler.Validate

```csharp
public TestResult Validate(ActionContext context)
{
    if (!context.EventReceived)
        return TestResultBuilder.Error(context.TestId, "No event");
    return TestResultBuilder.Pass(context.TestId);
}
```

---

*Source: Raw recordings step-1/code-mapping/_raw.md and step-1/code-mapping/detailed/_raw.md*
