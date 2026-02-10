# Writing RFCs and Technical Design Documents

## What Is an RFC?

**RFC** stands for **Request for Comments**. It's a written proposal for a significant technical change that invites feedback from the team before implementation begins. RFCs prevent costly mistakes by surfacing concerns early, creating a shared understanding, and documenting decisions for future reference.

> [!note] RFCs are not just for big companies
> Even a team of 3 benefits from writing down "here's what I plan to build and why" before spending 2 weeks coding.

### When to Write an RFC

| Scenario                            | RFC Needed?             |
| ----------------------------------- | ----------------------- |
| New architecture pattern            | ✅ Yes                  |
| Introducing a major library         | ✅ Yes                  |
| Changing auth strategy              | ✅ Yes                  |
| Bug fix                             | ❌ No                   |
| Small feature (< 2 days)            | ❌ No                   |
| Refactoring with no behavior change | ⚠️ Maybe (if high-risk) |
| Cross-team dependency               | ✅ Yes                  |

---

## RFC Template

```markdown
# RFC: [Title]

**Author:** [Your Name]  
**Status:** Draft | In Review | Accepted | Rejected | Superseded  
**Created:** YYYY-MM-DD  
**Last Updated:** YYYY-MM-DD

## 1. Problem Statement

What problem are we solving? Why does it matter now?

## 2. Background / Context

What led us here? Any previous decisions or constraints?

## 3. Proposed Solution

Detailed description of the approach. Include:

- Architecture diagram
- Data flow
- API contracts
- Component structure

## 4. Alternatives Considered

What else did we evaluate? Why was it rejected?

## 5. Risks & Mitigations

What could go wrong? How do we handle it?

## 6. Migration Plan

How do we get from here to there without breaking prod?

## 7. Timeline & Milestones

Rough estimate of phases and deliverables.

## 8. Open Questions

Things we still need to decide.

## 9. References

Links to related docs, tickets, prior art.
```

> [!tip] Keep it concise
> An RFC is not a novel. Aim for 2-5 pages. If it's longer, you might be solving too many problems at once.

---

## Technical Design Document Structure

A **tech design doc** is more implementation-focused than an RFC. It dives into specifics.

```mermaid
flowchart LR
    A[RFC: What & Why] --> B[Tech Design: How]
    B --> C[Implementation: Code]
    C --> D[Review & Ship]
```

### Tech Design Doc Sections

1. **Overview** — One-paragraph summary
2. **Goals & Non-Goals** — What's in scope and what's explicitly NOT
3. **Detailed Design** — The meat of the doc
   - Component diagrams
   - State management
   - API contracts
   - Error handling
   - Data models
4. **Testing Strategy** — What and how to test
5. **Rollout Plan** — Feature flags, phased rollout
6. **Monitoring & Alerting** — How do we know it works?
7. **Security Considerations** — Auth, data privacy, input validation

---

## Diagrams and Visual Aids

Always include diagrams. They communicate architecture faster than text.

### Architecture Diagram Example

```mermaid
graph TD
    subgraph Frontend
        A[React App] --> B[API Layer]
        A --> C[State Management]
        C --> D[React Query Cache]
    end
    subgraph Backend
        B --> E[API Gateway]
        E --> F[Auth Service]
        E --> G[Product Service]
        E --> H[Order Service]
    end
    subgraph Storage
        G --> I[(PostgreSQL)]
        H --> J[(Redis Cache)]
    end
```

### Data Flow Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as API Gateway
    participant Auth as Auth Service
    participant DB as Database

    U->>FE: Submit Form
    FE->>API: POST /api/orders
    API->>Auth: Validate Token
    Auth-->>API: Valid
    API->>DB: INSERT order
    DB-->>API: Success
    API-->>FE: 201 Created
    FE-->>U: Show Confirmation
