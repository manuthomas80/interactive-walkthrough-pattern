# AAV Pattern Overview

## What is AAV?

**AAV (Arranger-Actor-Validator)** is a testing pattern that structures each test into three distinct phases. It is used in the ServerAPITestLibrary testing framework.

## The Three Phases

```
ARRANGER (Setup) --> ACTOR (Execute) --> VALIDATOR (Assert)
```

| Phase     | Responsibility              | Key Action                |
|-----------|----------------------------|---------------------------|
| Arranger  | Test isolation, fresh state | Subscribe to events       |
| Actor     | Execute the action          | Call handler.Execute()    |
| Validator | Check results               | Call handler.Validate()   |

## AAV vs Traditional AAA

Unlike traditional **AAA (Arrange-Act-Assert)**, in AAV the **handler itself** contains both execution AND validation logic. The TestRunner orchestrates, but handlers do the actual work.

### Key Difference

| Pattern | Assertion Location |
|---------|-------------------|
| AAA     | Test file contains Assert statements |
| AAV     | Handler's Validate() method returns TestResult |

## Why AAV?

1. **Encapsulation**: Each handler knows how to execute AND validate its own action
2. **Reusability**: Same handler works for any test case of that action type
3. **CSV-Driven**: Test data comes from CSV, not hardcoded in test files
4. **Consistent Structure**: All tests follow the same orchestration flow

---

*Source: Raw recording step-1/_raw.md*
