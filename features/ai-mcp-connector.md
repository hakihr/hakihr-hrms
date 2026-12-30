# HRMS with an MCP connector for Claude, ChatGPT and Cursor

HakiHR has a remote MCP server. Your AI app can look up leave, hours, tasks and projects, and make changes if you allow it, with the same permissions you have in HakiHR.

![AI connector settings where an admin chooses who may connect and what they may do](../images/ai-mcp-connector.jpg)

## Things to ask

| Who | Ask |
| --- | --- |
| Anyone | "How many paid leaves do I have left?" |
| Anyone | "Add a task to renew the domain, due Friday." |
| Team lead | "Who in my team is on leave next week?" |
| Project lead | "How many hours went into this project in November?" |
| HR | "Which contracts end in the next 60 days?" |

## How access stays safe

```mermaid
flowchart LR
  A[Your AI app] -->|sign in and approve| M[HakiHR MCP server]
  M --> R{Your role and the company's AI rules}
  R -->|allowed| D[Answer or change]
  R -->|not allowed| N[Refused]
  D --> L[Changes go to the audit log]
```

- The admin chooses who may connect, and which parts can be read or changed.
- Changing data is a separate choice, and a change is confirmed first.
- Bank details, identity papers, saved logins and other people's chats are never given to an AI app.
- Sign-in uses OAuth 2.1. You never paste a password or key into the AI app.

Setup takes a few minutes: [connect Claude, ChatGPT or Cursor](../guides/connect-claude-chatgpt-mcp.md).

## AI inside HakiHR

With your own key for an OpenAI-compatible provider: better wording and thread summaries in chat, meeting summaries, and suggested questions for interviewers. Without a key these stay hidden.

## Plans

The connector starts with Growth. [Compare plans](../PLANS.md).

## Questions

**What is MCP?** The Model Context Protocol, an open standard that lets AI apps use other software.

**What happens to the data my AI app reads?** That follows your agreement with the maker of the AI app. Check it before you connect.

**Can AI see salaries?** Only if the admin opened that part, and only for a person who may already see them.

---

More: [AI on hakihr.in](https://hakihr.in/features/ai) · [Connect an AI app, help](https://hakihr.in/help/connect-ai-app) · [Team chat](team-chat.md) · [All features](../README.md#what-hakihr-does)
