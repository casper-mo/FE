# Mentoring Junior Developers

## Why Mentoring Matters

Mentoring is the highest-leverage activity a senior developer can do. You multiply your impact by making others more effective. A single mentoring conversation can save someone weeks of frustration and permanently raise their skill level.

> [!note] Mentoring is a skill, not a personality trait
> You don't need to be an extrovert or a "people person." You need to be patient, intentional, and consistent.

---

## 1:1 Meeting Structure

Regular 1:1s are the backbone of mentoring. They create a safe, recurring space for growth.

### Recommended Format (30-45 min)

| Time      | Activity                                             |
| --------- | ---------------------------------------------------- |
| 0-5 min   | Check-in: how are they doing? (work and general)     |
| 5-15 min  | Their agenda: blockers, questions, concerns          |
| 15-30 min | Your agenda: feedback, growth discussion, teaching   |
| 30-40 min | Action items and follow-up from last time            |
| 40-45 min | Wrap-up: what's the one thing to focus on this week? |

> [!tip] Their agenda comes first
> The 1:1 belongs to the mentee. Let them set the topics. Your items are secondary.

### Questions to Ask

```markdown
- "What's been the most challenging thing this week?"
- "Is there anything blocking you that I can help with?"
- "What's something you learned recently that surprised you?"
- "Where do you want to be in 6 months? What skills do we need to build?"
- "Is there anything on the team you'd like to change?"
```

---

## Pair Programming Techniques

Pair programming is the most effective way to transfer knowledge. But it must be done right.

### The Driver-Navigator Model

```mermaid
flowchart LR
    A[Navigator: Senior Dev] -->|Guides direction| B[Driver: Junior Dev]
    B -->|Types the code| C[Shared Screen]
    A -->|Explains why| C
```

**Driver** (Junior): Writes the code, makes tactical decisions
**Navigator** (Senior): Guides strategy, catches errors, explains patterns

> [!warning] Don't grab the keyboard
> The moment you take over typing, the junior stops thinking. Guide with words, not keystrokes. Bite your tongue and let them struggle a bit — that's where learning happens.

### Techniques by Experience Level

| Junior Level | Technique                                        |
| ------------ | ------------------------------------------------ |
| Week 1-4     | You drive, they observe and ask questions        |
| Month 1-3    | They drive, you navigate closely                 |
| Month 3-6    | They drive, you observe and comment periodically |
| Month 6+     | Independent work with async code review          |

### The Think-Aloud Protocol

Ask the junior to **verbalize their thought process** while coding:

```markdown
"I'm looking at this error... it says 'Cannot read properties of undefined'...
so something is undefined... let me check what `user` is...
I'll add a console.log here..."
```

This reveals their mental model and shows you exactly where to intervene.

---

## Setting Growth Goals

Help mentees set **SMART** goals tied to observable behaviors.

### Examples of Good Growth Goals

```markdown
❌ "Get better at React" (vague)
✅ "Build a custom hook that handles pagination, with tests, by end of Q1"

❌ "Learn TypeScript" (too broad)
✅ "Convert the UserProfile component to TypeScript with strict mode by Feb 15"

❌ "Be more senior" (unmeasurable)
✅ "Write an RFC for the notification system redesign and present it to the team"
```

### Growth Framework

```mermaid
graph TD
    A[Assess Current Level] --> B[Identify Gap]
    B --> C[Set Specific Goal]
    C --> D[Create Learning Path]
    D --> E[Practice with Real Tasks]
    E --> F[Review Progress in 1:1]
    F --> G{Goal Met?}
    G -->|Yes| H[Celebrate & Set Next Goal]
    G -->|No| I[Adjust Approach]
    I --> D
```

---

## Giving Constructive Feedback

### The SBI Framework

**S**ituation → **B**ehavior → **I**mpact

```markdown
✅ "In yesterday's PR review (Situation),
I noticed the error handling was missing for the API call (Behavior).
This could cause the app to crash for users with slow connections (Impact)."

❌ "Your code never handles errors." (Vague, accusatory)
```

### Positive Feedback Matters Too

Don't only give corrective feedback. Reinforce good behaviors:

```markdown
"I saw you added Storybook stories for the new Button component —
that's exactly the kind of documentation that helps the whole team.
Keep doing that!"
```

> [!tip] The 3:1 ratio
> Aim for 3 positive observations for every 1 piece of corrective feedback. This builds trust and makes corrective feedback easier to receive.

---

## Teaching Debugging Strategies

One of the most valuable things you can teach is **how to debug systematically**.

### The Debugging Framework

```mermaid
flowchart TD
    A[Reproduce the Bug] --> B[Read the Error Message Carefully]
    B --> C[Form a Hypothesis]
    C --> D[Test the Hypothesis]
    D --> E{Fixed?}
    E -->|Yes| F[Understand WHY it was broken]
    E -->|No| G[Eliminate One Variable]
    G --> C
    F --> H[Write a Test to Prevent Regression]
```

