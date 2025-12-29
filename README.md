# Interactive Walkthrough Pattern for AI Assistants

A standardized pattern for creating step-by-step guided explanations with interactive navigation in AI-powered development tools.

## What is This?

The **Interactive Walkthrough (`<IW>`) Pattern** provides a structured approach for AI assistants (like Claude) to deliver complex explanations through navigable, step-by-step walkthroughs. Instead of dumping information all at once, the AI guides users through content with:

- **Step-by-step navigation** (Next/Back)
- **Deep-dive branching** (Explain More)
- **Tree-style exploration** (recursive sub-topics)
- **Progress tracking** (Main Menu, Where am I?)
- **Session documentation** (auto-generated on exit)

## Demo Video

[![Watch the Demo](https://img.shields.io/badge/Watch-Demo%20Video-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/watch?v=2uK4JPS2PLo)

> See the Interactive Walkthrough pattern in action - navigating steps, branching into sub-topics, and generating documentation.

## Key Features

### For Users
- Navigate complex topics at your own pace
- Drill down into any concept with "Explain More"
- Jump to any step or return to main menu anytime
- Get comprehensive documentation generated automatically

### For AI Assistants
- Standardized templates for consistent UX
- Clear menu system (4 menus cover all scenarios)
- Path-based navigation (`/2/1/3` = Step 2 > Branch 1 > Topic 3)
- Depth-aware behavior (warnings at depth 5+)
- Clean terminal during walkthrough (batch docs at end)

## Quick Start

### Triggering a Walkthrough

Include `<IW>` in your request:

**Design Documents:**
```
Explain examples/design-docs/AAV-PATTERN.md <IW>
```
```
Walk me through our GDD.md <IW>
```

**Code Walkthroughs:**
```
Explain src/services/AuthService.ts <IW>
```
```
How does the payment flow work? <IW>
```

**Concepts:**
```
Explain dependency injection <IW>
```
```
Walk me through OAuth 2.0 <IW>
```

**Architecture:**
```
Explain the microservices architecture <IW>
```
```
Walk me through this sequence diagram <IW>
```

### Navigation Commands

| Action | How |
|--------|-----|
| Next step | Click "Next ->" |
| Previous step | Click "<- Back" |
| Deep dive | Click "Explain More" |
| Jump to step | Type "step 3" in Other field |
| Show progress | Type "main menu" |
| Exit | Type "exit" |

## Pattern Structure

```
WALKTHROUGH START
    |
    v
+---------------------------+
|  Phase 1: Overview        |  <- Show outline, confirm start
+---------------------------+
    |
    v
+---------------------------+
|  Phase 2: Step Display    |  <- Template-based content
+---------------------------+
    |
    v
+---------------------------+
|  Phase 3: Navigation      |  <- AskUserQuestion menu
+---------------------------+
    |
    v (repeat for each step)
    |
+---------------------------+
|  Phase 4: Exit/Summary    |  <- Generate docs, show takeaways
+---------------------------+
```

## Menu System

The pattern uses 4 standardized menus:

| Menu | Purpose |
|------|---------|
| **M1: Start** | Begin walkthrough, skip to step, exit |
| **M2: Navigate** | Universal navigation (adapts to depth) |
| **M3: Branch** | Select from 4 sub-topics |
| **M4: Exit** | Save & Exit, Discard, Cancel |

## Recursive Tree Navigation

Explore topics to any depth while maintaining clear navigation:

```
Root: Authentication Walkthrough
├── * Step 1: Overview
├── > Step 2: OAuth Flow           <-- CURRENT
│       ├── > Token Generation      <-- ACTIVE BRANCH
│       │       ├── JWT Structure
│       │       └── Signing Methods
│       └── - Token Validation
├── - Step 3: Session Management
└── - Step 4: Security Best Practices
```

## Try It Yourself

1. Clone this repo
2. Open with [Claude Code](https://claude.ai/code)
3. Run:
```
Explain examples/design-docs/AAV-PATTERN.md <IW>
```

See [examples/design-docs/](examples/design-docs/) for documents you can run IW on.

## Example Output

See the [Claude/Docs/Sessions/2025-12-29-AAV-Pattern](Claude/Docs/Sessions/2025-12-29-AAV-Pattern/) folder for a real session output from the demo video:

```
Claude/Docs/Sessions/2025-12-29-AAV-Pattern/
├── 00-Session-Index.md              <- Start here
└── docs/
    ├── 00-Comprehensive-Summary.md  <- Full synthesis
    ├── 01-AAV-Pattern-Overview.md
    ├── 02-AAV-vs-AAA.md
    ├── 03-Phase-Ownership.md
    └── 04-ActionContext.md
```

This session explored:
- **Step 1**: Why AAV? (with deep dive into AAV vs AAA, Code Comparison)
- **Step 4**: Validator Phase (with ActionContext exploration)
- **Q&A**: "Who handles A,A,V?" - Phase ownership diagram

All documentation was auto-generated on exit using the `Save & Exit` option.

## Use Cases

- **Code walkthroughs**: Explain complex codebases step by step
- **Architecture diagrams**: Navigate visual documentation interactively
- **Concept explanations**: Break down difficult topics into digestible chunks
- **Onboarding guides**: New team member documentation with depth options
- **Debug sessions**: Systematic problem exploration

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Areas for Improvement

- [ ] Adapt pattern for different AI platforms
- [ ] Add more navigation options
- [ ] Improve session documentation format
- [ ] Create visual examples/demos
- [ ] Add internationalization support
- [ ] Develop testing strategies

## License

MIT License - see [LICENSE](LICENSE)

## Credits

Originally developed for use with [Claude Code](https://claude.ai/code) by Anthropic.

---

**Have ideas for improving this pattern?** Open an issue or submit a PR!
