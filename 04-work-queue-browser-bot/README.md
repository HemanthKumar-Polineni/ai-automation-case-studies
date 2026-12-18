# Work-queue browser bot

**What it is:** a Playwright bot I built and maintain at work. It clears a repetitive manual checking queue: each task means opening an account, reading its listing-sync scores, deciding an outcome from a fixed rule table, and closing the task with the right note. The code is private because it runs against my employer's internal tools.

---

## Why I built it

Each task took a person a few minutes and involved no real judgment, just reading numbers and applying the same rules. The backlog kept growing across several team members' queues. The fix was obvious: let a bot do the reading and the rule-following, and keep people for the cases the rules don't cover.

## How it works

```mermaid
flowchart LR
    Q[Pick a queue<br/>person or team] --> V[Verify task title<br/>read-only first]
    V --> R[Read scores<br/>for each account]
    R --> D{Rule table}
    D -->|clear pass/fail| W[Write the result back<br/>through the platform API]
    D -->|doesn't fit a rule| H[Leave for a person]
    W --> L[Append to run log<br/>audit trail]
```

- **Two modes.** One handles single-platform checks, the other a three-platform check with a separate rule table for each.
- **Writes through the API when it can.** Results are written back through the platform's own internal API rather than by clicking through the UI, which is faster and much less fragile.
- **Safety first.** Before a new queue runs for real, the bot checks the exact task title read-only and does a dry run. Anything that doesn't match a rule is left for a person.
- **Audit trail.** Every task it touches is logged (account, scores, decision, timestamp). The log now covers thousands of tasks, and the whole process is documented for the team.

## What I learned

- Check read-only before you write. Two queues that look the same can hold tasks with slightly different titles and rules.
- Logging every decision takes about five minutes to set up, and it's what lets people trust the bot.
- Sessions and logins expire at the worst moment, so the bot needs a documented way to refresh auth without someone digging through code.

**Tools:** Playwright, Node.js, internal REST APIs, CSV logging, scheduled runs.
