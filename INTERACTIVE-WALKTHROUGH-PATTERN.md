# Interactive Walkthrough Pattern (IW)

## Overview

The Interactive Walkthrough (`<IW>`) pattern provides a standardized, topic-agnostic structure for step-by-step explanations with clickable navigation.

**Purpose**: Ensure consistent, navigable explanations regardless of topic (diagrams, concepts, code, processes).

## Trigger

**CRITICAL**: Walkthrough starts ONLY when user includes `<IW>` tag in their request.

### Activation Rules
- **ONLY** activate when user explicitly includes `<IW>` tag
- **NEVER** auto-start based on topic complexity or Claude's judgment
- **NEVER** create session folders until user confirms "Start" via AskUserQuestion

### Interruption Rules
If user asks to **fix something** or makes a **task request** during an active IW:
1. **Immediately terminate** the walkthrough
2. **Cancel any pending operations** if applicable
3. **Delete incomplete session folder** if created
4. **Execute the task** without IW overhead
5. User can restart IW later with fresh `<IW>` prompt

### NOT a Trigger (Ignore These)
- "interactive walkthrough" without `<IW>` tag
- "step by step" without `<IW>` tag
- "walk me through" without `<IW>` tag
- Any request that doesn't contain literal `<IW>`

---

## Developer Quick Reference

**MANDATORY**: Show this summary before starting any walkthrough.

### Pre-Walkthrough Summary Template

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📚 INTERACTIVE WALKTHROUGH
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### What You'll Get
A step-by-step guided explanation with interactive navigation.
Each step builds on the previous, with options to dive deeper.

### Navigation Buttons
| Button | What It Does |
|--------|--------------|
| **Next →** | Continue to the next step |
| **← Back** | Return to the previous step |
| **Explain More** | Deep-dive with detailed explanation |

### Type in "Other" Field
| Command | What It Does |
|---------|--------------|
| **main menu** | Show step overview with progress |
| **exit** | Show Save/Discard confirmation |
| **step N** | Jump to specific step (e.g., "step 3") |

### Session Artifacts Created
A session folder will be created with:
- `00-Session-Index.md` - Overview and references (for cross-terminal use)
- `docs/` - Polished documentation (generated on EXIT)
- `00-Comprehensive-Summary.md` - Final synthesis (generated on EXIT)

### Cross-Terminal Support
You can ask questions about this session in another terminal:
  Read Claude/Docs/Sessions/{date}-{topic}/00-Session-Index.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Then proceed to show the topic-specific overview (Phase 1).

---

## Pattern Structure

### Phase 1: Overview Display

