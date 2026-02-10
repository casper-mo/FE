# Code Review Best Practices

## Why Code Reviews Matter

Code reviews are one of the most impactful engineering practices. They catch bugs before production, spread knowledge across the team, enforce standards, and mentor junior developers. Studies show that code reviews catch **60-90% of defects** before they reach production.

> [!tip] Code reviews are not gatekeeping
> The goal is collaboration, not control. A good review culture makes everyone better.

### Benefits at a Glance

| Benefit           | Impact                                     |
| ----------------- | ------------------------------------------ |
| Bug detection     | Catch logic errors, edge cases early       |
| Knowledge sharing | Spread domain knowledge across team        |
| Code quality      | Enforce consistent patterns and standards  |
| Mentoring         | Teach best practices through real examples |
| Security          | Spot vulnerabilities before deployment     |

---

## Giving Feedback

### Be Specific

Bad: "This is confusing."
Good: "This function does three things — could we extract the validation into a separate helper for readability?"

### Be Kind

Remember there's a human behind the code. Assume positive intent.

```markdown
❌ "Why would you do it this way?"
✅ "I see this approach — have you considered X? It might simplify the error handling."
```

### Focus on the Code, Not the Person

```markdown
❌ "You always forget to handle null cases."
✅ "This could throw if `user` is null — adding a guard clause would prevent that."
```

> [!warning] Never use words like "always", "never", "obviously", or "just"
> These words carry judgment and can make the author defensive.

### Ask "Why" Before Suggesting Changes

Before proposing a different approach, understand the author's reasoning:

```markdown
✅ "What led you to use a class component here? I'm curious if hooks would simplify this."
```

Sometimes the author has context you don't — a constraint, a discussion with PM, or a deliberate tradeoff.

---

## The Review Checklist

Use this as a mental framework for every review:

### 1. Logic & Correctness

- Does the code do what the PR description says?
- Are there off-by-one errors?
- Are edge cases handled (empty arrays, null, undefined)?

### 2. Naming & Readability

- Are variable/function names descriptive?
- Would a new team member understand this code?
- Are comments explaining _why_, not _what_?

### 3. Performance

- Are there unnecessary re-renders?
- Is there an N+1 query pattern?
- Are large lists virtualized?
- Is memoization used appropriately (not over-used)?

### 4. Tests

- Are there tests for the happy path?
- Are edge cases covered?
- Are tests readable and maintainable?

### 5. Security

- Is user input sanitized?
- Are there XSS vectors (dangerouslySetInnerHTML)?
- Are API keys or secrets exposed?
- Is auth/authorization checked?

### 6. Architecture

- Does this follow existing patterns?
- Is the abstraction level appropriate?
- Will this be easy to change later?

```mermaid
flowchart TD
    A[Open PR] --> B{Read Description}
    B --> C[Understand Context]
    C --> D[Review File by File]
    D --> E{Logic Correct?}
    E -->|No| F[Comment with Suggestion]
    E -->|Yes| G{Readable?}
    G -->|No| F
    G -->|Yes| H{Performant?}
    H -->|No| F
    H -->|Yes| I{Tests Present?}
    I -->|No| F
    I -->|Yes| J{Secure?}
    J -->|No| F
    J -->|Yes| K[Approve ✅]
    F --> L[Request Changes or Leave Comment]
```

---

## Receiving Feedback

### Don't Take It Personally

The reviewer is commenting on **code**, not on you as a person. Detach your ego from your code.

> [!note] A helpful mindset shift
> Think of reviews as a conversation about the best solution, not a judgment of your skills.

### Ask for Clarification

If a comment is unclear, ask:

```markdown
"Could you elaborate on what you mean by 'simplify this'?
Are you thinking about extracting a hook, or restructuring the component?"
```

### Learn from Patterns

If you keep getting the same feedback, it's a growth opportunity. Track recurring themes and address them proactively.

---

## Types of Review Comments

### Nitpick (Non-blocking)

Minor style preferences that don't affect functionality:

```markdown
"nit: prefer `const` over `let` here since it's never reassigned"
"nit: could alphabetize these imports"
```

### Suggestion (Non-blocking)

Ideas for improvement, not required:

```markdown
"suggestion: This could be a custom hook to share with the settings page"
"suggestion: Consider using a Map instead of an object for O(1) lookups"
```

### Blocking

Must be addressed before merge:

```markdown
"blocking: This will crash if `data.items` is undefined — needs a null check"
"blocking: This SQL query is vulnerable to injection"
```

> [!tip] Label your comments
> Prefix with `nit:`, `suggestion:`, `blocking:`, or `question:` so authors can prioritize.

---

## Turnaround Time Expectations

| Team Size     | Target Turnaround |
| ------------- | ----------------- |
| Small (2-5)   | < 4 hours         |
| Medium (5-15) | < 8 hours         |
| Large (15+)   | < 24 hours        |

### Tips for Fast Turnaround

- Set aside dedicated review time (morning, after lunch)
- Review small PRs immediately (< 100 lines)
- Use GitHub notifications or Slack integrations
- Don't batch reviews — review as they come

---

## Examples of Good and Bad Review Comments

### Bad Comments

```markdown
❌ "This is wrong."
❌ "Why?"
❌ "I wouldn't do it this way."
❌ "This is messy."
❌ "LGTM" (without actually reviewing)
```

### Good Comments

```markdown
✅ "This useEffect has `count` in the dependency array but modifies `count` —
this will cause an infinite loop. Consider using a ref or moving the
logic to an event handler."

✅ "Nice use of the builder pattern here! One thing — if we add a `.validate()`
step before `.build()`, we can catch config errors early."

✅ "This component is doing a lot (fetching data, transforming, rendering).
What do you think about splitting the data layer into a custom hook?
Something like `useProductData(id)` that returns `{ product, isLoading, error }`."

✅ "blocking: The `dangerouslySetInnerHTML` on line 42 renders user-generated
content without sanitization. This is an XSS vulnerability. Let's use
DOMPurify to sanitize the HTML before rendering."

✅ "nit: The variable `d` on line 15 — could we rename to `deliveryDate`?
It'll help readability when scanning the function."
```

---

## Code Review Anti-Patterns

| Anti-Pattern                                    | Why It's Harmful                            |
| ----------------------------------------------- | ------------------------------------------- |
| Rubber-stamping (LGTM without reading)          | Defeats the purpose of reviews              |
| Gatekeeping (blocking for style opinions)       | Slows team velocity, creates resentment     |
| Drive-by reviews (commenting without context)   | Confusing and unhelpful                     |
| Review hoarding (one person reviews everything) | Creates bottleneck, single point of failure |
| Delayed reviews (days to respond)               | Blocks the author, context loss             |

---

## Key Takeaways

> [!tip] Remember these principles
>
> 1. **Be specific** — vague feedback wastes everyone's time
> 2. **Be kind** — you're reviewing code, not judging a person
> 3. **Label your comments** — nit, suggestion, blocking, question
> 4. **Review promptly** — stale PRs lose context
> 5. **Learn from reviews** — both giving and receiving make you better
> 6. **Assume positive intent** — the author made the best choice with the info they had

---

## Further Reading

- [[Mentoring]] — Feedback techniques apply to mentoring too
- [[Communicating-Tradeoffs]] — How to frame technical suggestions
- [[Sprint-Planning]] — How code review fits into the sprint cycle
