# Leading Sprint Planning and Tech Debt Discussions

## Sprint Planning Facilitation

Sprint planning is where strategy meets execution. As a tech lead, your role is to facilitate the conversation, ensure alignment, and protect the team from overcommitting.

> [!note] Sprint planning is not a task assignment meeting
> It's a collaborative discussion where the team decides what to commit to and how to approach the work.

---

## The Sprint Planning Process

```mermaid
flowchart TD
    A[Product Backlog] --> B[Sprint Goal Discussion]
    B --> C[Capacity Check]
    C --> D[Story Selection]
    D --> E[Task Breakdown]
    E --> F[Estimation & Discussion]
    F --> G{Team Agrees?}
    G -->|Yes| H[Sprint Commitment]
    G -->|No| I[Adjust Scope]
    I --> D
    H --> J[Sprint Starts]
```

### Before the Meeting

| Task                                            | Owner          | Time            |
| ----------------------------------------------- | -------------- | --------------- |
| Groom backlog, prioritize stories               | PM + Tech Lead | 1-2 days before |
| Review upcoming stories for technical readiness | Tech Lead      | Day before      |
| Check team capacity (PTO, on-call, etc.)        | Scrum Master   | Day before      |
| Prepare spike results from last sprint          | Engineers      | Day before      |

### During the Meeting (60-90 min)

#### Phase 1: Sprint Goal (10 min)

The PM presents the sprint goal — a single sentence describing what we're trying to achieve:

```markdown
"By the end of this sprint, users can filter products by category,
price range, and rating on the search results page."
```

> [!tip] A clear sprint goal keeps the team focused
> When scope creep comes (and it will), the sprint goal is your shield: "Does this help us achieve the sprint goal?"

#### Phase 2: Capacity Check (10 min)

Calculate available capacity:

```markdown
Team: 5 engineers
Sprint: 2 weeks (10 working days)
Deductions:

- Alice: 2 days PTO
- Bob: 1 day on-call
- Team meeting overhead: ~20% (2 days/person)

Available capacity:
5 engineers × 10 days = 50 person-days

- 3 days PTO/on-call
- 10 days meetings/overhead
  = 37 person-days of focused work

Historical velocity: ~34 story points per sprint
Target: 30-35 story points (leave 10% buffer)
```

#### Phase 3: Story Selection & Estimation (40-60 min)

Walk through each story:

1. PM describes the user story and acceptance criteria
2. **Ask clarifying questions** — don't estimate what you don't understand
3. **Technical discussion** — how would we approach this?
4. **Estimation** — use planning poker or t-shirt sizing
5. **Dependencies identified** — what blocks what?

```markdown
## Story: Product Filter by Price Range

**As a** shopper  
**I want** to filter products by price range  
**So that** I can find products within my budget

**Acceptance Criteria:**

- [ ] Slider input for min/max price
- [ ] Results update on slider change (debounced)
- [ ] URL reflects filter state (shareable links)
- [ ] Loading skeleton while filtering
- [ ] "No results" state with suggestions
- [ ] Mobile responsive design

**Estimate:** 5 points  
**Dependencies:** Backend filter API (ready ✅)
```

#### Phase 4: Commitment (10 min)

The team reviews the selected stories and confirms:

```markdown
"We're committing to these 8 stories (32 points).
Our sprint goal is: users can filter products by category, price, and rating.
The stretch goal is the 'save search' feature if time permits."
```

---

## Prioritizing Features vs Tech Debt

### The Balancing Act

```mermaid
pie title Ideal Sprint Allocation
    "New Features" : 60
    "Tech Debt / Refactoring" : 20
    "Bug Fixes" : 10
    "Maintenance / DevOps" : 10
```

> [!warning] Zero tech debt allocation = future velocity collapse
> If you spend 100% on features, your codebase decays. Eventually, every feature takes 3x longer because the foundation is crumbling.

### The 20% Rule

Allocate **~20% of each sprint** to tech debt. This is not a luxury — it's maintenance.

```markdown
Sprint capacity: 35 story points

Feature work: 28 points (80%)
Tech debt: 7 points (20%)
```