```

> [!tip] Tools for diagrams
>
> - **Mermaid** — works in Obsidian, GitHub, and most markdown renderers
> - **Excalidraw** — great for hand-drawn style architecture diagrams
> - **tldraw** — collaborative whiteboarding

---

## Getting Buy-In from Stakeholders

### Before the Review Meeting

1. **Share the RFC 2-3 days early** — give people time to read
2. **Tag specific reviewers** — assign relevant domain experts
3. **Highlight open questions** — direct attention where you need input

### During the Review

1. **Don't read the document aloud** — summarize in 5 minutes
2. **Focus on decisions, not implementation details**
3. **Capture action items** — who decides what by when

### After the Review

1. **Update the RFC** with feedback and decisions
2. **Change status** to Accepted/Rejected
3. **Link to implementation tickets**

```mermaid
flowchart TD
    A[Draft RFC] --> B[Share with Team]
    B --> C[Collect Async Feedback]
    C --> D{Review Meeting}
    D -->|Approved| E[Update Status: Accepted]
    D -->|Changes Needed| F[Revise RFC]
    F --> C
    D -->|Rejected| G[Update Status: Rejected]
    E --> H[Create Implementation Tickets]
```

---

## Example RFC: Migrating State Management to Zustand

````markdown
# RFC: Migrate from Redux to Zustand

**Author:** Sarah Chen  
**Status:** In Review  
**Created:** 2026-01-15

## 1. Problem Statement

Our Redux setup has 45+ action types, 12 reducers, and requires
~100 lines of boilerplate per feature. New developers take 2+ weeks
to understand the store structure. Bundle size includes redux,
redux-toolkit, redux-thunk, and reselect (32KB gzipped).

## 2. Proposed Solution

Migrate to Zustand for state management:

- 90% less boilerplate
- 1.1KB gzipped (vs 32KB)
- No providers needed
- TypeScript-first API
- Compatible with React DevTools

### Store Example (Before - Redux)

```typescript
// actions.ts (20 lines)
// reducer.ts (40 lines)
// selectors.ts (15 lines)
// thunks.ts (30 lines)
// Total: ~105 lines per feature
```
````

### Store Example (After - Zustand)

```typescript
interface CartStore {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (id: string) => void;
  total: () => number;
}

const useCartStore = create<CartStore>((set, get) => ({
  items: [],
  addItem: (item) =>
    set((state) => ({
      items: [...state.items, item],
    })),
  removeItem: (id) =>
    set((state) => ({
      items: state.items.filter((i) => i.id !== id),
    })),
  total: () => get().items.reduce((sum, i) => sum + i.price, 0),
}));
```

## 3. Alternatives Considered

| Option     | Pros                   | Cons                     |
| ---------- | ---------------------- | ------------------------ |
| Keep Redux | No migration cost      | Boilerplate, bundle size |
| Jotai      | Atomic model, small    | Different mental model   |
| Recoil     | Atom-based, Facebook   | Uncertain maintenance    |
| Zustand    | Simple, tiny, flexible | Less opinionated         |

## 4. Risks & Mitigations

- **Risk:** Breaking existing features during migration  
  **Mitigation:** Migrate one store at a time, keep Redux running in parallel
- **Risk:** Team unfamiliarity  
  **Mitigation:** Workshop + pair programming sessions

## 5. Timeline

- Week 1-2: Migrate cart store (pilot)
- Week 3-4: Migrate auth store
- Week 5-6: Migrate remaining stores
- Week 7: Remove Redux dependencies

````

---

## Real-World RFC Examples

> [!note] Companies that use RFCs
> - **Google** — Design Docs (required for any project > 1 week)
> - **Uber** — RFCs for all cross-team changes
> - **Spotify** — Architecture Decision Records (ADRs)
> - **React** — Public RFCs for API changes (github.com/reactjs/rfcs)

### Lightweight Alternative: ADR (Architecture Decision Record)

For smaller decisions, use an ADR:

```markdown
# ADR-001: Use React Query for Server State

**Date:** 2026-02-01
**Status:** Accepted
**Context:** We need a consistent approach to server state management.
**Decision:** Use React Query (TanStack Query) for all API data.
**Consequences:**
- Remove manual caching logic
- Team needs to learn React Query patterns
- Stale-while-revalidate improves UX
````

---

## Key Takeaways

> [!tip] RFC success factors
>
> 1. **Write it down** — verbal decisions are forgotten
> 2. **Keep it focused** — one problem, one proposal
> 3. **Include alternatives** — shows you've done your homework
> 4. **Use diagrams** — worth a thousand words
> 5. **Get feedback early** — don't surprise people at the review
> 6. **Update the status** — a stale RFC is worse than no RFC
> 7. **Link to code** — connect decisions to implementation

---

## Further Reading

- [[Build-vs-Buy]] — A common RFC topic
- [[Communicating-Tradeoffs]] — How to present alternatives
- [[Estimation]] — Timeline section of RFCs
