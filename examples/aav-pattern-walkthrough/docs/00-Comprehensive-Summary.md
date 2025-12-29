# AAV Pattern - Comprehensive Walkthrough Summary

**Session Date**: 2025-12-28
**Topic**: AAV (Arranger-Actor-Validator) Pattern in APITestFramework
**Status**: Complete

---

## Walkthrough Overview

This interactive walkthrough explored the **AAV (Arranger-Actor-Validator)** testing pattern used in the APITestFramework framework. The session covered the pattern's three phases, code responsibilities, data flow, and structural relationships.

### Exploration Path

```
Root: AAV Walkthrough
├── [x] Step 1: Overview - What is AAV?
│   └── [x] Code Mapping
│       └── [x] Detailed Code
│           └── [x] ActionContext
│               └── [x] Structural Diagrams
└── [x] Step 2: TestRunner Orchestrator
```

**Total Steps Explored**: 6 raw files processed
**Branches Explored**: 2 main branches (Step 1 deep dive, Step 2 direct)

---

## Key Insights from Each Branch

### Branch 1: AAV Pattern Fundamentals (Step 1)

**Core Insight**: AAV differs from traditional AAA by embedding validation logic in handlers, not test files.

| AAA Pattern | AAV Pattern |
|-------------|-------------|
| Test file contains Assert | Handler's Validate() returns TestResult |
| Assert is separate step | Validation is encapsulated in handler |
| Hardcoded test data | CSV-driven test data |

### Branch 1.1: Code Mapping

**Core Insight**: Clear separation of concerns between orchestrator and handlers.

- **TestRunner.cs** = ARRANGER (orchestration, setup, dispatch)
- **Handler files** = ACTOR + VALIDATOR (execution and assertion combined)

### Branch 1.1.1: Detailed Code Responsibilities

**Core Insight**: Each phase has specific line-level responsibilities in the codebase.

| Phase     | File               | Lines   | Tasks                              |
|-----------|--------------------|---------|------------------------------------|
| ARRANGER  | TestRunner.cs      | 24-57   | Skip, registry, context, headers   |
| ACTOR     | *Handler.cs        | 25-50   | Subscribe, call SDK, fire callbacks|
| VALIDATOR | *Handler.cs        | 55-85   | Check event, parse, build result   |

### Branch 1.1.1.1: ActionContext Deep Dive

**Core Insight**: ActionContext is a mutable DTO that carries data through the entire AAV pipeline.

**Mutability Pattern**:
- Before Execute: Input data only (TestId, UnityAction, Parameters, Expected)
- After Execute: Enriched with EventReceived and EventData from API response

### Branch 1.1.1.1.1: Structural Diagrams

**Core Insight**: The system follows a linear transformation pipeline.

```
CSV --> TestCase --> ActionContext --> Handler --> TestResult --> CSV
```

### Branch 2: TestRunner Orchestrator

**Core Insight**: TestRunner is action-agnostic - it never knows what "Spend" or "Earn" means.

**Design Benefits**:
1. New actions only require new handlers
2. Timeout logic is centralized
3. Skip handling is uniform
4. TestRunner can be tested in isolation

---

## Consolidated Code Examples

### 1. ActionContext Class

