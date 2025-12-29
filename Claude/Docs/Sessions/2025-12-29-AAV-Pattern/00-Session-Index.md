# Session Index: AAV Pattern Walkthrough

**Date**: 2025-12-29
**Topic**: AAV Pattern (Arranger-Actor-Validator) for API Testing
**Status**: Completed

---

## Quick Context
Step-by-step explanation of the AAV testing pattern used by APITestFramework, covering the three phases (Arranger, Actor, Validator) and how they work together for async-safe testing.

---

## Exploration Tree

```
AAV Pattern Walkthrough
|
+-- Step 1: Why AAV? (The problem with traditional testing)
|   |
|   +-- [Branch] AAV vs AAA (How AAV differs from Arrange-Act-Assert)
|       |
|       +-- [Deep Dive] Code Comparison (Side-by-side AAA vs AAV examples)
|
+-- Step 4: Validator Phase (Compare before/after, build ValidationChecks)
    |
    +-- [Branch] ActionContext (The DTO passed to Validate())
    |
    +-- [Q&A] "Who handles A,A,V?" (Phase ownership diagram)
```

---

## Walkthrough Summary
| Step | Title | Key Concept | Status |
|------|-------|-------------|--------|
| 1 | Why AAV? | Problem it solves vs traditional testing | Explored |
| 2 | Arranger Phase | Setup and state capture | Skipped |
| 3 | Actor Phase | Execute the action | Skipped |
| 4 | Validator Phase | Compare before/after | Explored |
| 5 | Storage Pattern | The key to reliable delta checking | Skipped |
| 6 | ValidationCheck Types | Different check types for different scenarios | Mentioned |

---

## Session Documents

| File | Contents |
|------|----------|
| `00-Session-Index.md` | This file - navigation and overview |
| `docs/00-Comprehensive-Summary.md` | Final synthesis of all content covered |
| `docs/01-AAV-Pattern-Overview.md` | High-level explanation of the AAV pattern |
| `docs/02-AAV-vs-AAA.md` | Detailed comparison with traditional testing |
| `docs/03-Phase-Ownership.md` | Who handles each phase (TestRunner, Handler) |
| `docs/04-ActionContext.md` | DTO reference guide with properties and usage |

---

## Key Concepts Explained

### 1. AAV vs AAA
- **AAA**: Arrange-Act-Assert for synchronous code, return value based
- **AAV**: Arranger-Actor-Validator for async, uses Storage for delta comparison
- **Key difference**: Storage captures "before" state for async-safe validation

### 2. The Three Phases
- **Arranger**: Capture before state, parse parameters
- **Actor**: Execute the async operation
- **Validator**: Compare states, build ValidationChecks

### 3. Phase Ownership
- **TestRunner**: Orchestrates (calls Execute, waits, calls Validate)
- **Handler.Execute()**: Arranger + Actor phases
- **Handler.Validate()**: Validator phase

### 4. ActionContext
- DTO that bridges all phases
- Created by TestRunner, updated by Execute, read by Validate
- Properties: TestID, Action, ExpectedEvent, EventReceived, EventData, Data

### 5. ValidationCheck Types
- DeltaCheck, ValueCheck, BoolCheck, EventCheck, NoEventCheck, UnchangedCheck, ContainsCheck

### 6. Delta Checking
- `Expected Change = After State - Before State`
- Makes tests resilient to concurrent operations
- Independent of initial state values

---

## Code Comparison (Quick Reference)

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

## Questions Answered

| Question | Answer Summary |
|----------|----------------|
| "Who handles A,A,V?" | TestRunner orchestrates; Handler.Execute() = Arranger+Actor; Handler.Validate() = Validator |

---

## Source Files Referenced
| File | Purpose |
|------|---------|
| examples/design-docs/AAV-PATTERN.md | Main design document |

---

## How to Use This Session

### Quick Start
Read the comprehensive summary for full context:
```
Read Claude/Docs/Sessions/2025-12-29-AAV-Pattern/docs/00-Comprehensive-Summary.md
```

### Specific Topics
- Pattern overview: `docs/01-AAV-Pattern-Overview.md`
- AAA comparison: `docs/02-AAV-vs-AAA.md`
- Phase ownership: `docs/03-Phase-Ownership.md`
- ActionContext: `docs/04-ActionContext.md`

### In Another Claude Session
```
Read Claude/Docs/Sessions/2025-12-29-AAV-Pattern/00-Session-Index.md
```
Then ask questions about specific files or concepts.
