# Estimating Work: Breaking Down Tasks & Identifying Risks

## Why Estimation Is Hard

Software estimation is notoriously difficult because:

1. **Novelty** — Most tasks involve something you haven't done before
2. **Hidden complexity** — "Just add a button" can uncover API changes, auth, caching, and testing
3. **Dependencies** — Other teams, APIs, approvals introduce delays
4. **Optimism bias** — We naturally assume the happy path
5. **Context switching** — Meetings, bugs, and Slack fragment focus time

> [!warning] Estimates are not commitments
> An estimate is your best guess given current information. A commitment is a promise. Don't let stakeholders confuse the two.

---

## Estimation Methods

### T-Shirt Sizing (S, M, L, XL)

Best for roadmap-level planning when precision isn't needed.

| Size    | Rough Effort | Example                         |
| ------- | ------------ | ------------------------------- |
| **S**   | < 1 day      | Fix a typo, add a CSS class     |
| **M**   | 1-3 days     | New component with tests        |
| **L**   | 1-2 weeks    | New feature end-to-end          |
| **XL**  | 2-4 weeks    | Major refactor or new system    |
| **XXL** | 1+ months    | Needs to be broken down further |

> [!tip] If it's XXL, stop estimating
> Anything over 2 weeks needs to be decomposed into smaller pieces before you can estimate it meaningfully.

### Story Points

Story points measure **complexity and effort**, not time. They use the Fibonacci sequence: 1, 2, 3, 5, 8, 13, 21.

```markdown
1 point → Trivial change, no unknowns
2 points → Simple task, well-understood
3 points → Moderate task, some complexity
5 points → Significant work, some unknowns
8 points → Complex, multiple components involved
13 points → Very complex, consider splitting
21 points → Too big — must be broken down
```

### Time Estimates

When stakeholders need dates, convert story points to time:

```mermaid
flowchart LR
    A[Story Points] --> B[Historical Velocity]
    B --> C[Time Estimate]
    C --> D[Add Buffer]
    D --> E[Communicate Range]
```

> [!note] Always give a range, not a single number
> "This will take 3-5 days" is more honest and useful than "This will take 4 days."

---

## Breaking Down Tasks

The most reliable way to estimate is to **decompose** the work into small, well-defined tasks.

### The Decomposition Technique

```mermaid
graph TD
    A[Feature: User Profile Page] --> B[API Integration]
    A --> C[UI Components]
    A --> D[State Management]
    A --> E[Testing]
    A --> F[Accessibility]

    B --> B1[GET /api/users/:id endpoint]
    B --> B2[PATCH /api/users/:id endpoint]
    B --> B3[Error handling & loading states]

    C --> C1[Profile header component]
    C --> C2[Edit form with validation]
    C --> C3[Avatar upload]
    C --> C4[Responsive layout]

    D --> D1[React Query hooks]
    D --> D2[Form state with react-hook-form]
    D --> D3[Optimistic update for save]

    E --> E1[Unit tests for components]
    E --> E2[Integration test for form submit]
    E --> E3[E2E test for happy path]
```

### Rules for Good Decomposition

1. **Each task should be < 1 day** of work
2. **Each task should be independently testable**
3. **Each task should have clear "done" criteria**
4. **Include non-obvious tasks**: tests, documentation, code review, deployment

### The Hidden Task Checklist

Don't forget to estimate these:

```markdown
□ Writing tests (unit, integration, e2e)
□ Code review time (yours and reviewer's)
□ Documentation updates
□ Error handling and edge cases
□ Loading and empty states
□ Accessibility (keyboard, screen reader)
□ Responsive design
□ Analytics/tracking events
□ Feature flag setup
□ Migration scripts (if data changes)
□ Deployment and verification
```

---

## Identifying Risks and Unknowns

### Risk Categories

| Category           | Examples                                                   |
| ------------------ | ---------------------------------------------------------- |
| **Technical**      | New technology, complex integration, performance concerns  |
| **Dependency**     | Waiting on backend API, design assets, third-party service |
| **Knowledge**      | Nobody on the team has done this before                    |
| **Scope**          | Requirements are vague or likely to change                 |
| **Infrastructure** | CI/CD changes, new environment setup                       |

### Risk Assessment Matrix

```mermaid
quadrantChart
    title Risk Assessment
    x-axis Low Impact --> High Impact
    y-axis Low Probability --> High Probability
    quadrant-1 Mitigate (high prob, high impact)
    quadrant-2 Monitor (low prob, high impact)
    quadrant-3 Accept (low prob, low impact)
    quadrant-4 Plan (high prob, low impact)
```

### Spike Tasks for Unknowns

When you don't know enough to estimate, create a **spike** — a time-boxed research task:

