# Structural Diagrams

## 1. Class Relationship

```
TestCase (CSV Input) --> ActionContext (Runtime DTO) --> IActionHandler (Execute/Validate) --> TestResult (CSV Output)
```

### Detailed View

```
+------------+      +---------------+      +----------------+      +------------+
|  TestCase  | ---> | ActionContext | ---> | IActionHandler | ---> | TestResult |
+------------+      +---------------+      +----------------+      +------------+
| TestId     |      | TestId        |      | Execute()      |      | TestId     |
| UnityAction|      | UnityAction   |      | Validate()     |      | Status     |
| Parameters |      | Parameters    |      +----------------+      | Message    |
| Expected   |      | Expected      |                              | Duration   |
+------------+      | EventReceived |                              +------------+
                    | EventData     |
                    +---------------+
```

## 2. Execution Flow

```
CSV File --> TestRunner (Arranger) --> Handler (Act+Val) --> Result CSV
                                            |
                                     ActionContext carries data
                                     EventData comes from API
```

### Sequence Diagram

```
CSV File           TestRunner          Handler          API
    |                  |                  |              |
    | Load TestCase    |                  |              |
    |----------------->|                  |              |
    |                  | Get Handler      |              |
    |                  |----------------->|              |
    |                  | Create Context   |              |
    |                  |----------------->|              |
    |                  | Execute()        |              |
    |                  |----------------->|              |
    |                  |                  | API Call     |
    |                  |                  |------------->|
    |                  |                  | Response     |
    |                  |                  |<-------------|
    |                  |                  | Set EventData|
    |                  |                  |------------->|
    |                  | Validate()       |              |
    |                  |----------------->|              |
    |                  | TestResult       |              |
    |                  |<-----------------|              |
    | Write Result     |                  |              |
    |<-----------------|                  |              |
```

## 3. Handler Registry

ActionHandlerRegistry dispatches handlers by action name:

```
GetHandler(action, category) --> IActionHandler
```

### Registry Map

| Category    | Action        | Handler              |
|-------------|---------------|----------------------|
| Economy     | Spend         | SpendHandler         |
| Economy     | Earn          | EarnHandler          |
| Economy     | GetBalance    | GetBalanceHandler    |
| Economy     | CanAfford     | CanAffordHandler     |
| Economy     | RefreshEconomy| RefreshEconomyHandler|
| Progression | EarnXp        | EarnXpHandler        |
| Progression | GetState      | GetStateHandler      |
| Progression | RefreshProgression | RefreshProgressionHandler |
| Integration | RefreshBoth   | RefreshBothHandler   |
| Integration | ErrorIsolation| ErrorIsolationHandler|

## 4. Handler Interface

```csharp
public interface IActionHandler
{
    void Execute(TestCase testCase,
                 Action<object> onEventReceived,
                 Action onSuccess,
                 Action<string> onError);

    TestResult Validate(ActionContext context);
}
```

### Handler Implementation Pattern

```
+-------------------+
|  IActionHandler   |  <-- Interface
+-------------------+
        ^
        |
+-------------------+
|  SpendHandler     |  <-- Concrete Implementation
+-------------------+
| - _economy        |  <-- Injected dependency
+-------------------+
| + Execute()       |  <-- ACTOR phase
| + Validate()      |  <-- VALIDATOR phase
+-------------------+
```

---

*Source: Raw recording step-1/code-mapping/detailed/actioncontext/diagrams/_raw.md*
