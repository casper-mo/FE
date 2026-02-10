# Making Build vs Buy Decisions

## The Decision Framework

Every engineering team faces the "build vs buy" question regularly. The wrong choice can waste months of engineering time or lock you into a tool that doesn't fit. A structured framework helps you make these decisions consistently.

> [!note] "Buy" includes open-source
> In this context, "buy" means adopting any external solution: SaaS products, paid APIs, or open-source libraries.

---

## Decision Criteria

### The Four Pillars

```mermaid
mindmap
  root((Build vs Buy))
    Cost
      Development cost
      Maintenance cost
      Opportunity cost
      License fees
    Time
      Time to market
      Learning curve
      Integration effort
      Migration time
    Control
      Customization
      Feature roadmap
      Data ownership
      Vendor lock-in
    Risk
      Vendor stability
      Security
      Compliance
      Bus factor
```

### Detailed Criteria Matrix

| Criteria               | Build                   | Buy                                         |
| ---------------------- | ----------------------- | ------------------------------------------- |
| **Upfront Cost**       | High (engineering time) | Low-Medium (subscription)                   |
| **Ongoing Cost**       | Medium (maintenance)    | Medium-High (recurring fees, scaling costs) |
| **Time to Market**     | Slow (weeks-months)     | Fast (days-weeks)                           |
| **Customization**      | Full control            | Limited to what's offered                   |
| **Maintenance Burden** | You own it forever      | Vendor handles it                           |
| **Integration Effort** | Native (your stack)     | API/SDK integration                         |
| **Data Ownership**     | Full                    | Depends on vendor                           |
| **Scalability**        | Your responsibility     | Vendor's responsibility                     |
| **Security**           | Your responsibility     | Shared responsibility                       |

---

## When to Build

Build when the feature is core to your business and competitive advantage.

### Build Signals

```markdown
✅ It's your core product differentiator
✅ Exact requirements are unique to your business
✅ You need full control over the user experience
✅ Data sensitivity requires on-premise/self-hosted
✅ Existing solutions don't fit (validated, not assumed)
✅ You have the team capacity and expertise
✅ Long-term maintenance cost is acceptable
```

### Examples: Build

```markdown
- E-commerce company → Build: custom checkout flow (core business)
- SaaS product → Build: permissions system (specific to your domain model)
- Media company → Build: content editor (competitive advantage)
- Trading platform → Build: real-time data visualization (core UX)
```

> [!warning] The "Not Invented Here" trap
> Building everything in-house feels safe but is usually ego-driven. Ask: "Would building this give us a competitive advantage?" If not, don't build it.

---

## When to Buy / Adopt

Buy when the feature is a commodity — something every app needs but isn't unique to you.

### Buy Signals

```markdown
✅ It's a solved problem (auth, email, payments, analytics)
✅ Building it would take months with no competitive advantage
✅ The vendor has better domain expertise than you
✅ You need something NOW (time-to-market pressure)
✅ Maintenance and security updates are handled by someone else
✅ Compliance requirements are met by the vendor (SOC2, HIPAA)
```

### Examples: Buy

```markdown
- Authentication → Buy: Auth0, Clerk, Firebase Auth
- Payments → Buy: Stripe, Paddle
- Email → Buy: SendGrid, Resend, Postmark
- Analytics → Buy: Amplitude, Mixpanel, PostHog
- Feature flags → Buy: LaunchDarkly, Flagsmith
- Error tracking → Buy: Sentry, Datadog
- Component library → Adopt: Radix, shadcn/ui
```

---

## Evaluating Open-Source Solutions

When "buying" means adopting an OSS library, evaluate these factors:

### The OSS Evaluation Checklist

| Factor               | What to Check                             | Red Flags 🚩                   |
| -------------------- | ----------------------------------------- | ------------------------------ |
| **Community**        | GitHub stars, contributors, Discord/Slack | < 100 stars, no community      |
| **Maintenance**      | Last commit, release frequency            | No commits in 6+ months        |
| **License**          | MIT, Apache 2.0, GPL, etc.                | GPL in commercial product      |
| **Documentation**    | README quality, API docs, examples        | No docs or outdated docs       |
| **Bus Factor**       | How many maintainers?                     | Single maintainer              |
| **TypeScript**       | First-class TS support                    | No types, DefinitelyTyped only |
| **Bundle Size**      | Check bundlephobia.com                    | > 50KB for single feature      |
| **Breaking Changes** | Changelog, semver compliance              | Frequent breaking changes      |
| **Issues**           | Issue response time, open vs closed ratio | 500+ open issues, no responses |

```mermaid
flowchart TD
    A[Identify Need] --> B{OSS Solution Exists?}
    B -->|No| C[Build or Find SaaS]
    B -->|Yes| D[Evaluate OSS]
    D --> E{Active Maintenance?}
    E -->|No| C
    E -->|Yes| F{Good License?}
    F -->|No| C
    F -->|Yes| G{Adequate Docs?}
    G -->|No| H[Contribute or Fork?]
    G -->|Yes| I{Fits Requirements?}
    I -->|< 80%| C
    I -->|≥ 80%| J[Adopt with Abstraction Layer]
```

