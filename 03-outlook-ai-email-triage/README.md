# Outlook AI email triage (design)

**What it is:** a design for a mailbox whose owner is out of office. Outlook finds the few emails that need action now, flags them by priority and alerts the person covering, so nobody has to watch the inbox all day. This is a design study and isn't built.

---

## Three layers, cheapest first

```mermaid
flowchart LR
    E[New email] --> L1[Layer 1: Outlook rules<br/>VIP senders, urgent keywords]
    L1 --> L2[Layer 2: Power Automate<br/>drop noise, add context]
    L2 --> L3[Layer 3: AI check<br/>P1 / P2 / P3 + one-line reason]
    L3 --> P1[P1: red flag + Teams alert to backup]
    L3 --> P2[P2: flag due today + midday digest]
    L3 --> P3[P3: category only + weekly summary]
    L3 -. AI fails .-> P2
```

1. **Outlook rules** run on the server, so they work with the laptop closed. They catch the certain cases: a VIP sender list, and subject lines with words like "urgent", "approval needed" or "outage".
2. **A Power Automate flow** filters out newsletters, auto-replies and meeting responses so the AI only reads mail that matters. It also adds context: is the sender a VIP, is this a reply to the owner, and is the owner on To or only CC.
3. **An AI step** (Azure OpenAI, temperature 0) returns a fixed format: priority, any deadline, what's being asked, and a one-sentence reason, so the backup person can see why it was flagged.

## Deciding what's urgent

Points are added up so that one weak signal doesn't trigger an alert. The sender being a VIP, urgent wording and a deadline within two business days are worth 3 each. A requested action, the thread context and a frustrated tone are worth 2 each. Routine mail is −3. A score of 6 or more is P1, 3–5 is P2, and anything lower is P3. Rules can raise a priority but never lower one, and if the AI step fails the email defaults to P2.

## Testing before anyone relies on it

- The owner labels 50–100 past emails, which are then run through a test mailbox. The bar is that every real P1 comes out as at least P2.
- Awkward cases get tested on purpose: forwarded chains, requests hidden in attachments, empty bodies, and a VIP's display name used from a different address.
- For the first week it runs in shadow mode, logging but not alerting, and its results are compared daily with what the backup person checked by hand.

**Effort:** about 1–2 days to build and a week of shadow testing. It costs a few dollars a month in AI calls.
