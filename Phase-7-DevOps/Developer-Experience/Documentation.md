# Documentation

## Architecture Decision Records (ADRs)

ADRs capture **important architectural decisions** along with their context and consequences. They create a searchable log of why decisions were made.

### Why ADRs?

- New team members understand **why** things are the way they are
- Prevents re-debating settled decisions
- Documents trade-offs explicitly
- Creates accountability and transparency

---

## ADR Template

```markdown
# ADR-001: Use Next.js App Router for frontend

## Status

Accepted | Proposed | Deprecated | Superseded by ADR-XXX

## Date

2026-02-09

## Context

We need to choose a React framework for our new customer portal.
Requirements include:

- Server-side rendering for SEO
- API routes for BFF pattern
- File-based routing
- TypeScript support
- Strong deployment story

## Decision

We will use **Next.js 15 with the App Router**.

### Alternatives Considered

| Option          | Pros                    | Cons                   |
| --------------- | ----------------------- | ---------------------- |
| Next.js (Pages) | Stable, well-documented | Legacy pattern, no RSC |
| Next.js (App)   | RSC, streaming, layouts | Newer, fewer examples  |
| Remix           | Nested routing, loaders | Smaller ecosystem      |
| Vite + React    | Fast dev, flexible      | No SSR out of the box  |

### Reasoning

- App Router provides React Server Components for better performance
- Vercel deployment is our target platform
- Team has existing Next.js experience
- Largest community and ecosystem support

## Consequences

### Positive

- Built-in SSR/SSG reduces infrastructure complexity
- Streaming SSR improves perceived performance
- Server Components reduce client bundle size

### Negative

- Team needs to learn App Router patterns
- Some libraries don't support RSC yet
- Vendor coupling with Vercel (mitigated: can self-host)

### Risks

- App Router API may have breaking changes before stability
- RSC debugging tooling is still maturing
```

### ADR File Structure

```
docs/
  decisions/
    ADR-001-use-nextjs-app-router.md
    ADR-002-use-pnpm-for-package-management.md
    ADR-003-tanstack-query-for-data-fetching.md
    ADR-004-use-tailwind-for-styling.md
    ADR-005-playwright-for-e2e-testing.md
    index.md  ← Table of all ADRs
```

> [!tip] When to Write an ADR
> Write an ADR when a decision is **significant, hard to reverse, or will be questioned later**. Not every small choice needs one — focus on architectural and tooling decisions.

---

## Technical Spec / RFC Template

For larger features that need team input before implementation.

```markdown
# RFC: Real-time Notifications System

## Summary

Add real-time push notifications to the dashboard using WebSockets.

## Motivation

Users currently need to refresh to see new notifications.
Support team reports 40% of tickets are about missed updates.

## Detailed Design

### Architecture

┌──────────┐ WebSocket ┌──────────────┐
│ Client │ ◄──────────────► │ WS Gateway │
│ (React) │ │ (Socket.io) │
└──────────┘ └──────┬───────┘
│
┌───────▼───────┐
│ Redis PubSub │
└───────┬───────┘
│
┌───────▼───────┐
│ API Server │
└────────────────┘

### API Design

#### WebSocket Events

| Event                  | Direction       | Payload                 |
| ---------------------- | --------------- | ----------------------- |
| `notification:new`     | Server → Client | `{ id, type, message }` |
| `notification:read`    | Client → Server | `{ id }`                |
| `notification:dismiss` | Client → Server | `{ id }`                |

#### REST Endpoints
```

GET /api/notifications
POST /api/notifications/:id/read
DELETE /api/notifications/:id

````

### Component Design

```tsx
// NotificationProvider.tsx
function NotificationProvider({ children }) {
  const [notifications, setNotifications] = useState([]);

  useEffect(() => {
    const socket = io('/notifications');
    socket.on('notification:new', (notification) => {
      setNotifications((prev) => [notification, ...prev]);
    });
    return () => socket.disconnect();
  }, []);

  return (
    <NotificationContext.Provider value={notifications}>
      {children}
    </NotificationContext.Provider>
  );
}
````

## Alternatives Considered

1. **Polling** — Simple but wasteful (300+ concurrent users)
2. **Server-Sent Events** — One-way only, need bidirectional
3. **WebSockets (Socket.io)** — Chosen: bidirectional, good DX, fallback support

## Rollout Plan

1. Phase 1: Infrastructure (WS gateway, Redis) — 1 week
2. Phase 2: Backend events → WS push — 1 week
3. Phase 3: UI components + hook — 1 week
4. Phase 4: Feature flag → 10% rollout — 1 day

## Open Questions

- [ ] Should we persist notifications in DB or just Redis?
- [ ] Max notification retention period?
- [ ] Rate limiting for notification frequency?

## Timeline

Estimated: 3-4 weeks

````

---

## README Best Practices

```markdown
# Project Name

> One-line description of what this project does.