### Teach These Specific Skills

1. **Read error messages completely** — don't skip the stack trace
2. **Binary search debugging** — comment out half the code, narrow down
3. **Rubber duck debugging** — explain the problem out loud
4. **Check assumptions** — `console.log` the values you _think_ are correct
5. **Isolate the problem** — create a minimal reproduction

```typescript
// Teach them to log before assuming
const handleSubmit = async (data: FormData) => {
  console.log("Form data:", data); // Is this what we expect?

  const response = await api.post("/orders", data);
  console.log("Response:", response); // Did the API return what we expected?

  // Now process the response...
};
```

---

## Code Walkthroughs

Walk through complex parts of the codebase regularly.

### How to Run a Code Walkthrough

1. **Pick a module** — auth flow, data pipeline, component library
2. **Prepare a narrative** — don't just read code line by line
3. **Start from the user's perspective** — "When a user clicks Login..."
4. **Highlight patterns** — "Notice how we always validate input before API calls"
5. **Invite questions** — pause every few minutes

```markdown
## Example Walkthrough Agenda: Auth Flow (45 min)

1. **User clicks "Login"** → Which component handles this?
2. **Form submission** → How do we validate? Where does the API call go?
3. **Token management** → Where do we store tokens? How do we refresh?
4. **Protected routes** → How does the auth guard work?
5. **Logout flow** → What gets cleaned up?

Interactive: Have them trace a request from button click to API response.
```

---

## Creating a Safe Learning Environment

> [!warning] Psychological safety is non-negotiable
> If people are afraid to ask questions or make mistakes, they won't learn. And they'll leave.

### Behaviors That Create Safety

- **Admit your own mistakes** — "I broke prod last year doing something similar"
- **Normalize not knowing** — "I don't know, let's figure it out together"
- **Celebrate questions** — "That's a great question, I hadn't thought about that"
- **Give private feedback** — never criticize in public channels
- **Protect their time** — shield them from unnecessary meetings

### Behaviors That Destroy Safety

- Rolling your eyes at questions
- Saying "that's obvious" or "everyone knows that"
- Taking over their work when they're slow
- Comparing them to other team members
- Sharing their mistakes in team meetings

---

## Common Mentoring Anti-Patterns

| Anti-Pattern          | Problem                                | Better Approach                         |
| --------------------- | -------------------------------------- | --------------------------------------- |
| **The Lecturer**      | Talks for 30 minutes straight          | Ask questions, let them discover        |
| **The Helicopter**    | Checks in every hour                   | Set clear check-in points               |
| **The Perfectionist** | Blocks PRs for style nitpicks          | Separate style from substance           |
| **The Busy Person**   | Cancels 1:1s frequently                | Protect the time, it's an investment    |
| **The Fish Giver**    | Just gives solutions                   | Teach them to fish (guide, don't solve) |
| **The Sink-or-Swim**  | Assigns hard tasks with no support     | Scaffold the challenge appropriately    |
| **The Clone Maker**   | Wants junior to code exactly like them | Diversity in approaches is healthy      |

> [!tip] The ideal mentoring balance
> **Support** high enough that they don't drown.
> **Challenge** high enough that they grow.
> Adjust the ratio based on the task and their current level.

---

## Mentoring Roadmap

```mermaid
gantt
    title Junior Developer Growth (First 6 Months)
    dateFormat  YYYY-MM-DD
    section Onboarding
    Codebase walkthrough     :a1, 2026-01-01, 2w
    Dev environment setup    :a2, 2026-01-01, 1w
    First small PR           :a3, after a1, 1w
    section Building Skills
    Component development    :b1, after a3, 4w
    Writing tests            :b2, after a3, 4w
    Code review participation:b3, after a3, 8w
    section Growing Independence
    Feature ownership        :c1, after b1, 6w
    RFC writing              :c2, after b1, 4w
    Mentoring others         :c3, after c1, 4w
```

---

## Key Takeaways

> [!tip] Mentoring principles
>
> 1. **Listen more than you talk** — understand before you advise
> 2. **Guide, don't solve** — let them struggle productively
> 3. **Be consistent** — show up to every 1:1
> 4. **Celebrate progress** — small wins build confidence
> 5. **Create safety** — mistakes are learning opportunities
> 6. **Model vulnerability** — share your own failures and lessons
> 7. **Adapt your approach** — what works for one person won't work for another

---

## Further Reading

- [[Code-Review]] — Feedback techniques for code reviews
- [[Estimation]] — Help mentees learn to estimate
- [[Sprint-Planning]] — Involve juniors in planning discussions
