# AI RFP review and proposal assistant (design)

**What it is:** a design for an assistant that turns a new RFP into a checked list of requirements, a compliance matrix with owners, a short brief on the prospect, a proposal outline drafted from approved past content, and a first pass at the contract terms. It does this within a day instead of several. This is a design study and isn't built.

---

## The problem

Breaking down an RFP takes days. Someone reads every page, pulls out requirements and deadlines, builds a compliance matrix and works out who writes what. It's slow, and one missed mandatory requirement can disqualify a strong bid.

## The flow

```mermaid
flowchart LR
    A[RFP received] --> B[Secure intake<br/>scan, label, restricted site]
    B --> C[Text extraction<br/>keeps sections, tables, pages]
    C --> D[Requirements + key dates<br/>each with exact quote and page]
    D --> E[Compliance matrix<br/>owners, gaps, questions]
    E --> F[Draft outline + sections<br/>approved content only]
    A -.-> G1{{Gate A: bid / no-bid}}
    E -.-> G2{{Gate B: matrix sign-off}}
    F -.-> G3{{Gate C: release to writers}}
```

## Key design decisions

- **Requirements come with receipts.** Extraction runs in two passes. A rule-based pass catches every "shall", "must", date and format rule, and an AI pass catches the loosely worded ones. Each item has to include the exact sentence it came from, and the system checks that sentence really exists in the RFP. If it doesn't, the item is thrown out. That one check removes most of the risk of the AI making requirements up.
- **Gaps get flagged instead of filled.** If no approved content answers a requirement, it's marked "Needs input" and sent to the owner. Vague or conflicting requirements become draft clarification questions for the buyer.
- **Drafts are written only from a governed content library.** The library holds past responses tagged won or lost, win themes, case studies and CVs, each with an owner and an expiry date. Every claim in a draft must trace back to a library record. Otherwise it's replaced with `[SME INPUT NEEDED]`.
- **Research skills.** Product fit against each requirement, past demos and meetings with this prospect, public committee minutes and budget documents, and competitors. Everything is cited and comes from authorized or public sources only.
- **Contract review against a playbook.** Legal defines preferred, fallback and walk-away positions for each clause type. The assistant marks each clause green, amber or red and writes tracked-change redlines using approved wording only. Legal always reviews before anything goes out.
- **People approve at three gates**, and nothing goes outside the team without a named approver.

## Stack (Microsoft 365-native)

Power Automate and SharePoint for intake and storage · Azure AI Document Intelligence for parsing · Azure AI Search for retrieval · Azure OpenAI or Claude in the company's own tenant · Copilot Studio or Teams as the front end · Entra ID, Purview labels and DLP for access and data protection.

## How success would be measured

| Measure | Target |
|---|---|
| Mandatory requirements caught | 95% or more, with no missed deadlines |
| Time to a first compliance matrix | Same day, down from 2–4 days |
| Analyst hours per RFP for the groundwork | 4–8, down from 15–25 |
| Unsupported claims reaching final review | None |

Rollout plan: replay 5 past RFPs where the correct compliance matrix is already known, then run 2–3 live RFPs alongside the team before relying on it.