> [!tip] Always wrap third-party libraries
> Create an abstraction layer (adapter pattern) around external dependencies. This makes it easier to swap later.

```typescript
// ❌ Direct usage everywhere
import { format } from "date-fns";
const formatted = format(date, "yyyy-MM-dd");

// ✅ Wrapped in an adapter
// lib/date.ts
import { format } from "date-fns";
export const formatDate = (date: Date, pattern: string) =>
  format(date, pattern);

// Components use your wrapper
import { formatDate } from "@/lib/date";
const formatted = formatDate(date, "yyyy-MM-dd");
```

---

## Total Cost of Ownership (TCO)

### Build TCO

```markdown
Year 1:
Development: 3 engineers × 2 months = $150,000
Testing & QA: $25,000
Infrastructure: $5,000/year

Year 2-5:
Maintenance: 0.5 engineer × 4 years = $200,000
Bug fixes: $30,000/year
Feature improvements: $50,000/year
Infrastructure: $5,000/year

Total 5-year TCO: ~$715,000
```

### Buy TCO

```markdown
Year 1:
License: $500/month × 12 = $6,000
Integration: 1 engineer × 2 weeks = $12,500
Training: $2,000

Year 2-5:
License (with growth): avg $1,000/month × 48 = $48,000
Maintenance: negligible
Occasional integration updates: $5,000/year

Total 5-year TCO: ~$88,500
```

> [!warning] Include opportunity cost
> Those 3 engineers spending 2 months building auth could instead be building features that generate revenue.

---

## Example Decisions with Analysis

### Example 1: Component Library

```markdown
**Decision:** Adopt shadcn/ui + Radix (not build from scratch)

**Reasoning:**

- Building accessible, tested components from scratch: ~6 months
- shadcn/ui gives us the source code (we own it)
- Radix handles accessibility correctly
- We customize the styling to match our design system
- We only build custom components unique to our domain

**Result:** 3 weeks setup vs 6 months build
```

### Example 2: Real-time Notifications

```markdown
**Decision:** Build (using Pusher as the transport layer)

**Reasoning:**

- Notification logic is tightly coupled to our domain (who gets what, when)
- We need custom grouping, priority, and delivery rules
- Third-party notification services (Novu, Knock) don't support our complex rules
- BUT we buy the transport layer (Pusher) instead of running WebSocket servers

**Result:** Hybrid approach — build the logic, buy the infrastructure
```

### Example 3: Authentication

```markdown
**Decision:** Buy (Auth0 / Clerk)

**Reasoning:**

- Auth is a solved problem — we're not better at security than auth companies
- Building auth securely: token management, refresh flows, MFA, social login = 4+ months
- Auth0 handles: OAuth, MFA, rate limiting, breach detection
- Cost: $2,000/month at our scale
- Risk if we build wrong: data breach, compliance failure

**Result:** Adopted Clerk, integrated in 1 week
```

---

## Decision Matrix Template

Use this template for your team's build-vs-buy discussions:

```markdown
## Decision Matrix: [Feature Name]

| Criteria (Weight)      | Build (1-5) | Buy: [Vendor A] (1-5) | Buy: [Vendor B] (1-5) |
| ---------------------- | ----------- | --------------------- | --------------------- |
| Customization (25%)    | 5           | 3                     | 2                     |
| Time to market (20%)   | 1           | 4                     | 5                     |
| Maintenance cost (20%) | 2           | 4                     | 4                     |
| Data ownership (15%)   | 5           | 3                     | 2                     |
| Security (10%)         | 3           | 5                     | 4                     |
| Scalability (10%)      | 3           | 5                     | 5                     |
| **Weighted Total**     | **3.15**    | **3.75**              | **3.55**              |

**Recommendation:** Buy Vendor A  
**Reasoning:** [Summary]
```

```mermaid
flowchart TD
    A[Need Identified] --> B{Core Business<br/>Differentiator?}
    B -->|Yes| C{Team Has<br/>Expertise?}
    C -->|Yes| D{Time<br/>Available?}
    D -->|Yes| E[BUILD]
    D -->|No| F[Buy Now,<br/>Build Later]
    C -->|No| G[Buy or Hire]
    B -->|No| H{Good Solution<br/>Exists?}
    H -->|Yes| I[BUY / ADOPT]
    H -->|No| J{Can We<br/>Compromise?}
    J -->|Yes| I
    J -->|No| E
```

---

## Key Takeaways

> [!tip] Build vs Buy principles
>
> 1. **Build your moat** — Only build what's a competitive advantage
> 2. **Buy commodities** — Don't reinvent auth, payments, or email
> 3. **Wrap everything** — Abstract third-party deps behind interfaces
> 4. **Calculate TCO** — Include maintenance, not just initial cost
> 5. **Consider opportunity cost** — Time spent building X is time not spent on Y
> 6. **Use a decision matrix** — Make the decision visible and rational
> 7. **Revisit decisions** — Build/buy balance changes as you scale

---

## Further Reading

- [[RFCs]] — Document build/buy decisions in RFCs
- [[Communicating-Tradeoffs]] — Present the decision to stakeholders
- [[Estimation]] — Estimate the build option accurately