```markdown
## Spike: Evaluate WebSocket Libraries (2 hours)

**Goal:** Determine which WebSocket library to use for real-time notifications.

**Questions to answer:**

1. Does Socket.io work with our Next.js setup?
2. What's the reconnection strategy?
3. How do we handle auth on the WebSocket connection?

**Output:** A decision document with recommendation.
```

> [!tip] Time-box spikes
> A spike should have a fixed duration (usually 2-4 hours). At the end, you either have answers or you've identified what you still don't know.

---

## Buffers for Unknowns

### The Multiplier Approach

| Confidence Level                        | Multiplier |
| --------------------------------------- | ---------- |
| Very confident (done this before)       | 1.2x       |
| Somewhat confident (similar work)       | 1.5x       |
| Low confidence (new territory)          | 2x         |
| No idea (never done anything like this) | 3x         |

```typescript
// Example
const baseEstimate = 3; // days
const confidenceMultiplier = 1.5; // somewhat familiar
const estimate = baseEstimate * confidenceMultiplier; // 4.5 days
// Communicate as: "3-5 days"
```

### Buffer Distribution

```mermaid
pie title Where Time Actually Goes
    "Coding" : 40
    "Testing" : 20
    "Code Review & Fixes" : 15
    "Debugging & Edge Cases" : 15
    "Meetings & Context Switching" : 10
```

> [!warning] Don't pad estimates secretly
> Be transparent: "My estimate is 5 days for development, plus 2 days buffer for unknowns around the payment API integration."

---

## Communicating Estimates to Stakeholders

### The Communication Template

```markdown
## Estimate: [Feature Name]

**Estimated effort:** [X-Y] days  
**Confidence:** High / Medium / Low

**Breakdown:**

- Frontend implementation: 3 days
- API integration: 1 day
- Testing: 1 day
- Code review & fixes: 0.5 day
- Buffer for unknowns: 1.5 days

**Risks:**

- Payment API documentation is incomplete — may need backend support
- Design for mobile view is pending

**Dependencies:**

- Need API endpoint by [date]
- Need design review sign-off

**What could change this estimate:**

- If scope expands to include [X], add 2-3 days
- If we hit issues with [Y], could add 1-2 days
```

### Tips for Stakeholder Communication

1. **Use ranges** — "3-5 days" not "4 days"
2. **State assumptions** — "Assuming the API is ready by Monday"
3. **Highlight risks** — "If X happens, this could take longer"
4. **Update early** — If the estimate changes, communicate immediately
5. **Compare to past work** — "This is similar in scope to the settings page, which took 5 days"

---

## The Cone of Uncertainty

The earlier you estimate, the less accurate you'll be. This is normal.

```mermaid
graph LR
    A["Initial Concept<br/>4x uncertainty"] --> B["Requirements<br/>2x uncertainty"]
    B --> C["Design Complete<br/>1.5x uncertainty"]
    C --> D["Code Started<br/>1.25x uncertainty"]
    D --> E["Feature Complete<br/>1x actual"]
```

| Phase                  | Estimate Range      |
| ---------------------- | ------------------- |
| Initial idea           | 0.25x - 4x actual   |
| Requirements defined   | 0.5x - 2x actual    |
| Design complete        | 0.67x - 1.5x actual |
| Implementation started | 0.8x - 1.25x actual |

> [!note] Re-estimate as you learn
> Don't treat your initial estimate as final. Update it as requirements clarify and code reveals complexity.

---

## Common Estimation Mistakes

| Mistake                  | Why It Happens                     | Fix                                |
| ------------------------ | ---------------------------------- | ---------------------------------- |
| Forgetting testing time  | Focus on "building" not "shipping" | Always add 30% for tests           |
| Ignoring code review     | Assumed instant merge              | Budget 0.5-1 day for review cycles |
| Happy-path thinking      | Optimism bias                      | Ask "what could go wrong?"         |
| Anchoring to first guess | Cognitive bias                     | Use decomposition, not gut feel    |
| Not including meetings   | Assumed 8h coding days             | Realistic: 5-6h focus time per day |
| Estimating alone         | Missing team perspective           | Use planning poker with the team   |

---

## Key Takeaways

> [!tip] Estimation principles
>
> 1. **Break it down** — small tasks are easier to estimate
> 2. **Use ranges** — never give a single number
> 3. **Include the hidden work** — tests, review, docs, deployment
> 4. **Identify risks early** — unknowns need spikes or buffers
> 5. **Communicate transparently** — state assumptions and dependencies
> 6. **Re-estimate as you learn** — it's not failure, it's refinement
> 7. **Track actuals vs estimates** — build a calibration muscle

---

## Further Reading

- [[Sprint-Planning]] — How estimates feed into sprint planning
- [[Communicating-Tradeoffs]] — Presenting estimation trade-offs
- [[RFCs]] — Timeline section in RFCs uses these techniques