```csharp
public class ActionContext
{
    // From TestCase (input)
    public string TestId { get; set; }
    public string UnityAction { get; set; }
    public string ExpectedResult { get; set; }
    public Dictionary<string, string> Parameters { get; set; }

    // Set during execution (output)
    public bool EventReceived { get; set; }
    public object EventData { get; set; }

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

### 2. TestRunner (ARRANGER)

```csharp
public async UniTask<TestResult> ExecuteAsync(TestCase testCase, ...)
{
    // Skip handling
    if (testCase.ShouldSkip)
        return TestResultBuilder.Skip(testCase.TestId, testCase.SkipReason);

    // Handler lookup
    var handler = _registry.GetHandler(testCase.UnityAction, testCase.Category);
    if (handler == null)
        return TestResultBuilder.Error(testCase.TestId, "Unknown action");

    // Context creation
    var context = ActionContext.FromTestCase(testCase);

    // Header injection
    if (testCase.RequiredHeaders?.Count > 0)
        TestContext.SetHeaders(testCase.RequiredHeaders);

    // Execute with timeout
    await ExecuteWithTimeout(handler, testCase, context);

    // Validation
    return handler.Validate(context);
}
```

### 3. Handler Execute (ACTOR)

```csharp
public void Execute(TestCase testCase, Action<object> onEventReceived,
                    Action onSuccess, Action<string> onError)
{
    // Subscribe to event
    GameEvents.ResourceUpdate.SafeSubscribe(data => onEventReceived(data));

    // Call SDK (triggers API)
    _resources.Consume(currencyId, amount);
}
```

### 4. Handler Validate (VALIDATOR)

```csharp
public TestResult Validate(ActionContext context)
{
    if (!context.EventReceived)
        return TestResultBuilder.Error(context.TestId, "No event received");

    // Compare expected vs actual
    var actual = context.EventData as ResourceData;
    var expected = ParseExpected(context.ExpectedResult);

    if (actual.Balance == expected.Balance)
        return TestResultBuilder.Pass(context.TestId);
    else
        return TestResultBuilder.Fail(context.TestId,
            $"Expected {expected.Balance}, got {actual.Balance}");
}
```

---

## Q&A Index

| Question | Answer Location |
|----------|-----------------|
| What is AAV? | 01-AAV-Pattern-Overview.md |
| What code handles A-A-V? | 02-Code-Responsibility-Mapping.md |
| Which specific lines? | 02-Code-Responsibility-Mapping.md (Detailed section) |
| What is ActionContext? | 03-ActionContext-Deep-Dive.md |
| How does data flow? | 03-ActionContext-Deep-Dive.md (Data Flow section) |
| Show structural diagrams | 04-Structural-Diagrams.md |
| What does TestRunner do? | 05-TestRunner-Orchestrator.md |

---

## File Reference Table

| Source File | Purpose |
|-------------|---------|
| TestRunner.cs (Infrastructure/) | Main orchestrator - ARRANGER role |
| ActionContext.cs (Core/) | Test data DTO |
| IActionHandler.cs (Core/Interfaces/) | Handler interface |
| PurchaseHandler.cs (Handlers/Resources/) | Reference handler implementation |
| ActionHandlerRegistry.cs (Handlers/) | Handler dispatch registry |
| TestResultBuilder.cs (Shared/) | Result construction utilities |

---

## Handler Registry Quick Reference

| Category    | Action             | Handler                   |
|-------------|--------------------|---------------------------|
| Resources     | Consume              | PurchaseHandler              |
| Resources     | Grant              | RewardHandler               |
| Resources     | GetAmount         | GetAmountHandler         |
| Resources     | CanPurchase          | CanPurchaseHandler          |
| Resources     | RefreshResources     | RefreshResourcesHandler     |
| Progress | GainProgress             | ProgressHandler             |
| Progress | GetStatus           | GetStatusHandler           |
| Progress | RefreshProgress | RefreshProgressHandler |
| Integration | RefreshAll        | RefreshAllHandler        |
| Integration | ErrorIsolation     | ErrorIsolationHandler     |

---

## Architecture Summary Diagram

```
+------------------+     +------------------+     +------------------+
|    CSV File      |     |   TestRunner     |     |    Handler       |
|  (Test Input)    |     |   (ARRANGER)     |     | (ACTOR+VALIDATOR)|
+------------------+     +------------------+     +------------------+
        |                        |                        |
        | Parse                  |                        |
        v                        |                        |
+------------------+             |                        |
|    TestCase      |------------>|                        |
+------------------+    Load     |                        |
                                 |                        |
                        +--------v---------+              |
                        |  ActionContext   |------------->|
                        | (Mutable DTO)    |   Execute()  |
                        +------------------+              |
                                 |                        |
                                 |                        v
                                 |               +------------------+
                                 |               |      API         |
                                 |               +------------------+
                                 |                        |
                                 |               Response |
                                 |<-----------------------+
                        +--------v---------+              |
                        |  ActionContext   |<-------------|
                        | +EventData       |   Validate() |
                        +------------------+              |
                                 |                        |
                                 v                        |
                        +------------------+              |
                        |   TestResult     |<-------------+
                        +------------------+
                                 |
                                 v
                        +------------------+
                        |  Result CSV      |
                        +------------------+
```

---

## Session Statistics

- **Raw Files Processed**: 6
- **Documentation Files Created**: 6 (including this summary)
- **Total Branches Explored**: 5 levels deep
- **Questions Answered**: 7
- **Code Examples Provided**: 4 major examples

---

*Generated from Interactive Walkthrough session 2025-12-28*