If stakeholders push back, frame it this way:

```markdown
"If we skip tech debt this sprint, we can ship Feature X one week sooner.
But next sprint, Feature Y will take 2 extra weeks because of the
accumulated debt. Net result: we ship both features 1 week later."
```

---

## Tech Debt Categories

### Deliberate vs Inadvertent

```mermaid
quadrantChart
    title Tech Debt Quadrant
    x-axis Inadvertent --> Deliberate
    y-axis Reckless --> Prudent
    quadrant-1 "We know this is a shortcut"
    quadrant-2 "We chose quick to hit deadline"
    quadrant-3 "We didn't know better"
    quadrant-4 "Now we know how we should have done it"
```

| Type                       | Example                                                               | Priority                        |
| -------------------------- | --------------------------------------------------------------------- | ------------------------------- |
| **Deliberate & Prudent**   | "Ship with REST now, migrate to GraphQL next quarter"                 | Planned — track it              |
| **Deliberate & Reckless**  | "Skip tests, we'll add them later" (never)                            | High — fix ASAP                 |
| **Inadvertent & Prudent**  | "Now that we understand the domain better, this abstraction is wrong" | Normal — schedule refactor      |
| **Inadvertent & Reckless** | Poor patterns from lack of knowledge                                  | Varies — address in code review |

### Common Frontend Tech Debt

```markdown
- Large bundle size from unused dependencies
- Components with 500+ lines doing too many things
- Inconsistent state management (mix of Redux, Context, local state)
- Hardcoded strings instead of i18n
- No TypeScript (or `any` everywhere)
- Missing error boundaries
- No loading/error states
- Inline styles instead of design system tokens
- Tests that test implementation details, not behavior
- Outdated dependencies with known vulnerabilities
```

---

## Making Tech Debt Visible

### The Tech Debt Board

Create a visible tracking system:

```markdown
## Tech Debt Board (Notion / Jira / Linear)

| ID     | Description                          | Impact                        | Effort | Priority |
| ------ | ------------------------------------ | ----------------------------- | ------ | -------- |
| TD-001 | Migrate auth to Clerk                | Security risk, slow auth flow | L      | P1       |
| TD-002 | Extract shared components to library | Duplicate code across 3 apps  | XL     | P2       |
| TD-003 | Replace moment.js with date-fns      | 70KB bundle reduction         | S      | P2       |
| TD-004 | Add error boundaries to all routes   | Crashes show white screen     | M      | P1       |
| TD-005 | Convert UserProfile to TypeScript    | 12 runtime type errors/month  | M      | P3       |
```

### Tech Debt Impact Scores

Rate each item on two axes:

```markdown
Impact Score = (Frequency of Pain × Severity) / Effort to Fix

Frequency: How often does this cause problems?
1 = Rarely, 2 = Monthly, 3 = Weekly, 4 = Daily

Severity: How bad is it when it happens?
1 = Minor annoyance, 2 = Slows work, 3 = Blocks work, 4 = User-facing issue

Effort: How hard is it to fix?
1 = Hours, 2 = Days, 3 = Weeks, 4 = Months

Example: moment.js replacement
Frequency = 1 (doesn't "break" but always there)
Severity = 2 (slows page load)
Effort = 1 (well-documented migration)
Score = (1 × 2) / 1 = 2.0 → Worth doing, easy win
```

---

## Refactoring Strategies

### The Boy Scout Rule

> "Leave the code better than you found it."

Every PR should include small improvements to the code you touch:

```markdown
- Rename a confusing variable
- Extract a helper function
- Add a missing type annotation
- Remove dead code
- Add a missing test case
```

> [!tip] The Boy Scout Rule keeps tech debt from growing
> It doesn't eliminate existing debt, but it prevents new debt from accumulating.

### Dedicated Tech Debt Sprints

For large-scale tech debt, schedule **dedicated refactoring sprints** (or half-sprints):

```markdown
## Tech Debt Sprint: Q1 Week 3-4

**Goal:** Migrate state management from Redux to Zustand

**Plan:**

- Week 3: Migrate cart store (pilot), validate approach
- Week 4: Migrate auth and user stores
- Parallel: Update tests, documentation

**Success criteria:**

- Zero Redux code in the codebase
- All existing tests pass
- Bundle size reduced by 30KB
- No regressions in staging
```

