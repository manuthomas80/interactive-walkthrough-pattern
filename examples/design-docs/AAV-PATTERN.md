# AAV Pattern - Arranger-Actor-Validator

## Overview

The **AAV Pattern** (Arranger-Actor-Validator) is the testing pattern used by APITestFramework. It ensures reliable before/after comparison by separating test execution into three distinct phases.

```
ARRANGER  →  ACTOR  →  VALIDATOR
(Setup)      (Run)     (Verify)
```

---

## Why AAV?

Traditional test patterns often fail to capture state changes properly:

```
❌ WRONG: Check balance, spend, check balance
   Problem: Race conditions, async timing issues

✓ CORRECT: Capture before → Execute → Compare after
   Solution: Storage captures "before" state reliably
```

---

## The Three Phases

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AAV PATTERN FLOW                               │
└─────────────────────────────────────────────────────────────────────────────┘

                                 CSV TestCase
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                  ARRANGER PHASE (handler.Execute - Part 1)                  │
│                                                                             │
│         1. Parse action parameters from CSV                                 │
│            → ParseCurrencyActionEnum("Consume 10 Credits") → (Credits, 10)        │
│                                                                             │
│         2. Capture "before" state into Storage                              │
│            → _storage.CaptureBalance(Credits, 15000)                          │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ACTOR PHASE (handler.Execute - Part 2)                   │
│                                                                             │
│          1. Call the service method                                         │
│             → _resourceService.Consume(Credits, 10, onSuccess, onError)          │
│                                                                             │
│          2. Collect events via callbacks                                    │
│             → onEventReceived("Credits=14990")                                │
│             → onSuccess() or onError(message)                               │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     VALIDATOR PHASE (handler.Validate)                      │
│                                                                             │
│     1. Retrieve "before" state from Storage                                 │
│        → previousBalance = _storage.GetPreviousBalance(Credits) // 15000      │
│                                                                             │
│     2. Get "after" state from Service                                       │
│        → currentBalance = _resourceService.GetAmount(Credits)   // 14990      │
│                                                                             │
│     3. Build ValidationChecks                                               │
│        → DeltaCheck("Balance_Delta", 15000, 14990, -10)                     │
│        → EventCheck("OnBalanceChanged", true)                               │
│                                                                             │
│     4. Return TestResult                                                    │
│        → Build(testId, checks, "Consume successful")                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Storage Pattern

Storage is the key to AAV. It captures state **before** the action so validators can compute deltas.

### Interface

```csharp
public interface IBalanceStorage
{
    void CaptureBalance(ResourceType currencyType, int balance);
    int GetPreviousBalance(ResourceType currencyType);
    void Clear();
}
```

### Usage Flow

```
┌───────────────┐         ┌───────────────┐         ┌───────────────┐
│   ARRANGER    │         │    ACTOR      │         │   VALIDATOR   │
│               │         │               │         │               │
│ Capture:      │         │ Service call: │         │ Compare:      │
│ Credits = 15000 │ ──────► │ Consume(10)     │ ──────► │ Before: 15000 │
│ → Storage     │         │               │         │ After:  14990 │
│               │         │               │         │ Delta:  -10   │
└───────────────┘         └───────────────┘         └───────────────┘
```

---

## Code Example: ConsumeHandler

### Execute (ARRANGER + ACTOR)

```csharp
public void Execute(TestCase testCase,
                    Action<string> onEventReceived,
                    Action onSuccess,
                    Action<string> onError)
{
    // ═══════════════════════════════════════════════════════════════
    // ARRANGER PHASE
    // ═══════════════════════════════════════════════════════════════

    // 1. Parse action parameters
    var (currencyType, amount) = ParseCurrencyActionEnum(testCase.Action);

    // 2. Capture balance BEFORE action (for delta validation)
    _storage.CaptureBalance(currencyType, _resourceService.GetAmount(currencyType));

    // ═══════════════════════════════════════════════════════════════
    // ACTOR PHASE
    // ═══════════════════════════════════════════════════════════════

    // 3. Execute the action
    _resourceService.Consume(currencyType,
                          amount,
                          reason: "Test",
                          onSuccess: newBalance =>
                          {
                              onEventReceived?.Invoke($"{currencyType}={newBalance}");
                              onSuccess?.Invoke();
                          },
                          onError: error =>
                          {
                              onEventReceived?.Invoke($"Error:{error}");
                              onError?.Invoke(error);
                          });
}
```

### Validate (VALIDATOR)

