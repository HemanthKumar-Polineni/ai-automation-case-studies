# AI Automation Case Studies

Short write-ups of AI and automation systems I've worked on or designed: what problem each one solves, how it works, and what I learned building it.

Some of this is client work for my employer, so client and platform names are left out and the numbers are rounded. The code for those projects stays private, but I'm happy to walk through any of them on a call.

| # | Project | What it is | Channels and tools |
|---|---------|------------|-------------------|
| 01 | [AI lead capture and follow-up](01-ai-lead-capture-and-follow-up/) | Inbound lead engine for a multi-location home-services network: capture, AI qualification and booking, follow-up texts, handover to a person, monitoring | Web forms, web chat, SMS, missed calls, CRM, booking system, GPT and Gemini models |
| 02 | [AI RFP review and proposal assistant](02-ai-rfp-review-assistant/) | Design for an assistant that pulls requirements from an RFP with exact source quotes, builds a compliance matrix and drafts from approved content only | Azure AI Document Intelligence, Azure AI Search, Azure OpenAI or Claude, SharePoint, Power Automate |
| 03 | [Outlook AI email triage](03-outlook-ai-email-triage/) | Design for flagging urgent email in an out-of-office mailbox and alerting the backup person | Outlook rules, Power Automate, Azure OpenAI, Teams |
| 04 | [Work-queue browser bot](04-work-queue-browser-bot/) | A Playwright bot that clears a repetitive manual checking queue and writes the results back through the platform's API | Playwright, Node.js, internal REST APIs, scheduled runs |
| 05 | [VJump Chrome extension](05-vjump-chrome-extension/) | A dock on every page: open any account in two keystrokes, see its tickets, answer Google Chat, get on-device AI reply suggestions, and stay out of screen shares | Chrome extension (MV3), Gemini Nano, native messaging, Google Workspace MCP, Swift, C#, Claude Code |

You can also find my own open projects on my profile, such as [Vizsta](https://github.com/HemanthKumar-Polineni/vizsta), a pin-based visual review tool, and [Nexus Chatbot](https://github.com/HemanthKumar-Polineni/nexus-chatbot), a real-time chatbot built with Flask and WebSockets.

## How I approach this kind of work

- **Rules first, AI second.** I use plain rules for whatever is certain, and AI for the parts rules handle badly, like intent, tone and loosely worded requests.
- **Every AI decision should be easy to check.** A flag comes with a reason, and an extracted fact comes with the sentence it was taken from.
- **When in doubt, hand it to a person.** If the AI is unsure, fails or has no approved source, the item goes to someone. It never gets silently dropped or made up.
- **Test before rollout, verify after.** I run scripted tests several times each because AI answers vary from run to run, I do a real end-to-end test before go-live, and I check every location after rolling out a change.
