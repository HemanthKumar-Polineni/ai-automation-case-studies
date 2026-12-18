# VJump: a Chrome extension that puts every account, chat and ticket one jump away

**What it is:** a Chrome extension I built for my company's support and operations teams, on Mac and Windows. A small dock sits on the edge of every web page. From it you can open any customer account in two keystrokes, read and answer Google Chat without switching tabs, see an account's support tickets, get AI-suggested replies in Gmail and Chat, and take screenshots with customer details already blurred. It also keeps itself out of your screen share.

**How it was built:** with Claude Code as my pair programmer. It went from first version to v2.20 in about five days, with each release driven by what teammates asked for. The code is private because it's built around my company's internal tools.

![VJump demo: a Google Chat message pops up next to the dock, a reply and a saved reply are typed in, and the Chat tab filters to "For me"](vjump-chat-demo.gif)

*Google Chat in the dock: reply without leaving the page, pick a saved reply with `/`, and filter the inbox to messages meant for you. All names and messages are made up for the demo.*

---

## The problem

Support and operations work means jumping between the same handful of tools all day. There's the partner portal, the task tool, the ticket system, Google Chat, Gmail, Jira and spreadsheets. Everything is keyed on a customer account ID, so the day looks like this: copy an ID from a chat, open a portal, work out which reseller the account belongs to (the URL needs it), paste, wait. Then do it again in the other tool. Then check the tickets. Then look up what time it is where the customer is before calling them.

A few smaller problems came up all the time as well:
- Chat messages get missed while you're heads-down in another tab.
- Screen-sharing on a call can show customer emails and phone numbers, and your own chat pop-ups.
- Screenshots pasted into tickets often include customer details that should have been blurred.

## What it does

| Feature | What it saves |
|---|---|
| **Dock and launcher** | Paste or type an account ID, then press Enter to open the partner portal or Shift+Enter to open the task tool. The reseller is looked up automatically (read-only, remembered for 30 days), so you only ever type the ID. |
| **No pasting** | When you open VJump, it fills in the account ID from your selection, from what you just copied, or from the page. |
| **Account IDs become links everywhere** | Any account ID on any page (Jira, Gmail, Chat, docs) gets a subtle underline. Hover over it to see the business name, reseller, the customer's local time, open tickets and one-click links. In Google Sheets, clicking a cell shows a chip with the same details. |
| **Account card** | On portal and task pages, a card shows every ID with a copy button, links to the related tools, the customer's local time ("2:40 PM CST · 11.5 hrs behind") and a one-click "copy QA row". |
| **Support tickets in context** | Shows open and solved tickets for the account wherever the account appears. **Ask Claude** opens a new Claude chat with the ticket's full history typed in and asks for a summary and next steps. Nothing is sent until you press Enter. |
| **Google Chat in the dock** | New messages pop up next to the dock with a reply box. A "For me" view, @mention highlighting, saved replies with `/` shortcuts, and mute options for a while or per conversation. |
| **Reply assist** | In Gmail and Chat it summarises the thread, reads the mood and urgency, lists questions not yet answered, and offers three replies (friendly or formal). It types the reply into the box, and **you** press Send. |
| **Snip & blur** | Takes a screenshot with emails and phone numbers already blurred, lets you blur anything else, and copies it ready to paste into a ticket. |
| **Screen-share aware** | While you're sharing, VJump leaves the shared picture, carries on in a private floating window only you can see, and blurs customer emails and phone numbers across every tab. |
| **One-click updates** | New versions arrive through a shared Google Drive folder. VJump notices them, shows "ready, click Reload", and puts itself back into open tabs. |

## How it's built

```mermaid
flowchart LR
    subgraph Chrome
      CS[Page scripts<br/>dock, underlines, account card,<br/>reply chip, blur]
      BG[Background service worker]
      AI[Chrome built-in AI<br/>Gemini Nano, on-device]
      CS <--> BG
      CS --> AI
    end
    BG -- read-only, user's own session<br/>kept in memory --> API[Company APIs<br/>accounts, tickets]
    BG -- native messaging --> H[Local helper<br/>Node.js]
    H --> MCP[Google Workspace<br/>MCP server] --> GC[Google Chat]
    H --> OV[Floating window<br/>Swift on Mac / C# + WebView2 on Windows<br/>left out of screen capture]
    CS -. "Ask Claude: types into a new tab,<br/>user presses Enter" .-> CL[Claude]
```

**The parts I'm proudest of:**

- **AI that keeps data on the computer.** Reply assist runs on Chrome's built-in model (Gemini Nano). The conversation never leaves the computer and there's no API cost. On computers that can't run it, "Ask Claude instead" opens a chat with the thread typed in, but it's never sent automatically.
- **Reusing what was already installed.** Google Chat goes through the Google Workspace MCP server that Claude Code already uses, connected by a small native-messaging helper. That meant no new Google sign-in and no new OAuth app. The helper exposes only four actions (who am I, list spaces, read recent messages, send a message), so nothing else on that server (Gmail, Drive, Calendar) can be reached through VJump.
- **Staying out of screen shares.** Anything inside a web page shows up when that page is shared, so the dock moves into a native floating window that the operating system leaves out of screen capture. On a Mac, macOS 15 can't always guarantee that. So VJump tests it the first time you share your whole screen: it briefly shows two coloured squares, checks whether one of them shows up in the captured picture, and then decides whether it's safe to stay visible.
- **Security by default.** Sign-in is restricted to company Google accounts, and every call to company data is read-only, made with the person's own portal session, and kept in memory only. Some customer data sits behind an access check that requires a stated reason. VJump respects that: it shows "No access to…" and never requests access for you. In v2.20.1 I removed a faster lookup path that used an admin-level command-line login, because it skipped that check.
- **It works on Windows too.** Windows needed its own installers: they get around Google Drive's hidden `desktop.ini` files (Chrome refuses to load an extension folder that contains one), keep a local copy in sync, and build the floating window with the C# compiler that ships with Windows. No admin rights are needed.

## What I learned

- **The best internal tools remove steps, not features.** Filling in the account ID from the clipboard saved more time than any button.
- **Privacy has to be built in from the start.** Blur-while-sharing, staying out of the shared picture, and "AI types, you send" are why people felt safe using it on calls with customers.
- **Read-only and the user's own permissions keep it trustworthy.** It never sees more than the person using it could already see.
- **Shipping small and often works.** Short release notes, a one-click update and a troubleshooting check people could copy into a chat meant feedback arrived within hours, not weeks.

**Tools:** JavaScript (Chrome Extensions Manifest V3), Chrome built-in AI (Gemini Nano), Chrome native messaging, Node.js, Google Workspace MCP server, Swift (macOS), C# and WebView2 (Windows), Claude Code.
