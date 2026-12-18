# AI lead capture, follow-up and booking

**What it is:** an inbound lead engine for a franchise network of home-service brands (cleaning, plumbing, electrical, HVAC, glass and more). It covers about 18 brands and thousands of local locations, and each brand has its own AI assistant, rules and follow-up flow.

**My role:** I'm part of the team that runs and improves it. I investigate issues, tune the AI assistants, test changes, roll them out across locations and keep an eye on lead delivery. See [What I handle](#what-i-handle).

📄 [Full case study (PDF)](case-study.pdf)

---

## The problem

Each location used to handle its own leads. Some called back within the hour, some the next day, and some never did. Website leads, chat leads and missed calls landed in different places, and the franchise's booking system didn't always know a lead existed. Customers went to whoever replied first.

The goals: answer every lead fast, book as many as possible automatically, never lose one in a handoff, and make sure the office always knows what the customer asked for.

## How a lead moves through it

```mermaid
flowchart TD
    A[Website forms] --> C
    B[Web chat] --> C
    T[Text messages] --> C
    M[Missed calls] --> C
    P[Partner lead apps] --> C
    C[1. Capture in CRM<br/>contact, source, consent] --> R[2. Route by ZIP<br/>right location or transfer]
    R --> AI[3. AI conversation<br/>qualify, check area, live slots, book]
    R --> F[4. Follow-up texts<br/>text 1 within minutes, then allowed hours only]
    F -- customer replies --> AI
    AI --> BK[Booked<br/>sent to booking system + confirmation]
    AI --> H[Handed to a person<br/>summary pushed to the local office]
    F --> H
    F --> S[Stopped<br/>booked, not interested, or STOP]
    BK -.-> MON[5. Monitoring<br/>retries, failure alerts, daily received-vs-delivered check]
    H -.-> MON
```

1. **Capture.** Every lead becomes one CRM contact with its source and texting consent. The source decides the rules: some partner leads go straight to the office, and existing customers aren't treated as new leads.
2. **Routing.** The ZIP code decides which location owns the lead. Out-of-area leads are transferred, and the assistant says "our office team will reach out" rather than promising a visit.
3. **AI conversation.** Each brand's assistant is built from capability prompts (lead capture, area check, service questions, availability lookup, booking). It asks only what that brand needs, offers real open slots and books the one the customer picks. Web chat and SMS behave a little differently.
4. **Follow-up.** The first text goes out within minutes at any hour. Then 4 or 5 follow-ups go out over about a week, in allowed hours only, each with different wording. The sequence stops as soon as the customer books, opts out or says they're not interested.
5. **Handover and monitoring.** When a conversation goes quiet, the AI writes a summary that's pushed to the office's booking system, and a note in the CRM records what happened. Failed pushes retry and post an alert to a team chat channel, and leads received are checked against leads delivered every day.

## How changes ship

Every brand has a template account that all its locations sync from. A change is made there first. It's then tested with scripted test conversations, five runs each because AI answers vary, plus a live chat and text test. After that it's rolled out to every location in one sync, and I check every location afterwards. Locations running a customised copy get fixed one by one through the API, with a backup first.

## Problems I've worked through

| What went wrong | Cause | Fix |
|---|---|---|
| The assistant quoted an hourly price and a cancellation policy that didn't exist | The prompt let the model fill gaps from general knowledge | Prices and policies can now only come from the brand's approved info. Re-tested and explained to the brand team |
| Customers who had already booked kept getting follow-up texts | The office's booking was recorded in a form the follow-up flow didn't count as a booking | Traced it in the automation run logs and took the evidence to the developers |
| Out-of-area leads failed to reach the central team | The handoff sent an empty location ID | Pinned down the failing step from logs and alerts |
| Follow-ups stalled for hours after a model change | A blank AI answer was treated as an error and retried | AI steps now return a fallback such as "Not Provided" instead of blank |
| Out-of-area customers were told a "national office" would call | The wording came from the area-lookup instructions | Fixed the wording at the source, rolled it out brand-wide and verified every location |
| The main AI model was being retired | Older prompts behave differently on newer models | Benchmarked new models on each brand's test suite and tuned prompts before switching |

## What I handle

- **Investigating issues end to end.** If a lead wasn't followed up, a booking didn't land or the AI said something odd, I trace it through conversation records, automation run logs and alerts until I can show which step failed and why.
- **Writing and tuning AI assistant prompts.** I work on qualification questions, booking rules, area checks, handover wording and channel-specific behaviour.
- **Testing.** I run scripted test suites (five runs per case) and live end-to-end tests with test leads.
- **Rolling out changes.** I push changes to every location of a brand, verify each one afterwards and repair customised copies through the API.
- **Monitoring lead delivery.** I watch failed-handoff alerts, separate the ones that fix themselves from the real failures, and follow up on those.
- **Model migrations.** I benchmark newer models against each brand's tests and adjust prompts so behaviour stays the same.
- **Documentation.** I write requirements docs, decision maps of how each assistant thinks, plain-language summaries of every follow-up message, and ticket write-ups.
- **Working with the business side.** I turn requests from brand and account managers into specific changes, and explain the fixes in plain language.

**Tools:** CRM and automation workflow builders, webhooks and REST APIs, AI assistant platforms (GPT and Gemini models), Claude and Claude Code, Playwright, Python, JavaScript, Jira and Confluence.