```csharp
public TestResult Validate(ActionContext context)
{
    var checks = new List<ValidationCheck>();

    // ═══════════════════════════════════════════════════════════════
    // VALIDATOR PHASE
    // ═══════════════════════════════════════════════════════════════

    // 1. Parse parameters
    var (currencyType, amount) = ParseCurrencyActionEnum(context.Action);

    // 2. Get "before" state from storage
    var previousBalance = _storage.GetPreviousBalance(currencyType);

    // 3. Get "after" state from service
    var currentBalance = _resourceService.GetAmount(currencyType);

    // 4. Build validation checks
    checks.Add(EventCheck("OnBalanceChanged", context.EventReceived));
    checks.Add(DeltaCheck("Balance_Delta", previousBalance, currentBalance, -amount));

    // 5. Return result
    return Build(context.TestID, checks, "Consume successful");
}
```

---

## TestRunner's Role

The TestRunner orchestrates the AAV flow:

```csharp
public async UniTask<TestResult> ExecuteAsync(TestCase testCase, float timeoutMs)
{
    // 1. Get handler
    var handler = _registry.GetHandler(testCase.Action, testCase.Category);

    // 2. Create context
    var context = ActionContext.FromTestCase(testCase);

    // 3. Execute (ARRANGER + ACTOR phases)
    handler.Execute(testCase,
        onEventReceived: data => {
            context.EventReceived = true;
            context.EventData = data;
        },
        onSuccess: () => { /* mark complete */ },
        onError: error => { /* mark complete with error */ }
    );

    // 4. Wait for completion...

    // 5. Validate (VALIDATOR phase)
    var result = handler.Validate(context);
    return result;
}
```

---

## ValidationCheck Types

| Check Type | Purpose | When to Use |
|------------|---------|-------------|
| `DeltaCheck` | Value changed by expected amount | Consume/Grant operations |
| `ValueCheck` | Exact value match | GetAmount, GetLevel |
| `BoolCheck` | Boolean state | IsLoaded, CanPurchase |
| `EventCheck` | Event fired | State-changing operations |
| `NoEventCheck` | No event fired | Query operations |
| `UnchangedCheck` | Value unchanged | Error scenarios |
| `ContainsCheck` | String contains | Error message matching |

### Using Checks in Validators

```csharp
// Delta: Balance decreased by 10
checks.Add(DeltaCheck("Balance_Delta", 15000, 14990, -10));

// Value: Balance equals exactly 14990
checks.Add(ValueCheck("Balance_Value", 14990, 14990));

// Bool: Service is loaded
checks.Add(BoolCheck("IsLoaded_State", true, service.IsLoaded));

// Event: OnBalanceChanged fired
checks.Add(EventCheck("OnBalanceChanged", context.EventReceived));

// No Event: Query didn't fire events
checks.Add(NoEventCheck(context.EventReceived));

// Unchanged: Balance same after error
checks.Add(UnchangedCheck("Balance_Unchanged", 15000, 15000));

// Contains: Error message has expected text
checks.Add(ContainsCheck("Error_Type", "insufficient", context.EventData));
```

---

## Error vs Success Paths

### Success Path

```
Execute:  _service.Consume() → onSuccess(14990)
Context:  EventReceived = true, EventData = "Credits=14990"
Validate: DeltaCheck(-10), EventCheck(true) → PASS
```

### Error Path

```
Execute:  _service.Consume() → onError("insufficient_funds")
Context:  EventReceived = true, EventData = "Error:insufficient_funds"
Validate: UnchangedCheck, ContainsCheck("insufficient") → PASS
```

---

## Handler Decision Tree

```
                    ┌─────────────────────────┐
                    │ context.ExpectedEvent   │
                    │ contains "Error"?       │
                    └───────────┬─────────────┘
                                │
               ┌────────────────┴────────────────┐
               │                                 │
               ▼ NO                              ▼ YES
    ┌─────────────────────┐           ┌─────────────────────┐
    │ ValidateSuccessCase │           │  ValidateErrorCase  │
    │                     │           │                     │
    │ • EventCheck        │           │ • ContainsCheck     │
    │ • DeltaCheck        │           │ • UnchangedCheck    │
    │ • ValueCheck        │           │ • ErrorMessage      │
    └─────────────────────┘           └─────────────────────┘
```

---

## Key Takeaways

1. **Always capture state BEFORE the action** - Use storage
2. **Execute() does both ARRANGE and ACT** - Parse, capture, then call service
3. **Validate() only compares** - No side effects, just build checks
4. **Use appropriate check types** - DeltaCheck for changes, UnchangedCheck for errors
5. **Route to success/error validators** - Based on ExpectedEvent/ExpectedResult

---

## Try It Yourself

Run an Interactive Walkthrough on this document:
```
Explain AAV-PATTERN.md <IW>
```