Before starting the walkthrough, show an overview:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📚 INTERACTIVE WALKTHROUGH: {Topic}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{Brief 1-2 sentence description of what we're explaining}

📋 OUTLINE ({N} steps):
1. {Step 1 Title}
2. {Step 2 Title}
3. {Step 3 Title}
...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Then use **AskUserQuestion** to start (see **Start Walkthrough** template in AskUserQuestion Templates section):
- Start from Step 1
- Skip to step... (type number in Other field)
- Exit

---

### Phase 2: Step Display Template

For each step, use this exact format. **Context shown here since headers are path-only.**

**At main step level (depth 0):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 Step {N}/{Total}: {Title}                       /{N} intro
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{Main explanation - 2-4 sentences}

### What Happens:
1. {Action/concept 1}
2. {Action/concept 2}
3. {Action/concept 3}

### Key Points:
• {Key insight 1}
• {Key insight 2}
• {Key insight 3}

### Connects To:
← Receives from: {Previous component/concept}
→ Sends to: {Next component/concept}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⏭️ Next: Step {N+1} - {Next Title}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**In a branch (depth 1+):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 {Parent} > {Topic}                          /{Path} topic
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Deep dive (depth 2+):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 {Breadcrumb > Trail > Here}                  /{Path} deep
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Type indicators:**
- `intro` = depth 0 (main steps)
- `topic` = depth 1 (first level branch)
- `deep` = depth 2+ (deep dive)

---

### Phase 3: Navigation (MANDATORY)

After EVERY step, use **AskUserQuestion** for navigation.

**Which menu to use** (see Menu Reference section):
- All navigation: Use **M2: Navigate** (adapts automatically based on context)
- Sub-topic selection: Use **M3: Branch** (when user picks "Explain More" or "Deeper →")

---

### Phase 4: Handle User Choices

| User Choice | Action |
|-------------|--------|
| **Next →** | Increment step, show next step content |
| **← Back** | Decrement step, show previous step content |
| **Explain More** | Show 4 sub-topics, branch on selection |
| **"step N"** (via Other) | Jump to step N |
| **"main menu"** (via Other) | Show Main Menu with step overview |
| **"exit"** (via Other) | Show summary and end |
| **Any question** | Answer fully, then offer to return to current step |

---

### Main Menu Display

When user types "main menu" in the Other field, show the step overview with progress AND topic descriptions:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 WALKTHROUGH: {Topic} - Step Overview
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

* Step 1: {Title}
    └─ {Brief description of what this step covers}

* Step 2: {Title}
    └─ {Brief description of what this step covers}

> Step 3: {Title}     <-- CURRENT
    └─ {Brief description of what this step covers}

- Step 4: {Title}
    └─ {Brief description of what this step covers}

- Step 5: {Title}
    └─ {Brief description of what this step covers}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Legend: * Completed  > Current  - Pending
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Example (AAV Walkthrough):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 WALKTHROUGH: AAV Pattern - Step Overview
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

* Step 1: Overview & Pipeline
    └─ AAV vs AAA, CSV to TestResult flow

> Step 2: Arranger (TestRunner)     <-- CURRENT
    └─ Orchestration, handler registry, timeout management

- Step 3: ActionContext (DTO)
    └─ Data transfer object, parameter parsing

- Step 4: Actor (Handlers)
    └─ IActionHandler interface, Execute implementation

- Step 5: Validator
    └─ Handler.Validate(), TestResultBuilder, status checks

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Legend: * Completed  > Current  - Pending
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Then use **M2: Navigate** to continue.

#### Diverge & Return Pattern

When user selects "Explain More" or asks a question:

1. Show **M3: Branch** to pick sub-topic
2. After explanation, use **M2: Navigate** to continue

---

### External Documentation Pattern

For deep-dive explanations that would clutter the walkthrough conversation, create external documentation files.

#### Session Folders Structure
```
Claude/Docs/Sessions/{YYYY-MM-DD}-{topic}/
  01-Validation-Examples.md
  02-Actor-Deep-Dive.md
  03-State-Management-Reference.md
```

#### When to Use External Files
- **Deep-dive answers** that exceed conversational clarity (>50 lines)
- **Code examples** longer than 20-30 lines with multiple variations
- **Reference material** user wants to keep and revisit
- **Complex diagrams** or multi-step examples requiring detailed annotation
- **Comparative analyses** showing multiple approaches side-by-side

#### File Naming Convention
Use `{NN}-{Topic}.md` format for natural ordering:
- `01-Overview.md` - High-level summary
- `02-Core-Concepts.md` - Fundamental explanations
- `03-Advanced-Patterns.md` - Deep technical content

#### Batch at End (No Mid-Walkthrough Files)
All documentation is created on EXIT by the processing agent:
1. **During walkthrough**: Output content directly in conversation
2. **No file operations**: Keep terminal 100% clean
3. **On EXIT**: Processing agent reads conversation and creates all docs
4. Content in conversation memory = source for final documentation

#### Integration with Walkthrough
When offering "Explain More" option and answer requires extensive detail:
- Provide complete explanation directly in conversation
- Use proper markdown formatting for readability
- All content captured in conversation memory for processing agent
- Continue walkthrough navigation normally

---

### Session Index File (00-Session-Index.md)

**MANDATORY**: Create immediately when `<IW>` is triggered (before Start menu). Processing agent finalizes on EXIT. This enables context transfer to other terminals.

#### Purpose
- Provides quick context for anyone reading the session folder
- Lists all source files referenced during walkthrough
- Catalogs all documentation files created
- Summarizes key concepts explained

#### File Location
```
Claude/Docs/Sessions/{YYYY-MM-DD}-{topic}/00-Session-Index.md
```

#### Required Sections

```markdown
# Session Index: {Topic} Walkthrough

**Date**: {YYYY-MM-DD}
**Topic**: {Full topic description}
**Status**: {In Progress | Complete}

---

## Quick Context
{1-2 sentences explaining what this walkthrough covers}

---

## Walkthrough Summary
| Step | Title | Key Concept |
|------|-------|-------------|
| 1 | {Title} | {One-line summary} |
| 2 | {Title} | {One-line summary} |
...

---

## Source Files Referenced
| File | Purpose |
|------|---------|
| {path} | {why referenced} |
...

---

## Session Documents
| File | Contents |
|------|----------|
| 00-Session-Index.md | This file |
| 01-{Topic}.md | {description} |
...

---

## Key Concepts Explained
{Brief explanations of main concepts covered}

---

## How to Use This Session
### In Another Terminal
\```
Read Claude/Docs/Sessions/{date}-{topic}/00-Session-Index.md
\```
Then ask questions about specific files or concepts.
```

#### When to Create
- Create **immediately** when `<IW>` is triggered (before Start menu)
- Keep minimal during walkthrough (no updates during step navigation)
- Finalize with complete summary and doc list on EXIT (processing agent)

#### Benefits
- **Cross-Terminal Context**: Other Claude sessions can read and understand the walkthrough
- **Documentation Index**: Quick reference for all created files
- **Source Tracking**: Know which codebase files were discussed
- **Resumability**: Pick up where you left off in a new session

#### Cross-Terminal Instructions

When user wants to ask questions in another terminal, tell them to paste:

**For general questions about the session:**
```
Read Claude/Docs/Sessions/{date}-{topic}/00-Session-Index.md - this is a walkthrough session. I want to ask questions about it.
```

**For questions about a specific document:**
```
Read Claude/Docs/Sessions/{date}-{topic}/00-Session-Index.md and {NN}-{filename}.md
```

**Example:**
```
Read Claude/Docs/Sessions/2025-12-27-AAV-Walkthrough/00-Session-Index.md and 01-Validation-Examples.md
```

The session index provides full context so Claude in the other terminal understands:
- What the walkthrough covered
- Which source files were referenced
- Key concepts already explained

---

### Phase 5: Summary (On Exit or Completion)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ WALKTHROUGH COMPLETE: {Topic}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Steps Covered: {covered}/{total}

### Flow Summary:
{Step1} → {Step2} → {Step3} → ... → {Final}

### Key Takeaways:
1. {Main insight 1}
2. {Main insight 2}
3. {Main insight 3}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 Ask me to explain any step again if needed
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Step Construction Guidelines

### For Diagrams
- Each major component = one step
- Follow visual flow (top to bottom, left to right)
- Optionally redraw diagram section with markers

### For Concepts
- Break into logical learning chunks
- Build on previous steps
- Include real-world analogies

### For Code
- Each function/method = one step
- Follow execution order
- Include code snippets

### For Processes
- Each stage = one step
- Include inputs and outputs
- Note decision points

---

## Example: Explaining a Sequence Diagram

**Request**: "Explain the AAV Sequence Diagram `<IW>`"

**Steps Generated**:

| Step | Title | Focus |
|------|-------|-------|
| 1 | TestRunner Initiates | Entry point, orchestration role |
| 2 | Arranger Sets Up | Service creation, event subscription |
| 3 | Actor Executes | Action execution, API calls |
| 4 | Validator Checks | State comparison, result building |
| 5 | Cleanup & Return | Unsubscribe, return result |

---

## Visual Formatting Reference

### Borders
```
━━━━━━━━━━━━━  (thick line - section divider)
──────────────  (thin line - subsection)
```

### Icons
```
📚 - Topic/title
📍 - Current step
⏭️ - Next step preview
✅ - Completion
💡 - Tip/hint
← → - Navigation direction
```

### Progress Indicator
```
Step 2/5: Title
     ▲
     └── Current position out of total
```

---

## Menu Reference (Single Source of Truth)

**4 menus** - KISS principle. Headers max 12 chars; context shown in step display.

### Quick Reference

| ID | Menu | When Used | Header |
|----|------|-----------|--------|
| **M1** | Start | Beginning of walkthrough | `Start` |
| **M2** | Navigate | ALL navigation (steps + branches) | `/{Path}` |
| **M3** | Branch | Picking from 4 sub-topics | `/{Path}` |
| **M4** | Exit | Exit confirmation | `Exit` |

---

### M1: Start
```json
{
  "question": "Ready to begin the walkthrough?",
  "header": "Start",
  "options": [
    {"label": "Start from Step 1", "description": "Begin the walkthrough"},
    {"label": "Skip to step...", "description": "Type step number in Other"},
    {"label": "Exit", "description": "Cancel walkthrough"}
  ]
}
```

---

### M2: Navigate (Universal)

One menu that **adapts** based on context. Always 4 slots:

| Slot | Option | Condition |
|------|--------|-----------|
| 1 | **Next →** | If more items available |
| 1 | **Show Summary** | If last step AND depth 0 |
| 2 | **Explain More** | At depth 0 (main steps) |
| 2 | **Deeper →** | At depth 1+ (in branches) |
| 3 | **← Back** | If not at absolute start |
| 3 | **← Step N** | At depth 2+, replaces ← Back (quick escape) |
| 3 | *(omit)* | At Step 1, depth 0 |
| 4 | **Where am I?** | ALWAYS shown |

**Header**: `/{Path}` only (12 char limit). Context shown in step display.

**Examples:**

At Step 1 (depth 0):
```json
{
  "header": "/1",
  "options": [
    {"label": "Next →", "description": "Continue to Step 2"},
    {"label": "Explain More", "description": "Deep-dive into this step"},
    {"label": "Where am I?", "description": "Show position in tree"}
  ]
}
```

At Step 3 (depth 0):
```json
{
  "header": "/3",
  "options": [
    {"label": "Next →", "description": "Continue to Step 4"},
    {"label": "Explain More", "description": "Deep-dive into this step"},
    {"label": "← Back", "description": "Return to Step 2"},
    {"label": "Where am I?", "description": "Show position in tree"}
  ]
}
```

At depth 1 (/2/1):
```json
{
  "header": "/2/1",
  "options": [
    {"label": "Next →", "description": "Continue to next topic"},
    {"label": "Deeper →", "description": "Explore sub-topics"},
    {"label": "← Back", "description": "Return to Step 2"},
    {"label": "Where am I?", "description": "Show position in tree"}
  ]
}
```

At depth 3 (/2/1/2/1):
```json
{
  "header": "/2/1/2/1",
  "options": [
    {"label": "Next →", "description": "Continue exploring"},
    {"label": "Deeper →", "description": "Go even deeper"},
    {"label": "← Step 2", "description": "Jump back to main step"},
    {"label": "Where am I?", "description": "Show position in tree"}
  ]
}
```

---

### M3: Branch (Sub-topic Selection)

Shown when user selects "Explain More" or "Deeper →". Options are dynamic.
```json
{
  "question": "Which sub-topic would you like to explore?",
  "header": "/{Path}",
  "options": [
    {"label": "{Topic 1}", "description": "{What this covers}"},
    {"label": "{Topic 2}", "description": "{What this covers}"},
    {"label": "{Topic 3}", "description": "{What this covers}"},
    {"label": "{Topic 4}", "description": "{What this covers}"}
  ]
}
```

---

### M4: Exit Confirmation

Shown when user types "exit" in Other field. Prevents accidental discard.
```json
{
  "question": "End walkthrough?",
  "header": "Exit",
  "options": [
    {"label": "Save & Exit", "description": "Generate docs and save session"},
    {"label": "Discard", "description": "Exit without saving"},
    {"label": "Cancel", "description": "Continue walkthrough"}
  ]
}
```

---

### "Other" Field Commands

| Command | Action |
|---------|--------|
| `exit` | Show exit confirmation (M4: Save/Discard/Cancel) |
| `main menu` | Show step overview with progress |
| `step N` | Jump to specific step |
| `back` | Alternative to ← Back button |

---

### "Where am I?" Display

When user selects "Where am I?", show position tree:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 YOU ARE HERE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

{Topic} Walkthrough
├── * Step 1: {Title}
├── > Step 2: {Title}
│       ├── > Handler Registry     <-- YOU ARE HERE
│       │       └── - Sub-topics...
│       └── - Timeout Management
├── - Step 3: {Title}
└── - Step 4: {Title}

Path: /2/1  |  Depth: 1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Checklist for Claude

When `<IW>` is triggered:

### Setup
- [ ] Analyze the content to explain
- [ ] Break into 3-7 logical steps
- [ ] **Create session folder and `00-Session-Index.md`** (immediately on `<IW>` trigger)
- [ ] **Show Developer Quick Reference** (navigation buttons + "Other" commands)
- [ ] Create overview with step titles
- [ ] **Use AskUserQuestion to confirm start**

### During Walkthrough
- [ ] For each step: format with template, then AskUserQuestion
- [ ] Track current step for back navigation
- [ ] Track current path (e.g., `/2/1/1`) for tree navigation
- [ ] Calculate depth from path segments
- [ ] Show breadcrumb header on every step
- [ ] Use **M2: Navigate** (adapts automatically based on depth)
- [ ] Offer "Show Map" at depth 3+
- [ ] Warn user at depth 5+
- [ ] **Show 4 sub-topics when branching** (user has "Other" for custom)
- [ ] On divergence: output content in conversation (captured for EXIT processing)
- [ ] **NO file operations during walkthrough** (Batch at End)
- [ ] **NO subagents during walkthrough** (clean terminal)

### Handle "Other" Commands
- [ ] **"main menu"** → Show step overview with */>/- progress markers
- [ ] **"exit"** → Show **M4: Exit Confirmation** (Save/Discard/Cancel)
- [ ] **"step N"** → Jump to specified step number

### Handle Exit Confirmation (M4)
- [ ] **"Save & Exit"** → Generate docs, save session, show summary
- [ ] **"Discard"** → Exit immediately without saving or generating docs
- [ ] **"Cancel"** → Return to previous position in walkthrough

### On Save & Exit
- [ ] Show summary with key takeaways
- [ ] Spawn single processing agent to create docs
- [ ] Finalize `00-Session-Index.md` with complete summary

---

# Recursive Tree Navigation Pattern

This extension enables tree-like exploration where users can branch into sub-topics recursively while maintaining simple, clear navigation back to any point.

## Core Concept

```
                    ROOT (Session Start)
                          │
            ┌─────────────┼─────────────┐
            │             │             │
         Step 1        Step 2        Step 3
            │             │
       ┌────┴────┐   ┌───┴───┐
       │         │   │       │
    Branch 1.1  Branch 1.2  Branch 2.1
                 │
            ┌────┴────┐
            │         │
        Deep 1.2.1  Deep 1.2.2
```

---

## Path Notation

Use file-system inspired paths to track position:

| Location | Path | Example |
|----------|------|---------|
| Root walkthrough | `/` | Main walkthrough |
| Step N | `/{N}` | `/2` = Step 2 |
| Step N, Branch M | `/{N}/{M}` | `/2/1` = Step 2, Branch 1 |
| Deeper nesting | `/{N}/{M}/{P}` | `/2/1/3` = Step 2 > Branch 1 > Topic 3 |

---

## Step Display Header (Always Visible)

Show current position in every step display. Path + type indicator on right side.

**At main step level (depth 0):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 Step {N}/{Total}: {Title}                       /{N} intro
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**In a branch (depth 1):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 {Parent} > {Topic}                          /{N}/{M} topic
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Deep dive (depth 2+):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 {Breadcrumb > Trail}                          /{Path} deep
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Example (depth 0):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 Step 2/5: Arranger (TestRunner)                 /2 intro
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Example (depth 1):**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 Step 2 > Handler Registry                      /2/1 topic
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Type indicators:**
- `intro` = depth 0 (main steps)
- `topic` = depth 1 (branch)
- `deep` = depth 2+ (deep dive)

---

## Depth-Aware Navigation

**M2: Navigate** adapts automatically based on depth:

| Depth | Slot 2 Changes | Slot 3 Changes |
|-------|----------------|----------------|
| 0 (Main steps) | "Explain More" | "← Back" (omit at Step 1) |
| 1+ (In branch) | "Deeper →" | "← Back" |
| 2+ (Deep) | "Deeper →" | "← Step N" (quick escape) |

### AskUserQuestion Constraint
- Maximum **4 options** per menu
- "Other" field auto-provided for typed commands: exit, main menu, step N

---

## Handling "Other" Field Commands

When user types a command in the "Other" field, handle as follows:

| Command | Action |
|---------|--------|
| `main menu` or `menu` | Show Main Menu with step overview (see Main Menu Display section) |
| `exit` or `quit` | Show **M4: Exit Confirmation** (Save & Exit / Discard / Cancel) |
| `step N` (e.g., `step 3`) | Jump directly to specified step number |
| `back` | Return to previous step |
| `map` | Show navigation map (for deep exploration) |
| Any question | Answer the question, then offer to continue |

---

## Jump Navigation Map

When user selects "Show Map" or "Jump to...":

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 NAVIGATION MAP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 [1] {Topic} Walkthrough (Root)
     [1.1] Step 1: {Title}
     [1.2] Step 2: {Title}
           [1.2.1] {Branch Name}
                   [1.2.1.1] {Sub-Topic}  <-- YOU ARE HERE
                   [1.2.1.2] {Sub-Topic}
           [1.2.2] {Branch Name}
     [1.3] Step 3: {Title}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 Enter number (e.g., 1.3) to jump, or select option below
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Then use AskUserQuestion with common jump targets as options.

---

## Branching Workflow

### When User Selects "Explain More -->" or "Deeper -->"

**Note**: AskUserQuestion tool allows maximum **4 options**. User can type custom questions via "Other".

1. **Assess available sub-topics** for current step/branch
2. **Generate 4 meaningful sub-topics** (prioritize most relevant)
3. **Show topic selector with 4 options**:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 BRANCHING INTO: {Current Step/Topic}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 Available Topics:
 1. {Sub-Topic 1} - {Brief description}
 2. {Sub-Topic 2} - {Brief description}
 3. {Sub-Topic 3} - {Brief description}
 4. {Sub-Topic 4} - {Brief description}

 Or type your own question below...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

4. **Use AskUserQuestion** with 4 topic options (user can type custom question via "Other")
5. **On selection**: Increment path depth, show new breadcrumb header

### Branching Menu Template

Use **M3: Branch** from Menu Reference. Generate 4 dynamic sub-topics based on current step/topic.

### Guidelines for Generating 4 Sub-Topics

Prioritize the most relevant sub-topics. Common strategies:

| Strategy | Example (pick 4) |
|----------|------------------|
| **Split by aspect** | Code Structure, Data Flow, Error Handling, Testing |
| **Split by phase** | Setup, Execution, Validation, Cleanup |
| **Split by layer** | Interface, Implementation, Dependencies, Usage |
| **Split by question** | What, Why, How, When |
| **Split by depth** | Overview, Details, Examples, Internals |

### Return Navigation

| User Choice | Action |
|-------------|--------|
| `<-- Back` | Go to previous sibling or parent if first child |
| `<-- Up ({Parent})` | Jump directly to parent node |
| `<-- Root` | Jump to main walkthrough root |
| `Jump to...` | Show navigation map, allow direct jump |

---

## Enhanced Session Index with Tree Map

Update `00-Session-Index.md` to include exploration tree:

```markdown
# Session Index: {Topic} Walkthrough

**Date**: {YYYY-MM-DD}
**Current Position**: {path} ({current topic name})
**Depth**: {N}

---

## Exploration Tree

```
Root: {Topic} Walkthrough
├── * Step 1: {Title}
├── > Step 2: {Title}                <-- ACTIVE BRANCH
│       ├── > {Branch 1}              <-- ACTIVE BRANCH
│       │       ├── > {Sub-Topic 1}   <-- CURRENT
│       │       └── - {Sub-Topic 2}
│       └── - {Branch 2}
├── - Step 3: {Title}
└── - Step 4: {Title}

Legend: * Done  > Current  - Pending
```

---

## Quick Navigation Table

| Path | Title | Status |
|------|-------|--------|
| `/` | Root Walkthrough | Active |
| `/2` | Step 2: {Title} | Active |
| `/2/1` | {Branch 1} | Active |
| `/2/1/1` | {Sub-Topic 1} | **Current** |

---

## Session Documents
...
```

---

## Depth Awareness Rules

| Depth | Behavior |
|-------|----------|
| 0-2 | Standard navigation, simple menus |
| 3-4 | Always show breadcrumb, offer "Show Map", show "You Are Here" periodically |
| 5+ | Warn about complexity, suggest documenting current findings before going deeper |

### Depth Warning (at Depth 5+)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 ⚠️ DEEP EXPLORATION WARNING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 You're at depth 5 in the exploration tree.
 Consider: Document current findings before going deeper?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

# Background Recording System

Record everything discussed during the walkthrough in conversation memory, then create documentation on exit.

## Architecture: Batch at End (Clean Terminal)

**One-time folder/index at START. NO file operations during step navigation. NO subagents.**
Track content in conversation memory. Single processing agent on EXIT creates all docs.

```
WALKTHROUGH START ──► Create session folder + 00-Session-Index.md (one-time)
        │
        ▼
┌────────────────────────────────────────────────────────────┐
│  DURING WALKTHROUGH (Main Claude)                          │
│                                                            │
│  For each step:                                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  1. Output text (step content)    ← User sees INSTANT │  │
│  │  2. AskUserQuestion               ← User sees INSTANT │  │
│  │                                                        │  │
│  │  NO Task agents. NO file writes. 100% CLEAN TERMINAL  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                            │
│  Content tracked naturally in conversation context         │
│  Claude remembers everything discussed                     │
└────────────────────────────────────────────────────────────┘
        │
        ▼
WALKTHROUGH EXIT ──► Single processing agent (foreground, wait)
                          │
                          ├── Reads conversation context
                          ├── Creates docs/ with polished docs
                          ├── Creates 00-Comprehensive-Summary.md
                          └── Updates 00-Session-Index.md
```

**Why Batch at End?**
- **100% clean terminal** during walkthrough
- **Zero speed loss** (no Task spawning overhead)
- **Simpler implementation** (no background agent management)
- **Risk**: If session crashes before EXIT, docs not created (but conversation history preserved in Claude)

## Folder Structure

```
Sessions/{date}-{topic}/
├── 00-Session-Index.md              # Master index (created at START)
│
├── docs/                            # Polished docs (generated on EXIT)
│   ├── 01-Overview.md
│   ├── 02-{Topic}.md
│   └── ...
│
└── 00-Comprehensive-Summary.md      # Final synthesis (generated on EXIT)
```

**Note**: No `_raw/` folder needed. Content tracked in conversation memory.

---

## Recording Implementation (Batch at End)

### On Walkthrough START

Create minimal session folder:

```bash
Claude/Docs/Sessions/{date}-{topic}/
└── 00-Session-Index.md              # Only this file created at start
```

### During Walkthrough

**NO file operations. NO subagents.**

Claude naturally tracks in conversation:
- Step content displayed
- User questions asked
- Claude responses given
- Navigation choices made
- Code snippets shown

The conversation context IS the recording.

### Main Walkthrough Flow (Per Step)

```python
# For each step - simple and clean:

# 1. Output step content (user sees immediately)
output_text(step_content)

# 2. Show navigation menu (user sees immediately)
AskUserQuestion(...)

# That's it. No Task agents. No file writes.
# Conversation context preserved automatically.
```

---

## Post-Processing (On Walkthrough EXIT Only)

When user selects EXIT or types "exit":

**Single processing agent** creates all documentation from conversation context:

```json
{
  "tool": "Task",
  "subagent_type": "general-purpose",
  "run_in_background": false,
  "description": "Create IW documentation",
  "prompt": "Create walkthrough documentation from this conversation.\n\nSession: {SESSION_FOLDER}\n\nSteps:\n1. Review entire conversation above\n2. Extract all step content, Q&A, code snippets\n3. Create docs/ folder with organized documentation\n4. Create 00-Comprehensive-Summary.md\n5. Update 00-Session-Index.md with final tree and doc list"
}
```

The processing agent:
1. **Reviews conversation context** (all steps, Q&A, code shown)
2. **Creates `docs/` folder** with organized markdown files
3. **Creates `00-Comprehensive-Summary.md`**:
   - Walkthrough overview
   - Key insights from each branch
   - All code examples consolidated
   - Questions and answers index
4. **Updates `00-Session-Index.md`** with final exploration tree

---

## Benefits

| Aspect | Benefit |
|--------|---------|
| **100% Clean Terminal** | No Task spawn messages, no file write noise |
| **Zero Speed Loss** | No agent spawning overhead during walkthrough |
| **Simpler Implementation** | No background agent management |
| **Conversation = Recording** | Natural context tracking, nothing lost |
| **Clean Output** | Processing agent creates polished docs on EXIT |

---

## Agent Template

| Template | Location | Purpose |
|----------|----------|---------|
| Processing Agent | `.claude/agents/iw-processing-agent.md` | Create docs from conversation on EXIT |