### Strangler Fig Pattern

For large refactors, wrap the old system and gradually replace it:

```mermaid
graph LR
    A[New Code] --> B{Router / Adapter}
    B --> C[New Implementation]
    B --> D[Old Implementation]

    style C fill:#6bcb77,color:#fff
    style D fill:#ff6b6b,color:#fff
```

```typescript
// Strangler fig example: migrating from REST to GraphQL
async function getProducts(filters: ProductFilters) {
  if (featureFlags.useGraphQL) {
    // New path
    return graphqlClient.query(GET_PRODUCTS, { filters });
  }
  // Old path (to be removed)
  return restClient.get("/api/products", { params: filters });
}
```

---

## Communicating Tech Debt Impact

### To Product Managers

```markdown
"If we don't address the search performance issue this sprint:

- Search results take 4.2 seconds (industry: <1 second)
- 23% of users abandon search (from our analytics)
- Each abandoned search = potential lost conversion

Fixing this: 5 story points (2 days for 2 engineers)
Expected result: <1 second search, 10-15% conversion improvement"
```

### To Leadership

```markdown
"Our feature velocity has dropped 30% in the last 2 quarters.
Root cause: accumulated tech debt in the checkout module.

Every new feature in checkout requires:

- 3 days of workarounds (should be 0)
- 2 days of regression testing (should be automated)
- 1 day of deployment gymnastics (should be CI/CD)

Investment needed: 2 sprint allocation (4 weeks)
Expected return: 3x faster feature delivery in checkout for the next 12 months"
```

---

## Example Sprint Planning Agenda

```markdown
## Sprint 14 Planning — February 9, 2026

**Time:** 90 minutes  
**Attendees:** Product Team + Engineering

### Agenda

1. **Sprint 13 Retro Highlights** (5 min)
   - What went well: shipped filter feature on time
   - Action item: improve staging deployment speed

2. **Sprint 14 Goal** (10 min)
   - PM presents: "Users can complete checkout with saved payment methods"

3. **Capacity Check** (5 min)
   - Team: 5 engineers, 1 on PTO Wed-Fri
   - Available: ~32 story points

4. **Story Walkthrough** (50 min)
   - FEAT-201: Saved payment methods UI (8 pts)
   - FEAT-202: Payment method selection in checkout (5 pts)
   - FEAT-203: Delete saved payment method (3 pts)
   - BUG-45: Cart total doesn't update on quantity change (2 pts)
   - TD-004: Add error boundaries to checkout flow (3 pts)
   - TD-006: Replace axios with native fetch (5 pts)

5. **Tech Debt Discussion** (10 min)
   - TD-004 is critical — checkout crashes show white screen
   - TD-006 saves 15KB bundle, aligns with performance budget

6. **Sprint Commitment** (10 min)
   - Features: 18 points
   - Bugs: 2 points
   - Tech Debt: 8 points
   - Total: 28 points (within capacity)
   - Stretch: TD-007 if time permits

7. **Dependencies & Risks** (5 min)
   - Backend payment API needs to be deployed by Tuesday
   - Design for payment method card needs finalization
```

---

## Key Takeaways

> [!tip] Sprint planning principles
>
> 1. **Set a clear sprint goal** — one sentence that focuses the team
> 2. **Check capacity honestly** — don't pretend meetings don't exist
> 3. **Allocate 20% for tech debt** — it's maintenance, not a luxury
> 4. **Make tech debt visible** — track it, score it, prioritize it
> 5. **Communicate impact** — frame tech debt in business terms
> 6. **Use the Boy Scout Rule** — continuous small improvements
> 7. **Don't overcommit** — under-promise, over-deliver

---

## Further Reading

- [[Estimation]] — How to estimate stories accurately
- [[Communicating-Tradeoffs]] — Framing tech debt for stakeholders
- [[Code-Review]] — Review process during sprints
- [[RFCs]] — For larger technical changes that span sprints