[![CI](https://github.com/org/repo/actions/workflows/ci.yml/badge.svg)](link)
[![Coverage](https://codecov.io/gh/org/repo/badge.svg)](link)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](link)

## Quick Start

```bash
# Prerequisites: Node.js 20+, pnpm 9+
git clone https://github.com/org/repo
cd repo
pnpm install
cp .env.example .env.local
pnpm dev
````

## Tech Stack

| Category  | Technology              |
| --------- | ----------------------- |
| Framework | Next.js 15 (App Router) |
| Language  | TypeScript 5.x          |
| Styling   | Tailwind CSS 4          |
| Database  | PostgreSQL + Prisma     |
| Auth      | NextAuth.js             |
| Testing   | Vitest + Playwright     |

## Project Structure

```
src/
├── app/          # Next.js routes
├── components/   # Shared UI components
├── lib/          # Utilities and helpers
├── hooks/        # Custom React hooks
├── types/        # TypeScript type definitions
└── styles/       # Global styles
```

## Scripts

```bash
pnpm dev          # Start dev server
pnpm build        # Production build
pnpm test         # Run tests
pnpm lint         # Lint code
pnpm db:migrate   # Run database migrations
```

## Environment Variables

| Variable          | Required | Description                |
| ----------------- | -------- | -------------------------- |
| `DATABASE_URL`    | Yes      | PostgreSQL connection URL  |
| `NEXTAUTH_SECRET` | Yes      | Auth encryption key        |
| `NEXTAUTH_URL`    | Yes      | App URL for auth callbacks |

## Contributing

1. Create a feature branch from `main`
2. Make your changes
3. Run `pnpm changeset` to document changes
4. Open a PR with a descriptive title
5. Request review from code owners

See [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed guidelines.

````

> [!tip] README is Your Front Door
> A good README reduces onboarding time from days to hours. Include: quick start, tech stack, project structure, env vars, and contribution guide.

---

## API Documentation

### JSDoc / TSDoc

```ts
/**
 * Fetches paginated users from the API.
 *
 * @param options - Query options for the request
 * @param options.page - Page number (1-indexed)
 * @param options.limit - Items per page (default: 20, max: 100)
 * @param options.role - Filter by user role
 * @returns Paginated user response
 *
 * @throws {ApiError} When the request fails or user is unauthorized
 *
 * @example
 * ```ts
 * const { users, total } = await getUsers({ page: 1, limit: 10 });
 * console.log(`Found ${total} users`);
 * ```
 *
 * @see {@link User} for the user type definition
 * @since 2.1.0
 */
export async function getUsers(options: {
  page?: number;
  limit?: number;
  role?: 'admin' | 'user';
}): Promise<PaginatedResponse<User>> {
  // ...
}
````

### Interface Documentation

```ts
/**
 * Represents a user in the system.
 *
 * @remarks
 * Users are created via the registration flow or admin panel.
 * Soft-deleted users have a non-null `deletedAt` field.
 */
interface User {
  /** Unique identifier (UUID v4) */
  id: string;
  /** User's display name */
  name: string;
  /** Email address (unique, lowercase) */
  email: string;
  /** User role determining access permissions */
  role: "admin" | "editor" | "viewer";
  /** ISO 8601 timestamp of account creation */
  createdAt: string;
  /** ISO 8601 timestamp of soft deletion, null if active */
  deletedAt: string | null;
}
```

---

## Inline Code Documentation Guidelines

### When to Comment

```ts
// ❌ Don't: Obvious comments
const total = price + tax; // Add price and tax

// ✅ Do: Explain WHY, not WHAT
// Tax is calculated post-discount per IRS regulation §1.61-3
const total = discountedPrice + calculateTax(discountedPrice);

// ✅ Do: Explain complex logic
// Bitwise OR with 0 truncates decimal (faster than Math.floor for positive numbers)
const index = (hash * TABLE_SIZE) | 0;

// ✅ Do: Document workarounds
// HACK: Safari doesn't support `scrollend` event — use timeout as fallback
// Remove when Safari 17+ has >90% market share
// See: https://bugs.webkit.org/show_bug.cgi?id=12345
if (!("onscrollend" in window)) {
  setTimeout(handleScrollEnd, 150);
}

// ✅ Do: Link to external references
// Algorithm based on: https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle
function shuffle<T>(array: T[]): T[] {
  // ...
}
```

### TODO Convention

```ts
// TODO: Implement retry logic for failed API calls
// TODO(@alice): Refactor this before launch (deadline: 2026-03-01)
// FIXME: Race condition when multiple users edit simultaneously
// HACK: Workaround for Chrome bug #12345
// NOTE: This runs on the server only — no browser APIs
```

> [!warning] TODOs Must Be Actionable
> Every TODO should have: who should fix it, what needs to change, and ideally when. Orphaned TODOs become permanent code clutter.

---

## Documentation as Code

### `docs/` Directory Structure

```
docs/
├── decisions/           # ADRs
│   ├── ADR-001-...md
│   └── index.md
├── guides/
│   ├── getting-started.md
│   ├── deployment.md
│   └── debugging.md
├── api/                 # Generated API docs
│   └── openapi.yaml
├── architecture/
│   ├── system-overview.md
│   └── data-flow.md
└── runbooks/
    ├── incident-response.md
    └── rollback-procedure.md
```

---

## Key Takeaways

- Write **ADRs** for significant architectural decisions — they save future debates
- Use **RFCs/Tech Specs** for complex features that need team alignment
- A good **README** is the most impactful documentation for onboarding
- Use **JSDoc/TSDoc** for public APIs and complex functions
- Comment **why**, not **what** — code should be self-documenting for the "what"
- Make **TODOs actionable** with owner, description, and deadline
- Store documentation **alongside code** in the repo, not in external wikis
- Review and update documentation as part of the PR process
